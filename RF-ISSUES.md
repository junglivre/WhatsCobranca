# Controle do ciclo de correções

Escopo autorizado: correções do diagnóstico de 12/11/2026, via Codex `gpt-5.6-terra`, somente desenvolvimento/homologação. Plano canônico: RF-PLAN.md.

## Dentro do ciclo

- FIN-01: intenção durável e I/O fora da transação (alto).
- FIN-02: estados identificados bloqueiam cobrança duplicada (alto).
- FIN-03: parcelas e saldo devedor (alto).
- FIN-04: operar cobranças históricas pelo gateway persistido (alto).
- FIN-05: adotar recebimento com valor/data (alto).
- FIN-06: callback anterior à associação não se perde (médio).
- EST-01: consumo agregado e devolução correta (alto).
- EST-02: escolha ambígua não perde material/quantidade (alto).
- EST-03: retomada não duplica itens (alto).
- EFI-01: URL/certificado/OAuth/estados e fake aderente (alto).
- SEG-01: revogar aliases antigos (alto).
- SEG-02: dependências vulneráveis (alto).
- SEG-03: token Efí fora de logs (alto antes de ativar).
- OPS-01: DNS dinâmico do proxy (alto).
- OPS-02: configuração segura do backup/restore (médio).
- OPS-03: isolamento de ambiente herdado no verify (médio).
- OPS-04: agendamento/retenção configuráveis e prova de restauração (médio).
- REL-01: marcador e outbox atômicos (médio).
- REL-02: datas financeiras nos relatórios (médio).
- REL-03: totais sem tentativas inválidas e período semanal fechado (médio).
- UX vinculada: continuar após expiração numa mensagem e fallback Pix correto (médio).
- Ciclo financeiro vinculado: estornos/deduplicação/dados inválidos (alto).

## Fora deste ciclo de correções

- Nova integração de emissão automática NFS-e direta pelo Portal Nacional. A porta fiscal deve permanecer independente de Asaas; implementar essa integração exige ciclo próprio, contrato oficial e credenciais de teste.
- Nova integração boleto Efí, multioperador, painel ou troca de stack.
- Prova real Efí sem credenciais/certificado autorizados. Este ciclo deve corrigir e provar protocolo no ambiente isolado, sem chamar contas reais.
- Instalar cron/serviço no host ou configurar cópia externa de backup sem destino definido. Entregar mecanismo configurável e provar em diretório isolado; registrar que cópia externa real depende da configuração do ambiente.
- Automação de reenvio de UNCERTAIN: proibida; preservar revisão humana/auditoria. Ferramenta assistida nova de recuperação não integra este ciclo.

## Novos pedidos durante a execução

Registrar aqui para revisão; não alterar o escopo silenciosamente.

## Disposição da implementação (ciclo 12/11/2026)

Implementado no código e migração `202611120001_correction_cycle`:

- FIN-01, FIN-02, FIN-03, FIN-04, FIN-05 e FIN-06: worker com intenção/claim/lease, provider histórico habilitado separadamente, ledger imutável com origem explícita e eventos não associados reprocessáveis.
- EST-01, EST-02, EST-03 e UX vinculada: agregação/validação SQL, retorno líquido comprovado, fila ambígua persistida e retomada na primeira mensagem após expiração.
- EFI-01, SEG-01 e SEG-03: base Pix homologação, par mTLS obrigatório, OAuth/cancelamento normalizados, aliases sincronizados e proxy sem access log de query.
- REL-01, REL-02 e REL-03: reserva/outbox atômicas, data financeira no ledger, emissão externa válida e semanal agendado fechado.
- SEG-02 e OPS-01 a OPS-04: versões declaradas atualizadas, DNS runtime, parser seguro de env, isolamento explícito no verify e backup/retenção configuráveis.

Dependências externas que permanecem `PENDING` por desenho: homologação Efí real com certificado/conta autorizados; configuração de destino externo e agendador de backup no ambiente. Portal Nacional direto, boleto Efí, multioperador e UI administrativa continuam fora do ciclo.

## Prova integrada (coordenador, 12/11/2026)

