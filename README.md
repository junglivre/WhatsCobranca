# WhatsCobranca — POC1

Registro de Ordens de Serviço por texto no WhatsApp, com confirmação explícita e sem duplicidade, usando uma instância [WAHA](https://waha.devlike.pro/) existente.

```text
WhatsApp → WAHA → webhook assinado (HMAC-SHA512) → inbox PostgreSQL
                                                         │
                                                         ▼
                                            n8n (acionador do tick)
                                                         │
                                                         ▼
                                   Core API (Fastify/TypeScript/Prisma)
                                                         │
                                                         ▼
                                           outbox PostgreSQL → WAHA → WhatsApp
```

Escopo desta POC: um operador autorizado, cadastro/busca de clientes, criação/correção/confirmação/cancelamento de Ordens de Serviço, consulta de histórico, estoque, cobrança por adapters e notas de voz transcritas e interpretadas por IA (ver [Áudio (Fase 4)](#áudio-fase-4)). O fluxo fiscal registra solicitações e permite baixa manual; nenhum adapter emite NFS-e automaticamente. A gramática de texto é determinística; IA só entra no fluxo de áudio.

## Estado atual e pendências

Ambiente em **homologação**: Asaas **sandbox** (`ASAAS_BASE_URL=https://api-sandbox.asaas.com/v3`) e emissor fiscal `manual`. Nenhuma cobrança real foi enviada a um cliente de verdade pelo Asaas — para ir a produção, troque `ASAAS_API_KEY`/`ASAAS_WEBHOOK_TOKEN`/`ASAAS_BASE_URL` pelos valores da conta real e reregistre o webhook lá; clientes/OS/cobranças de sandbox já existentes continuam no banco como histórico de teste, sem relação com a conta real. Efí tem adapter Pix e protocolo corrigido (ver seção própria), mas segue sem certificado/conta de homologação real autorizados — não ativar como provider até ter isso. A integração direta com o Portal Nacional **não está implementada**.

Ciclo de correções de 12/11/2026 (diagnóstico em [SAME-PAGE-LOG.md](SAME-PAGE-LOG.md#revisão-geral-2026-11-12), disposição por achado em [RF-ISSUES.md](RF-ISSUES.md)) está **implementado e rodando na stack operacional** desde 06/12/2026: worker financeiro durável, ledger imutável, estados/parcelas/estornos corrigidos, estoque agregado em SQL, protocolo Efí aderente ao contrato oficial, proxy resolvendo DNS em runtime, backup/restore com retenção segura. `npm run verify`: 63 cenários PASS + VERIFY PASS (exit 0); migração aplicada na operação sem perda de dado.

Pendências conhecidas, fora do alcance deste ciclo: homologação Efí real (sem certificado/conta autorizados); agendador de backup (`scripts/backup-schedule.sh`) ainda não instalado em cron/systemd no host, nem destino externo configurado — o único backup protegido hoje é local e manual.

## Por que a conversa (de texto) não usa IA

Foi uma escolha deliberada: validar a cadeia WAHA → Core API → PostgreSQL com uma máquina de estados determinística, auditável e testável antes de acoplar qualquer camada probabilística. A Fase 4 adicionou IA num escopo fechado — transcrição (Groq Whisper) e extração estruturada (Groq LLM) exclusivamente para notas de voz — e o resultado da IA nunca executa nada sozinho: ele apenas pré-preenche o mesmo fluxo guiado determinístico, que sempre termina pedindo confirmação explícita ao operador.

## Pré-requisitos

- Docker Engine com Compose **2.24.4 ou superior** (os overlays usam `!override`).
- Node.js 22+ no host (só para rodar os scripts; a aplicação roda inteira em containers).
- Uma instância WAHA já rodando, com uma sessão autenticada (ver [documentação do WAHA](https://waha.devlike.pro/docs/)).
- Um jeito de expor `POST /webhooks/waha` publicamente com HTTPS (reverse proxy, túnel Cloudflare, ngrok, etc.) — não incluso neste repositório.

## Subindo localmente

1. `npm run bootstrap:env` — gera `.env` com segredos aleatórios (`crypto.randomBytes`), permissão `600`. Não copie `.env.example` manualmente: ele só documenta o formato, os valores lá são placeholders inválidos.
2. Edite o `.env` gerado e preencha:
   - `WAHA_BASE_URL`, `WAHA_API_KEY`, `WAHA_SESSION` — da sua instância WAHA.
   - `OPERATOR_LID` e `OPERATOR_PHONE` — os identificadores literais do único operador autorizado (ver seção abaixo sobre `@lid`).
3. `docker compose up -d --build --wait --wait-timeout 240`.
4. Abra o n8n em `http://127.0.0.1:5678` e complete o cadastro do proprietário na primeira abertura (a versão fixada usa esse fluxo, não variáveis `N8N_BASIC_AUTH_*`).

| Serviço | Endereço local |
|---|---|
| Core API (health) | `http://127.0.0.1:8080/health` |
| n8n (editor) | `http://127.0.0.1:5678` |
| Proxy de entrada (webhooks WAHA e financeiros, só POST) | `http://127.0.0.1:8081` |
| PostgreSQL | `127.0.0.1:5433` |

Tudo publica só em loopback. Serviços persistentes usam `restart: unless-stopped`. Os volumes pertencem ao projeto Compose — nunca rode `down -v` com dados que importam.

As redes usam `10.245.210.0/24` (aplicação) e `10.245.211.0/24` (verificação) por padrão, para não disputar o pool automático de sub-redes do Docker com outros projetos no mesmo host. Em caso de conflito, defina `COMPOSE_SUBNET`/`VERIFY_SUBNET` no ambiente.

### Por que `@lid`, não só o telefone

O WAHA pode entregar o remetente como `@c.us` (telefone) ou `@lid` (identificador interno do WhatsApp), dependendo da sessão/região. **Descubra o valor real da sua sessão antes de configurar `OPERATOR_LID`**: mande uma mensagem de teste e confira `payload.from` no corpo do webhook, ou consulte `GET /api/{session}/chats/{chatId}/messages` na API do WAHA. Não assuma que o `@c.us` reconstruído a partir do telefone vai bater com o que a sessão realmente envia.

## Como funciona o n8n aqui

O Core API persiste a mensagem recebida e responde 200 imediatamente — **não** processa a conversa dentro do request do webhook. O n8n só existe para acionar `POST /automation/tick` (Bearer privado): um agendamento a cada 5 segundos recupera qualquer inbox pendente (inclusive após reinício do Core), e o próprio workflow expõe `POST /webhook/poc1-tick` para acionamento manual local. O n8n não roda nenhuma lógica de negócio — isso fica inteiramente na Core API, numa única transação por mensagem.

O `n8n-init` importa o workflow canônico (`n8n/workflows/poc1-tick.json`) e o ativa via CLI antes do `n8n` subir. Para reaplicar o workflow depois de editá-lo: pare o `n8n`, rode `docker compose run --rm n8n-init` e suba o `n8n` de novo. Não ative workflow pelo CLI com o servidor já rodando.

## Expondo o webhook publicamente

Esta POC não inclui reverse proxy público. Use a infraestrutura existente (Cloudflare Tunnel, nginx com TLS, ngrok para teste) apontando **somente** para `http://127.0.0.1:8081`. Essa porta aceita apenas `POST /webhooks/waha` e `POST /webhooks/billing/<provedor>`; outros caminhos/métodos devolvem 404.

Depois de ter uma URL pública com HTTPS, configure a sessão no WAHA preservando o restante da config (`PUT /api/sessions/{session}`, mesclando `config.webhooks`, nunca substituindo o objeto inteiro):

```json
{
  "config": {
    "webhooks": [
      {
        "url": "https://SEU-DOMINIO/webhooks/waha",
        "events": ["message"],
        "hmac": { "key": "o mesmo valor de WAHA_WEBHOOK_SECRET do seu .env" }
      }
    ]
  }
}
```

A API valida `X-Webhook-Hmac` (HMAC-SHA512 hexadecimal sobre os bytes **originais** do corpo, comparação constant-time) e rejeita com 401 se faltar ou não bater. Limite de corpo: 131072 bytes (128 KiB) por padrão. Envelope autenticado mas estruturalmente inválido fica em `webhook_events.state='INVALID'` e recebe 200, sem efeito no domínio. Apenas os aliases literais em `OPERATOR_LID`/`OPERATOR_PHONE` são autorizados; sessões erradas, grupos, mensagens próprias e remetentes desconhecidos são ignorados sem criar estado.

## Conversa

Sem IA — gramática fixa, em português:

- `novo` ou qualquer texto livre inicia um atendimento (o texto vira a descrição).
- Perguntas sequenciais: cliente → valor. Cliente ambíguo oferece lista numerada; cliente inexistente oferece cadastro.
- `corrigir valor 150,00`, `corrigir descrição ...` — só antes de confirmar.
- `sim` / `confirmo` / `ok` confirma a pendência atual (válida por 30 minutos); `cancelar` cancela com motivo registrado em auditoria.
- `OS 12`, `mostra as OS do <nome>`, `o que fiz hoje?`, `ajuda` — consultas, sempre respondidas a partir do PostgreSQL, nunca do histórico da conversa.

Dinheiro é sempre `Int` em centavos — nunca ponto flutuante. `150`, `150,00` e `R$ 150` são aceitos; valores negativos, ambíguos ou com mais de duas casas decimais são rejeitados sem alterar o estado.

## Áudio (Fase 4)

Notas de voz passam por **Groq Whisper** (STT) e **Groq LLM** antes de entrar no mesmo fluxo guiado do texto.

**Como funciona**

1. Envelope com `hasMedia=true` e `media.mimetype` começando com `audio/`: o Core baixa os bytes de `{WAHA_BASE_URL}/api/files/{session}/{messageId}.oga` (usa só o PATH de `payload.media.url`, nunca o host público da url), autenticando com `X-Api-Key`. Áudio acima de `WAHA_MEDIA_MAX_BYTES` (default 16 MiB) é rejeitado (`AUDIO_TOO_LARGE`) sem transcrever. Mídia não-audio é rejeitada de imediato (`MEDIA_UNSUPPORTED`), sem download.
2. STT: `POST {GROQ_BASE_URL}/audio/transcriptions` (`model=whisper-large-v3`, `temperature=0`). A transcrição é salva em `messages.transcription` na mesma transação do processamento — **nenhum byte de áudio é persistido**: sem coluna de mídia, sem arquivo em disco; o áudio vive só na memória do processo.
3. Extração: `POST {GROQ_BASE_URL}/chat/completions` com prompt de sistema fixo (versionado em `core-api/src/groq-prompt.ts`), `temperature=0` e `response_format: json_object`. Saída esperada: `{"intent", "customer_name", "service_description", "service_amount", "materials_amount", "due_date"}` — validada com zod; a IA nunca inventa campo não dito (`null`).
4. Roteamento do resultado: cliente resolvido como texto (0 → oferta de cadastro; ambíguo → lista; 1 → direto), `service_amount` vira o valor em centavos (matemática inteira validada por range), `due_date` (YYYY-MM-DD) vira `service_orders.due_date` e aparece no resumo como `Vence: DD/MM/AAAA`, `materials_amount` vira o valor de materiais. O fluxo **sempre** termina em `AGUARDANDO_CONFIRMACAO` com resumo + `sim`/`cancelar` explícitos — a IA nunca confirma, cria ou cobra nada sozinha.

**Limites e fallbacks determinísticos** (o operador nunca é bloqueado pela IA):

- `GROQ_API_KEY` ausente → resposta fixa "áudio não está configurado nesta instalação" (`AUDIO_NOT_CONFIGURED`), sem chamada externa.
- JSON/schema inválido na extração → a transcrição vira a descrição do fluxo guiado normal, com resposta "Ouvi: <transcrição>" e pergunta do cliente; nada é criado antes da hora.
- `intent != REGISTRAR_SERVICO` → resposta explicando o que o bot aceita (`AUDIO_INTENT_IGNORED`).
- Falha de rede/5xx no STT ou LLM → inbox `PENDING` com as mesmas 5 tentativas limitadas → `FAILED` visível; o ledger de saída deduplica, não há risco de resposta duplicada.
- Envelope autenticado mas estruturalmente inválido → persistido como `webhook_events.state='INVALID'` e respondido **200**. JSON sintaticamente inválido com HMAC válido também recebe 200, mas não é persistido. `payload.body=null` é válido para mídia sem legenda; não torna o envelope inválido.

**Configuração Groq** (zod em `core-api/src/config.ts`; exemplos em `.env.example`):

| Variável | Default | Uso |
|---|---|---|
| `GROQ_API_KEY` | *(vazio = áudio desativado)* | Chave da API Groq |
| `GROQ_BASE_URL` | `https://api.groq.com/openai/v1` | Endpoint OpenAI-compatível |
| `GROQ_STT_MODEL` | `whisper-large-v3` | Modelo de transcrição |
| `GROQ_LLM_MODEL` | `llama-3.3-70b-versatile` | Modelo de extração |
| `WAHA_MEDIA_MAX_BYTES` | `16777216` | Cap de download de mídia (bytes) |

Timeouts de cliente: 30 s para download de mídia, STT e LLM (`AbortController`).

**Privacidade:** nenhum byte de áudio é persistido nem vai para disco local — só o texto da transcrição fica no banco (coluna `messages.transcription`). O servidor Groq recebe os bytes por HTTPS e é tratado como processador externo; para instalações sem Groq, o áudio é simplesmente rejeitado sem sair da rede local.

**Retomar rascunho abandonado:** uma pendência expira em 30 minutos sem resposta; a OS fica no banco em `AGUARDANDO_DADOS`/`AGUARDANDO_CONFIRMACAO`. `continuar OS <n>` reconstrói a etapa pelo estado persistido: pede o valor se faltar, ou mostra o resumo se o valor já estiver definido. Não recupera perguntas nem escolhas de materiais que existiam só na conversa expirada; revise o resumo e use `corrigir materiais` quando necessário. Se a conversa ainda contém a pendência vencida, a primeira mensagem apenas a encerra; repita o comando. OS `CONFIRMADA`/`CANCELADA` não permite retomada.

## Estoque (Fase 5)

Materiais com catálogo (`inventory_items`), itens por OS (`service_order_items`) e ledger de movimentações (`stock_movements`: IN/OUT/ADJUST/RETURN). Quantidades em `numeric(12,3)` — aritmética sempre no SQL, nunca Float em JS.

**Comandos:** `material novo` (guiado: nome → unidade → saldo inicial → **custo médio inicial, só perguntado se o saldo for > 0** → mínimo), `entrada 10 cabo [custo 5,00]`, `ajustar cabo para 20` (mostra atual → novo, pede confirmação), `devolver 2 cabo OS 5`, `saldo cabo`, `estoque`.

**Materiais na OS:** após o valor, o bot pergunta "Usou materiais? Liste 'quantidade nome' separado por vírgula ou responda não. (Ex.: 2 cabo, 3 disjuntor)". Na lista, **decimais usam ponto** (`2.5 cabo`) — a vírgula separa itens (`2,5 cabo` sozinho também funciona como decimal). Materiais resolvidos no catálogo são baixados transacionalmente na confirmação; material inexistente entra como **pendente de cadastro** (sem baixa, citado no recibo).

**Regras:** sem saldo negativo (confirmação bloqueada com mensagem determinística — dê entrada e confirme de novo); baixa idempotente (re-confirmação nunca duplica movement); itens imutáveis após confirmar; `corrigir materiais` reabre a lista apagando os itens do rascunho. Nota de voz também preenche materiais quando o LLM extrai a lista (material ambíguo/inexistente fica pendente, nunca criado automaticamente).

**Custo médio:** `average_cost_cents` em `inventory_items`, atualizado por média ponderada a cada `entrada ... custo <valor>` (`(saldo×custo_atual + qtd×custo_novo)/(saldo+qtd)`, arredondado ao centavo). Entrada sem `custo` nunca altera a média existente; sem custo informado em nenhuma entrada, o campo fica `NULL` (nunca inventa zero). Aparece em `saldo`/`estoque` quando conhecido.

## Financeiro e integrações plugáveis (Fase 6)

**O sistema não é "Asaas-only".** O domínio só conhece duas portas (interfaces TypeScript) — provedores são adapters trocáveis por configuração:

| Porta | Interface | Adapters atuais | Futuros sem refactor |
|---|---|---|---|
| Cobrança | `core-api/src/providers/billing/types.ts` (`BillingProvider`) | `asaas`, `efi`, `manual` | Gerencianet, Mercado Pago, PIX direto via PSP… |
| NFS-e | `core-api/src/providers/invoices/types.ts` (`InvoiceProvider`) | `manual` (pendência p/ emissão humana) | **Portal Nacional direto** (sem terceiro), Asaas NFS-e ou outro emissor |

Seleção por env: `BILLING_PROVIDER=none|manual|asaas|efi` define somente o provider de **novas** cobranças. `BILLING_ENABLED_PROVIDERS=asaas,efi` define os adapters autorizados para webhooks e operações de cobranças históricas; se vazio, mantém a compatibilidade e habilita apenas o padrão. `INVOICE_PROVIDER=none|manual`. Trocar o padrão não migra dados nem desliga um provider histórico explicitamente habilitado.

**Para plugar um provedor novo:** implemente a interface da porta (o adapter `manual` é a referência mínima), registre no `registry.ts` e no enum do `config.ts`, e adicione cenários de integração com um fake HTTP do provedor. Regras invioláveis: status do provedor NUNCA são persistidos crus (o adapter traduz para o vocabulário interno); a intenção (linha `DRAFT` + `external_reference`) é persistida ANTES da chamada; após timeout/5xx, reconciliar via `findByExternalReference` antes de reenviar — nunca presumir falha.

**Comandos do operador:**
- `cobrar OS <n> [pix|boleto] [DD/MM/AAAA|+Nd]` — guiado quando incompleto; resumo → confirmação → cobrança criada. Pix devolve o **copia-e-cola**; boleto Asaas devolve o **link do PDF** (`bankSlipUrl`, já na criação — nada baixado nem armazenado localmente).
- `cobranças` — abertas (PENDING/OVERDUE). `vencidas` — só vencidas + total.
- `recebi OS <n> <valor> [pix|dinheiro]` — quando há gateway aberto, pergunta se o dinheiro foi pago **por fora** ou se é confirmação do **gateway**. Pagamento externo vira parcela imutável e reduz o saldo sem cancelar o gateway; confirmação do gateway só é aceita com evento/pagamento verificável já persistido. Sem prova, fica em revisão e não quita nada.
- `cancelar cobrança OS <n>` — cancela no provedor + marca CANCELED.

- `cpf <nome> <documento>` — grava o CPF/CNPJ do cliente (11 ou 14 dígitos, pontuação opcional). O Asaas exige CPF/CNPJ do cliente para criar cobrança: se faltar, o bot orienta a informar com este comando e a intenção fica `ERROR` para tentar de novo.

### Adapter Efí Pay (`BILLING_PROVIDER=efi`)

Cobrança **Pix** via API Pix padrão BCB (`PUT /v2/cob/{txid}`, txid derivado da `externalReference`). OAuth2 `client_credentials`; copia-e-cola no corpo da cob; consulta por txid para reconciliação. A expiração usa o fim do dia do vencimento, limitada entre 1h e 30 dias; fora desse intervalo, o vencimento informado e a expiração efetiva divergem. **Boleto não é suportado.**

**Contrato corrigido:** o default de homologação é `https://pix-h.api.efipay.com.br`; Efí habilitada exige certificado/chave PEM em base64 já no boot; cancelamento usa `REMOVIDA_PELO_USUARIO_RECEBEDOR` e o mapper reconhece `REMOVIDA_PELO_PSP`. A prova isolada não equivale a homologação real. Ver [credenciais](https://dev.efipay.com.br/docs/api-pix/credenciais) e [estados oficiais](https://dev.efipay.com.br/docs/api-pix/status).

**Env para homologação:** `EFI_CLIENT_ID`, `EFI_CLIENT_SECRET`, `EFI_PIX_KEY`, `EFI_WEBHOOK_TOKEN`, `EFI_CERT_BASE64` e `EFI_KEY_BASE64`. A base padrão já é `https://pix-h.api.efipay.com.br`. A Efí exige certificado emitido na própria conta para homologação e OAuth; o registry recusa ativação sem o par PEM válido.

**Webhook — como a Efí funciona e como este projeto responde:**

1. A Efí só aceita webhook **HTTPS** e, por padrão, exige que o seu servidor valide o certificado de cliente dela já no cadastro (mTLS). Um Cloudflare Tunnel/proxy comum não faz isso — por isso o cadastro usa o header `x-skip-mtls-checking: true` (opção oficial "skip-mTLS"). Sem ele o cadastro falha com *"A autenticação de TLS mútuo não está configurada na URL informada"*.
2. Com o skip, **a autenticação é o token na URL** (a Efí não envia header customizado): a URL cadastrada é `https://SEU-DOMINIO/webhooks/billing/efi?token=<EFI_WEBHOOK_TOKEN>&ignorar=`. O `ignorar=` impede a Efí de acrescentar `/pix` ao caminho. O token fica visível em logs de acesso do proxy — trate-o como segredo e troque-o (editando o `.env` e recadastrando) se vazar. Opcionalmente restrinja no proxy/Cloudflare a origem ao IP da Efí (hoje `34.193.116.226`, conforme a documentação dela).
3. Cadastro (uma vez, ou após trocar o token):

```sh
docker compose run --rm --no-deps core-api node dist/efi-register-webhook.js https://SEU-DOMINIO-PUBLICO
```

O comando usa as mesmas variáveis `EFI_*`, monta a URL acima, chama `PUT /v2/webhook/{chave}` e imprime a URL com o token mascarado. O proxy já encaminha `POST /webhooks/billing/<provedor>`; o 200 de teste que a Efí dispara no cadastro é respondido como `ignored`.

**Eventos:** o payload `{pix:[{endToEndId, txid, valor}, …]}` pode trazer vários Pix por chamada — todos são persistidos e deduplicados por identidade econômica. Cada recebimento e cada devolução confirmada vira movimento imutável de ledger, com valor/data/identificador; estorno parcial, integral e replay não apagam nem duplicam a entrada original. Pix sem `txid`, `info` e dados financeiros incompletos ficam ignorados ou em revisão, nunca quitam por fallback.

**Limites desta integração:** o adapter é coberto por um fake HTTP que espelha os endpoints (OAuth, cob, webhook com a regra do skip-mTLS) — a validação contra a Efí **real** depende das credenciais da conta de homologação, e o mTLS de saída (`EFI_CERT_BASE64`/`EFI_KEY_BASE64`) só é exercitado nessa conta.

### Cadastro e ciclo de vida da OS (Fase 6.5)

Cadastre o contato antes de liberar mensagens financeiras:

- `telefone <nome> <número>` aceita 10 a 13 dígitos com DDI.
- `endereco <nome> | <rua>, <número>, <bairro>, <cidade>/<UF>, <CEP>` usa `|` para separar um nome com espaços do endereço.
- `email <nome> <endereço>` valida o formato básico.
- `autorizar <nome>` libera cobranças no WhatsApp. `revogar <nome>` interrompe novos envios.
- `cliente <nome>` mostra CPF/CNPJ, contato, endereço, consentimento, total de OS, cobrado e recebido.
- `histórico <nome>` mostra as cinco OS mais recentes e o estado da cobrança.
- `cancelar OS <n>` sempre pede confirmação. Para uma OS confirmada, o sistema registra RETURN e recompõe o estoque na mesma transação. Uma cobrança PENDING ou OVERDUE bloqueia o cancelamento até você executar `cancelar cobrança OS <n>`.

Depois de criar uma cobrança (Pix copia-e-cola ou boleto com link de PDF já disponível), o bot só pergunta se deve enviar ao cliente quando há telefone cadastrado e `autorizar` foi executado. A mensagem entra na mesma outbox do sistema, com deduplicação por cobrança.

**Estados internos:** o vocabulário inclui `DRAFT`, `PENDING`, `OVERDUE`, `CONFIRMED`, `RECEIVED`, `PARTIALLY_PAID`, `CANCELED`, `REFUNDED` e `ERROR`. Saldo e relatórios usam o ledger financeiro (recebimentos menos estornos), não `updated_at` nem o último status do gateway. Registros legados sem data financeira continuam visíveis como “legado a conciliar” e não entram em totais por período.

**Webhook financeiro:** `POST /webhooks/billing/:provider` — autenticação por token (`asaas-access-token`), resposta 200 rápida, dedup por `(provider, provider_event_id)`, processamento assíncrono no `/automation/tick`. O mesmo tick faz o sweep diário de vencidas (PENDING com vencimento passado → OVERDUE + aviso único ao operador).

## Emissão fiscal (Fase 7)

A porta `InvoiceProvider` (`core-api/src/providers/invoices/types.ts`) ganhou fluxo de conversa. Seleção por env: `INVOICE_PROVIDER=none|manual` (`none` é o padrão — comandos respondem determinístico sem criar nada).

**Comandos do operador:**

- `emitir NF OS <n> <código-do-serviço>` — resumo → confirmação → solicitação persistida antes de falar com o emissor (estados `READY_FOR_APPROVAL` → resultado do adapter). O código de serviço é informado pelo operador (parametrizado, nunca fixado em código).
- `notas` — solicitações não concluídas (tudo exceto `AUTHORIZED`/`CANCELED`), mais recentes primeiro.

**Regras:** só OS `CONFIRMADA` com valor; exige CPF/CNPJ do tomador (orienta `cpf <nome> <documento>`); uma solicitação ativa por OS/provedor bloqueia nova emissão até `CANCELED`/`REJECTED`; falha de comunicação NUNCA presume perda — o adapter consulta `findByExternalReference` (âncora `OS-<n>-NF<seq>`) e, sem confirmação, a solicitação fica `NEEDS_REVIEW` com `last_error` para conferência manual no emissor.

**Adapter `manual`:** nenhum emissor externo; toda solicitação vira `NEEDS_REVIEW` para emissão humana no Portal Nacional. Para integrar um emissor, implemente a interface (incluindo reconciliação por `findByExternalReference`), registre no `registry.ts` e no enum do `config.ts`. A porta fiscal é independente da porta de cobrança; usar Asaas para receber não obriga usar Asaas para emitir NF.

## Relatórios e automações (Fase 8)

Sob demanda ou agendados, sempre montados por SQL (centavos inteiros, datas em America/Sao_Paulo) e entregues pela outbox existente.

**Comandos do operador:**

- `fechamento` — OS confirmadas do dia, recebido do dia, cobranças abertas (+vencidas) e alertas.
- `relatorio semanal` (ou `relatório semanal`) — OS confirmadas, cobrado e recebido da semana (segunda até hoje) + estado atual.

**Alertas** (aparecem nos dois relatórios, só quando existe pendência): OS incompletas de dias anteriores, notas fiscais não concluídas (`NEEDS_REVIEW` etc., com referência) e materiais no mínimo (`saldo/mínimo unidade`).

**Agendamento e política de envio** (env): `REPORTS_ENABLED` (`true`/`false`, default `true`), `REPORT_DAILY_HOUR` (0–23, default `18` — hora local a partir da qual o tick envia o fechamento do dia), `REPORT_WEEKLY_DAY` (0=domingo … 6=sábado, default `1`=segunda, enviado no mesmo horário). Idempotência por período em `report_deliveries` (`UNIQUE(kind, period_key)`) + `dedup_key` na outbox: tick duplicado ou Core reiniciado nunca gera segunda mensagem.

**Entrega e métricas:** a reserva de período e a outbox nascem na mesma transação; `reserved_at` não significa entregue — só `delivered_at` após `SENT`. Recebimentos/estornos usam a data financeira do ledger. “Cobrado” significa emissão externa válida criada no período, sem `DRAFT`/`ERROR`/cancelada ou lançamento manual, e não duplica a mesma OS. O semanal sob demanda é parcial; o agendado fecha a semana anterior completa.

**Baixa da nota (complemento da Fase 7):** `nota emitida OS <n> <número da NFS-e>` fecha a solicitação ativa como `AUTHORIZED` guardando o número (auditada); `cancelar nota OS <n>` marca `CANCELED` (cancela no emissor quando há id externo). Autorizadas e canceladas saem da lista `notas`.

## Verificação isolada

```sh
npm run verify
```

Roda um projeto Compose separado (`whatscobranca_verify`), ignora o `.env` real (`--env-file /dev/null`), usa um WAHA HTTP falso isolado e um Groq falso (`scripts/test-groq-server.mjs`, cenários `ok/badjson/hallucinated/timeout/500` com ledger) — nunca chama a API WAHA ou Groq de verdade. As portas fixas da prova (API `18082`, n8n `15678`, PostgreSQL `55433`, proxy `18081`, provedores fake `18090`/`18091`) precisam estar livres; em conflito, ajuste `docker-compose.verify.yml` e as URLs em `scripts/verify-http.mjs`. Cobre: HMAC/schema/allowlist (envelope autenticado inválido persiste `INVALID` com 200), deduplicação sob concorrência (incluindo áudio reentregue), fluxo guiado completo, correção, confirmação idempotente, consulta por cliente/dia, mídia/texto vazio, fluxo de áudio ponta-a-ponta (STT → extração → OS com `due_date` → confirmação), fallbacks determinísticos da IA, cap de mídia, STT 5xx com retry limitado, ausência de `GROQ_API_KEY`, expiração, workflow n8n importado e ativo processando uma inbox pendente real, recuperação após reiniciar o Core, constraints de unicidade/FK no PostgreSQL, e restauração de backup em banco novo com valores conferidos. Só reseta os três bancos nomeados **whatscobranca_verify\***, nunca o banco operacional.

## Falhas e incerteza

Inbox e outbox vivem inteiramente no PostgreSQL — reiniciar Core ou n8n não resolve uma pendência por si só. Para inspecionar:

```sh
docker compose exec postgres psql -U whatscobranca -d whatscobranca \
  -c "SELECT id, message_id, state, attempts, last_error FROM webhook_events WHERE state <> 'PROCESSED' ORDER BY position;" \
  -c "SELECT id, reply_to, status, attempts, provider_message_id, last_error FROM outbound_messages WHERE status <> 'SENT' ORDER BY position;"
```

- **Inbox** (`webhook_events`): erro de engine/DB reverte os efeitos da mensagem; depois de 5 tentativas vira `FAILED` visível. Corrija a causa antes de reabrir como `PENDING` manualmente, registrando a decisão em `audit_logs`.
- **Outbox** (`outbound_messages`): rejeição comprovada pelo provedor permite até 5 tentativas antes de `FAILED`. Timeout, socket encerrado ou lease vencida após interrupção ficam `UNCERTAIN` — isso **não comprova falha de entrega**; o sistema nunca reenvia automaticamente um `UNCERTAIN`, e uma saída não entregue (`PENDING`/`LEASED`/`FAILED`/`UNCERTAIN`) bloqueia a próxima mensagem desse operador até resolução manual.
- Para resolver um `UNCERTAIN`: pare o n8n, confira `provider_message_id`/histórico no WAHA, e atualize `status`+`sent_at` (ou reabra como `PENDING`) e grave em `audit_logs` na mesma transação, com justificativa real. Não há endpoint para isso nesta POC — é manutenção manual por SQL.

## Backup e restauração

```sh
npm run backup                                          # gera backups/*.dump (permissão 600)
npm run restore -- backups/arquivo.dump nome_banco_novo  # restaura em banco NOVO
```

O restore recusa o banco operacional, qualquer banco de sistema e **qualquer destino já existente** — nunca sobrescreve. O dump cobre só o schema `public` (domínio da aplicação); o schema `n8n` volta pelo bootstrap do workflow canônico.

**Agendamento e retenção:** `scripts/backup-schedule.sh` é o ponto de chamada para cron/timer/CI já autorizado, mas o repositório não instala serviço no host. Configure `BACKUP_DIR` (preferencialmente volume externo com permissão 0700) e `BACKUP_RETENTION_DAYS`; o mecanismo só remove dumps regulares com o prefixo próprio, usa arquivo temporário + rename atômico e preserva o último válido. Backup externo real e recuperação no ambiente seguem dependentes da configuração local.

## Referência da API

Ver [`openapi.yaml`](openapi.yaml): `GET /health`, `POST /webhooks/waha` e `POST /webhooks/billing/{provider}` (públicas, atrás do proxy) e `POST /automation/tick` (privada, Bearer).

## Para quem for estender isto

Ver [`AGENTS.md`](AGENTS.md) para os invariantes de domínio (dinheiro em centavos, deduplicação, transações, matriz de transição de status) antes de mexer em `core-api/src/domain.ts`.

## Licença

[MIT](LICENSE).