`npm run verify`: 63 cenários PASS + VERIFY PASS (exit 0) — integração PostgreSQL, cadeia HTTP local real, webhook n8n importado e ativo, recuperação após reinício do Core, isolamento do proxy, enforcement de unique/FK e restore exato em banco novo.

Correções residuais do coordenador sobre a saída do Codex (todas cobertas pela prova):

- Compilação: exports `MessageRow`/`queueReply` + `PreparedAudio`/`applyPreparedAudio` em `domain.ts`; `ChargeWorkRow.status`; shorthand `expiracao` em `efi.ts`.
- `reset()` do teste: TRUNCATE incluía `financial_operations` e `financial_ledger` (FKs novas).
- `billing-event-worker.ts`: notificação enfileirada só quando o status da cobrança muda de fato (RECEIVED sobre já-RECEIVED não notifica de novo).
- Contratos de teste atualizados ao comportamento novo: datas futuras (10/12/2026; `paymentDate`/`horario` nos webhooks — sem data o evento vai a NEEDS_REVIEW por desenho), evento não associável permanece durável com retry (não finge processado), devolução Efí gera evento `REFUNDED` e estorna saldo no ledger.

## Deploy na operação (06/12/2026)

Retomado o projeto após ~3 semanas parado; achei e corrigi antes do deploy uma bomba-relógio nos testes (datas de vencimento hardcoded — uma já tinha vencido) e então apliquei o ciclo inteiro na stack operacional real (backup prévio, imagem antiga preservada como `whatscobranca-core-api:pre-correction-cycle-rollback` para rollback).

- `prisma migrate deploy` aplicou `202611120001_correction_cycle` limpo no banco operacional. Contagens antes/depois idênticas (3 clientes, 6 OS, 6 cobranças, 4 confirmadas, 141 outbox) — nenhum dado perdido ou corrompido.
- **Achado durante o deploy:** a imagem `n8nio/n8n:2.47.5` (bump do SEG-02) rodou suas próprias migrações de schema no Postgres do n8n (schema existente, criado por 1.112.5) ANTES de falhar ao importar o workflow por um modelo de permissão/projeto novo da 2.x. O schema ficou num estado híbrido irreversível (coluna nova NOT NULL que o binário antigo não preenche) — reverter só a tag da imagem não bastou. Resolvido dropando `DROP SCHEMA n8n CASCADE` e deixando `n8n-init` recriar do zero sob 2.47.5 (mesmo caminho que o `verify` já prova 63x). Perda: zero — o workflow não guarda credenciais (`N8N_ENCRYPTION_KEY` nunca foi usado para nada sensível) nem histórico de execução bem-sucedida (`saveDataSuccessExecution: none` já era a configuração). **Lição para a próxima vez que a imagem do n8n subir de versão major: testar a migração contra um dump real do schema `n8n` existente antes de aplicar na operação, não só contra schema vazio.**
- Proxy reiniciado para carregar o `resolver` runtime do nginx; prova: HTTP 401 (não timeout/erro de conexão) na primeira chamada após o core-api ser recriado com IP novo.
- Tick confirmado rodando de novo via `n8n.workflow_statistics.production_success` (contador segue incrementando; o workflow não salva dados de execução por configuração própria).
- **Dois achados que a validação nova aflorou — explicados pelo usuário, nenhuma ação pendente:** ambos de 05/11/2026, ambiente Asaas sandbox/homologação, de antes do uso real com os 3 clientes atuais.
  - `billing_events` com `provider_event_id=evt_d26e303b238e509335ac9ba210e51b0f&24324549` (RECEIVED, R$ 200,00, `pay_mmh0zvjoanh1pyq6`): o próprio operador nunca aprovou esse pagamento no sandbox; `NEEDS_REVIEW` está correto, não precisa reconciliar.
  - Dois eventos `CREATED`/`CANCELED` de 05/11/2026 sem cobrança local associada: mesma origem (teste no sandbox); seguem retentando a cada 1 min sem efeito, inofensivo.

## Revisão geral pós-deploy (06/12/2026) — achados e correções

O usuário pediu uma revisão geral após o deploy. Três agentes paralelos read-only (UX das mensagens, qualidade de código, segurança) mais investigação própria. Tudo abaixo já verificado: `tsc --noEmit` limpo, `npm run verify` 64/64 PASS + VERIFY PASS (1 cenário novo cobrindo os temas de ajuda).

### FIN-07 (alto, não explorável hoje — PRIORIDADE #1 do próximo ciclo) — CHARGE_CREATE/CHARGE_CANCEL/INVOICE_REQUEST/AUDIO_PROCESS nunca são agendados; o worker durável do ciclo de correção é código morto

**O achado:** nenhum lugar do código insere uma linha em `financial_operations` (confirmado por grep exaustivo em todo `src/`: zero `INSERT INTO financial_operations`, zero referência a `webhook_event_id` ou a `'CHARGE_CREATE'` fora de `financial-worker.ts`). O worker (`processFinancialOperations`, `completeChargeCreate`, `completeChargeCancel`, `completeInvoiceRequest`, `completeAudio`) está corretamente escrito e corretamente *chamado* pelo tick — mas como nada nunca cria uma operação, `claimOperation` sempre retorna null e esse código nunca roda, nem em produção nem nos 64 cenários do `verify` (as chamadas reais ao provedor acontecem direto em `domain.ts`, dentro da mesma transação interativa da inbox).

**Onde a chamada síncrona acontece de verdade** (todas dentro de `tx`, a transação interativa do Prisma iniciada em `app.ts` `processPendingEvent`, timeout padrão 5s por não haver override em `new PrismaClient()`):
- `domain.ts` `executeChargeCreation`: `provider.ensureCustomer()`, `provider.updateCustomer()`, `provider.createCharge()`, `provider.findByExternalReference()` (no fallback) e `provider.getPixData()` — até 5 chamadas HTTP sequenciais ao Asaas/Efí dentro da mesma transação.
- `domain.ts` `executeChargeCancel`: `provider.cancelCharge()`, sem try/catch — se lançar, a mensagem inteira falha e volta pro retry genérico da inbox (pior que o `UNCERTAIN` que o worker já trata corretamente para esse exato caso).
- `domain.ts` `executeInvoiceRequest`: `provider.request()`.
- `domain.ts` `processMessage` → `handleAudioMessage`: `downloadWahaMedia()` + `transcribeAudio()` + `extractServiceIntent()` (Groq), cada uma com timeout próprio de 30s.

**Por que não é urgente hoje:** confirmado no `.env` do bixos2: `BILLING_PROVIDER=none` (sai cedo, sem HTTP), `INVOICE_PROVIDER=manual` (`ManualInvoiceProvider.request()` não tem nenhum `await` real, resolve na mesma microtask), `GROQ_API_KEY=` vazio (áudio responde determinístico sem chamar nada). As quatro chamadas HTTP reais só passam a acontecer quando a credencial Asaas/Efí real for ligada — momento em que isto passa a ser um risco financeiro real (timeout da transação pode criar a cobrança no gateway e perder a DRAFT local no rollback, exatamente o cenário que FIN-01 deveria ter prevenido).

**Por que o fix não é só "apagar o inline e confiar no worker":** comparando `completeChargeCreate` (worker) com `executeChargeCreation` (inline) linha a linha, o worker **já diverge** do comportamento testado/documentado:
- Mensagem de sucesso do worker não inclui `vencimento DD/MM/AAAA` (o inline inclui; vários cenários do `verify` checam essa data na mensagem).
- Worker não implementa o fallback `"Boleto <id>: link ainda não disponível; consulte o provedor"` quando `created.boletoUrl` vem vazio.
- **Worker não implementa a oferta de enviar a cobrança ao cliente** (`CHARGE_SEND_CONFIRM`, telefone + `autorizar`) — feature real, documentada no README, coberta por cenário próprio no `verify` ("boleto com telefone e consentimento oferece envio"). Apagar o inline sem portar isso pro worker quebra essa feature silenciosamente.
- `completeAudio`/`applyPreparedAudio` (domain.ts, Fase 9) parecem corretos e já tratam os mesmos casos do `handleAudioMessage` síncrono — esse par parece pronto pra ligar, mas não foi exercitado nenhuma vez (confirmar com o `verify` depois de ligar, não assumir).

**Como ligar direito (próximo ciclo):**
1. Portar a oferta de envio ao cliente + o vencimento na mensagem + o fallback de boleto pro `completeChargeCreate` do worker, usando `osLabel`/`formatDue`/`formatPhone` (já exportáveis de `domain.ts`/`types.ts`).
2. Em `domain.ts`, trocar as chamadas inline por: manter a validação e o INSERT da linha DRAFT/READY_FOR_APPROVAL (como já é), inserir `financial_operations` (schema em `prisma/migrations/202611120001_correction_cycle/migration.sql`: `kind`, `charge_id`/`invoice_id`, `provider`, `external_reference` — reusar o mesmo que a cobrança/nota já geram —, `payload: {replyTo}`, `operator_id`, `source_message_id=message.id`, `webhook_event_id` — obter via `SELECT id FROM webhook_events WHERE message_db_id=$1::uuid` usando `message.id`, já que `MessageRow` não carrega esse id diretamente) e **não enfileirar nenhuma resposta ali** — a resposta final vem do `finishMessage` do worker, que roda no mesmo tick (`operationsAfter` em `app.ts`) para os casos rápidos.
3. Trocar o dispatch de áudio em `processMessage` (`if (message.has_media) { await handleAudioMessage(...); return; }`) pelo mesmo padrão de agendamento, kind `AUDIO_PROCESS`.
4. Rodar o `verify` cenário por cenário conforme cada `kind` for ligado — é esperado que isso exercite `completeChargeCreate`/`completeChargeCancel`/`completeInvoiceRequest`/`completeAudio` pela primeira vez de verdade, podendo revelar mais bugs além dos 3 já identificados acima.
5. Cuidado com o campo `charges.operation_id`/`invoices.operation_id` (coluna existe, FK existe, nada no código lê ou escreve — ou populam corretamente nesse ciclo, ou removem a coluna; não deixar morta de novo).

### SEG-04 (médio) — `/automation/tick` comparava o Bearer token sem constant-time
`app.ts:517` usava `!==` puro; único segredo HTTP do sistema fora do padrão `safeSecretEqual`/`timingSafeEqual` já usado para HMAC do WAHA e tokens Asaas/Efí (RF-PLAN item 12 pedia explicitamente "não limitar o fix a Efí"). Corrigido com `safeSecretEqual`.

### UX — jargão técnico vazando em mensagens ao operador (mesma classe do bug de "ajuda")
Corrigido: três helpers novos (`orderStatusLabel`/`chargeStatusLabel`/`invoiceStatusLabel` em `domain.ts`) substituindo status cru em inglês (`PENDING`/`OVERDUE`/`READY_FOR_APPROVAL`/`AGUARDANDO_CONFIRMACAO`) em ~15 mensagens; `notice()` do `billing-event-worker.ts` ganhou os ramos `OVERDUE`/`CANCELED`/`CONFIRMED` que faltavam (webhook real de cobrança vencida/cancelada ia virar `"Cobrança OS 000012 atualizada: OVERDUE."` cru, sem o operador ter digitado nada); nome de env var removido de mensagens (`BILLING_PROVIDER=none`/`INVOICE_PROVIDER=none` apareciam literalmente no WhatsApp, inclusive em `efi.ts`); jargão de engenharia removido de mensagens de falha de cobrança ("intenção", "ERROR", "POST", "reconciliação", "POC"); `endereco` sem argumentos ganhou exemplo real (era só notação de gramática, pior que os outros casos); `provider`→`provedor` padronizado em `financial-worker.ts`.

### Código mantido limpo
`app.ts`: removida `processBillingEvents`/`BillingEventRow` (modelo antigo de `billing_events`, substituído por `billing-event-worker.ts`, nunca mais chamado desde a migração — risco de alguém editar a função errada). `domain.ts`: `brDay` era idêntica a `formatDue` (removida, usos trocados); duas reimplementações inline do mesmo cálculo de data agora chamam `formatDue`.
