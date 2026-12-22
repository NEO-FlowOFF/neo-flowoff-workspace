<!-- markdownlint-disable MD003 MD007 MD013 MD022 MD023 MD025 MD029 MD032 MD033 MD034 -->
# NEØ FlowOFF · Meta

```text
========================================
      META CAPABILITY MATRIX · 02
========================================
22/12/2026 · 03h18 BRT · Somente leitura
========================================
```

## ⟠ Decisão

**NO-GO para operar WhatsApp de terceiros.** O piloto próprio chegou ao
destinatário. Não há retorno correlacionado no CRM nem aprovação das permissões
comerciais do ENGINE. A propriedade atual não foi identificada como causa da
falha inbound.

GO vale somente para o recorte comprovado. NO-GO indica critério de aceite não
atendido. BLOCKED identifica dependência impeditiva. UNKNOWN indica evidência
insuficiente. Datas sem ano pertencem a 2026, horários em BRT. A fonte entre
colchetes identifica o ambiente e a data da leitura.

────────────────────────────────────────

## ⧉ P0 · Histórico recuperado

[H] Meta Developers, leitura de 22/12. Consultei Requests, Activity Log, Inbox e
Archived dos dois aplicativos. As datas dos alertas sem ano seguem o contexto do
painel. O histórico visível não garante cobertura de itens excluídos.

- 07/03/2025 · Ads Manager em Live segundo alerta arquivado.
- 20/03 · Ads Manager submetido no registro de atividade. Parecer às 13h17
  aprovou somente `public_profile`. A submissão declarou acesso disponível ao
  revisor. Data Use Checkup concluído separadamente. ENGINE recebeu boas-vindas
  da Marketing API.
- 26/05 · Ads recebeu aviso de versões anteriores à v26 da Marketing API. Isso
  não determina a versão do webhook WhatsApp.
- 29/06 · Alerta de Live do ENGINE. Em 08/07 a empresa enviou Access
  Verification. Em 09/07 a Meta confirmou a Flowoff Agency como Tech Provider no
  processo então vigente.
- 23/07 a 09/08 · Preparação local descrita em [L]. Ads recebeu alerta de Live
  em 31/07.
- 20–21/08 · ENGINE recebeu pedido de renovação de acesso a dados, enviou e
  concluiu em 21/08. Novo aviso de Live em 22/08.
- 29/08 e 14/09 · Ambos receberam aviso e depois restrição por violação. Nenhum
  parecer visível classificou esses eventos como rejeição de App Review. Em
  22/12 ambos mostravam zero ações obrigatórias. A causa e a decisão formal de
  encerramento permanecem UNKNOWN. Recuperar o parecer de enforcement antes de
  afirmar regularização.
- 09/10 · Anúncio da retirada de Access Verification. A página atualizada em
  23/10 classifica o processo como legado [O].
- 15/12 · ENGINE voltou a Live segundo a caixa de alertas. Ads teve alteração de
  contas autorizadas em 15 e 19/12.
- 22/12 · ENGINE com três novas permissões em rascunho e `email` para renovação.
  Ads publicado com rascunho vazio e uma revisão anterior. Nenhuma rejeição
  explícita localizada.

[L] Git local de neo-flw-landing, todas as referências disponíveis, inspecionado
em 22/12. Histórico dos dois documentos em de2445a, 55fec17, 8329420, b1c3530,
e120847 e 414255a. Login configurado em 8848e3b e 4179e07, migração em 9768505,
sessão em 56165bf e validação de nome em 1b5a15f. A palavra “homologado” em
04b9844 é uma alegação editorial.

- [Runbook][run] linhas 8–62, 169–256. Contém textos das três permissões,
  contrato de exclusão, roteiro, endpoints de demonstração e verificações
  prévias.
- [Pacote v4][pkg] linhas 26–53, 86–151 e 230–262. Contém justificativas,
  challenge, exclusão, roteiro e checklist. Mantém o domínio e callback
  observados. A auditoria anterior em
  `docs/AUDITORIA_META_NEO_GROWTH_SYSTEM_IMPLEMENTACAO.md` da landing cita o
  antigo `/api/meta-webhook`, divergente do painel.
- Busca em arquivos locais, histórico de nomes da landing, Drive conectado por
  título e Gmail Agência/Pessoal por IDs, nome, escopos e assuntos. Sem
  comprovante adicional de upload, vídeo final identificado ou parecer WhatsApp.
  Cobertura limitada aos acervos acessíveis e termos pesquisados.

```text
GO · Preparação documental [L]
Depende do fluxo demonstrável. Os dois roteiros existem.
Falta revisar promessas de gestão de templates, lista de empresas,
isolamento por WABA e entrega inbound. Confrontar com P1 antes de gravar.

NO-GO · Demonstração conforme runbook [L]
functions/api/whatsapp/{send,templates}.js devolvem 410 localmente.
Dependem do provider. Identificar rotas reais e acesso do revisor.
Não houve POST de teste.

UNKNOWN · Entrega do pacote WhatsApp [H, L]
Depende de recibo ou parecer ligado ao ENGINE. Nenhum localizado.
Preservar rascunho e procurar ID de eventual submissão anterior.

GO · Facebook Login for Business configurado [H, L, W]
Configuração Embedded 1322930417561011 coincide com a página pública.
src/data/config.json e src/scripts/meta-signup.ts:124,255,288
ligam FB.login e config_id a /api/meta/embedded-signup.
Depende de autorização OAuth. Conferir escopos efetivamente retornados.

BLOCKED · Embedded Signup completo [L, R, D]
functions/api/meta/embedded-signup.js encaminha ao provider.
src/index.ts:660–790 e src/meta-embedded-signup.ts:99–189
trocam código, persistem e notificam o CRM de forma assíncrona.
src/meta-operations.ts descreve subscribed_apps, sem execução
comprovada nessa cadeia. Faltam vínculo e consumo por cliente.
Correlacionar autorização, WABA, número, inscrição e registro CRM.

GO · Páginas públicas [W]
GET 200 em /privacy/, /terms/, /excluir-dados/ e /conectar-whatsapp/
em neoflowoff.agency. Dependem da landing. Revisar conteúdo vigente.

UNKNOWN · Exclusão funcional [L, W]
functions/api/meta/data-deletion.js prevê encaminhamento.
A página pública não prova execução. Recuperar recibo sanitizado
do callback /api/meta/data-deletion e conclusão no backend.
```

────────────────────────────────────────

## ⨷ P1 · Produção

[B] Baseline fornecida, Graph v25.0 de 21/12. Flowoff Agency verificada,
proprietária dos dois apps. Neo:One verificada via WABA, modalidade SELF,
APPROVED, AVAILABLE, número CONNECTED/GREEN e ENGINE inscrito. Não repeti as
consultas autenticadas à Graph.

[R] Railway production em 22/12. Projeto neo-growth-system, serviço
neo-provider-messaging, deploy f05bb4c4 de 18/12 com SUCCESS. Conferi variáveis
do serviço e comparações no contêiner ativo. O deployment não informou commit. O
código local do provider em 893180b explica caminhos possíveis, sem garantia de
paridade binária.

[D] PostgreSQL Railway em 22/12. Consultas agregadas em transações READ ONLY
encerradas com ROLLBACK. Sem leitura de conteúdo de conversas ou do cofre de
tokens.

[W] Painel WhatsApp e GET públicos em 22/12. Logs HTTP Railway desde 15/12 às
08h29 até a consulta de 22/12, 338 entradas retornadas, última observada em
22/12 às 02h47. Logs de aplicação dos deploys 2e6fa7d8 e f05bb4c4. Limites de
retenção e cobertura impedem inferir ausência universal de tráfego.

```text
GO · Identidade do provider [B, R]
ENGINE 1500002841696407 · WABA 1088669770361448
META_BUSINESS_ID 966747715317311 aponta para Neo:One.
Flowoff 227957544965390 detém o app. Os aliases de número coincidem
e o ID coincide com o local do provider. Graph v25.0 configurada.
Depende da atribuição de ativos ao principal de execução.
Validar essa atribuição antes de qualquer mudança de proprietário.

UNKNOWN · Divergência local [B, R]
Landing .env usa WABA 1343945640668547. Temporário e SDR local
usam 26958411313796411. Graph 100/33 e OAuth 190 no temporário.
Isso não comprova exclusão. No Railway do SDR não apareceram
WABA_ID ou META_APP_ID. Há CAPI, Pixel e ponte para Growth.
Verificar consumidores e variáveis implantadas da landing
antes de decidir se as referências locais estão obsoletas.

GO · Outbound próprio histórico [R, D, W, G]
18/12 13h12min23s · piloto 8853ec1a, CRM → provider → Meta.
Um sent com ID Meta no deploy atual e recebimento físico confirmado
pelo operador. CRM contém um outbound sent e nenhum inbound.
O deploy anterior também registra sent com ID, sem vínculo provado.
Depende do número e credencial de envio. Preservar correlação original.
A disponibilidade atual de novos envios permanece UNKNOWN.

GO · Configuração de webhook [B, W]
https://whatsapp.neoflowoff.agency/webhook
messages v25.0 Subscribed. GET 200 em 18/12 às 13h06 e 13h11.
Depende de assinatura, inscrição da WABA e entrega de eventos.
Conferir histórico de tentativas Meta do piloto.

NO-GO · Inbound e recibos E2E [D, W, G]
Único POST /webhook observado em 18/12 às 12h48, HTTP 401.
Há invalid_signature no log. Origem não atribuída. Anterior ao piloto.
Zero POST observado após o envio, apesar da resposta relatada.
Sem delivered/read/failed correlacionado. Primeiro ponto sem prova
é a chegada do POST ao provider. Investigar entrega Meta, override
e coexistência do número. Não atribuir causa a App Review ou SDR.

BLOCKED · Encaminhamento direto [R]
WEBHOOK_URL vazio no runtime, WEBHOOK_SECRET presente no serviço.
src/whatsapp.ts:380–390,494,558 exige destino e segredo.
Não há destino SDR comprovado. Confirmar se este ramo é desejado.
A falta de destino não explica a ausência de POST na borda.

UNKNOWN · Provider → Growth → CRM [R, D]
src/index.ts:1005–1068 emite META_WHATSAPP_MESSAGE e
META_WHATSAPP_STATUS_* para neo-event-ingestor /events.
INGESTOR_URL e CRM_CORE_URL internos presentes. Assinatura configurada.
neo-crm-core/src/index.ts:933–974 trata ambos. O ingestor também
tem /webhook/meta, distinto do callback ativo. Falta evento real.
Correlacionar ID Meta, aceite, fila e persistência. HTTP 200 inicial
não garante conclusão do processamento assíncrono.

UNKNOWN · Consumo por SDR e NEXUS [R, G]
chat-as-a-protocol / neo-sdr-chat, src/lib/growth-bridge.ts:254–307
e diagnóstico de 18/12 comprovam sentido SDR → Growth, HTTP 202.
Não foi localizada assinatura explícita de META_WHATSAPP_MESSAGE
no config/ecosystem.json do neobot-orchestrator.
NEXUS_SECRET não comprova publicação no hub. Localizar rota,
assinatura efetiva e confirmação de consumo com o mesmo evento.

NO-GO · Operação multicliente [D, R]
public.meta_connections = 0. provider_messaging.meta_connections = 2,
stored em 21 e 22/08 UTC, ambos sem WABA, telefone ou escopos.
Origem UNKNOWN. Não há base para contar dois clientes conectados.
META_WABA_DOMAIN_MAP sem valor. O emissor usa domínio padrão.
O /send usa número e token de ambiente (src/index.ts:594–604).
Exigir prova de seleção de credencial e isolamento por WABA.
```

[G] [Estado Growth de 18/12][state], commit 24e4f58, e [conferência do
piloto][pilot]. O registro anterior de zero conexões exige qualificação por
schema. Não houve reenvio, replay ou alteração do fallback neo-whatsapp-connect.

────────────────────────────────────────

## ⍟ P2 · Acesso comercial

```text
GO · Verificação histórica Flowoff [H, O]
Resultado Verified de 09/07 para a empresa. Processo legado.
Depende do escopo da evidência. Arquivar como histórico.
Não abrir nova Access Verification.

BLOCKED · WhatsApp Tech Provider do ENGINE [H, W]
Quickstart em 22/12 mostra Business verification completed e
App review incomplete. Depende de aprovação e fluxo demonstrável.
Resolver as lacunas de P0 e P1 antes de submeter.

NO-GO · Advanced Access WhatsApp para terceiros [H, B]
whatsapp_business_messaging e whatsapp_business_management
estão em Standard, Active (1), No App Review requested.
Indispensáveis respectivamente para envio e gestão/inscrição
de ativos no fluxo proposto. Separar a demonstração de cada uso.
Grants do token próprio não concedem Advanced Access ao app.

UNKNOWN · Necessidade de business_management [H, L]
Standard, Active (14), em rascunho. A justificativa promete listar
empresas administradas. Não encontrei chamada me/businesses
na cadeia inspecionada. Exigir endpoint e finalidade antes de incluir.

NO-GO · Uso avançado de whatsapp_business_manage_events [H, R]
Standard, Ready to use (0), fora do rascunho. Nenhum fluxo auditado
exige eventos comerciais por WABA. Manter fora sem caso concreto.
Pixel/CAPI do SDR é uma integração distinta.

GO · Inventário adicional ENGINE [H]
email Advanced, em renovação no rascunho. public_profile Standard
apesar de live na Graph. ads_read e ads_management Standard.
Não inferir acesso comercial de outro app. Validar por caso de uso.

GO · Ads Manager 470678155999569 [H]
Submissão 470678209332897 de 20/03, 13h17, aprovou public_profile.
Login mostra Ready to publish para esse escopo e Ready for testing
para email. Demais campos pessoais aparecem como Add.
Depende do login implementado. Nenhuma aprovação de email demonstrada.
Manter somente escopos usados e revisar evidência de login real.

UNKNOWN · Marketing API comercial do Ads Manager [H, L]
Manage app ads vinculado à Flowoff verificada e duas contas.
O painel não exibiu nível para ads_read ou ads_management nesse app.
Não localizei operação de campanhas por API nos nós auditados.
Para relatórios via API avaliar ads_read. Para escrita, ads_management.
Vinculação de contas não prova consentimento ou gestão de terceiros.
Confirmar endpoint, principal, conta e escopo antes de ofertar.

UNKNOWN · BSP / Solution Partner [H, W]
Partner Solutions exibiu opção de criação, sem credencial de parceiro.
Exigir confirmação nominal do programa antes de anunciar essa condição.
```

────────────────────────────────────────

## ◬ P3 · Titularidade

Análise de cenários em 22/12 sobre [B, H, R, W]. Os efeitos futuros abaixo são
riscos a verificar por aplicativo. Não há confirmação de portabilidade de
aprovações ou elegibilidade para transferência.

**GO · Manter a propriedade atual para continuidade própria.** Preserva a
configuração observada do ENGINE e do Ads Manager, sem mudança planejada de IDs,
tokens, permissões, configuração de login ou callback. Depende da administração
Flowoff e das atribuições Neo:One. A separação fiscal permanece. Inventariar
administradores, emissor dos tokens e vínculos de cada ativo. O bloqueio
comercial continua.

**BLOCKED · Manter e compartilhar por autorização para terceiros.** Cenário
preferido para avaliar expansão sem deslocar os apps. Depende de consentimento
por empresa, papéis mínimos, atribuição de WABA, número e contas de anúncios
conforme o caso. Preservar os IDs e testar separadamente revogação, credencial
por cliente, inscrição e roteamento dos webhooks. Há risco de acesso cruzado com
domínio e token globais. Compartilhamento não resolve o App Review. Primeiro
demonstrar isolamento e obter aprovação do fluxo aplicável.

**UNKNOWN · Transferir para Neo:One.** A propriedade fiscal ficaria alinhada à
WABA própria. A verificação histórica da Flowoff não comprova qualificação da
destinatária. Confirmar com a Meta se cada app admite transferência, restrições
históricas, destino do rascunho, aprovação de public_profile, níveis de acesso,
login e contas vinculadas. Mapear usuários de sistema, eventual reautorização e
impacto sobre tokens e segredos de assinatura. Exigir plano de continuidade do
callback, inscrições, deduplicação e retorno antes de qualquer mudança. Avaliar
Ads separadamente. Nenhuma evidência exige mover ambos para concluir o
onboarding.

────────────────────────────────────────

## ⦿ Fontes e limites

- [ENGINE · Requests][er] · [Permissões][ep] · [Arquivo][ea]
- [Login empresarial][ec] · [Quickstart][eq] · [Webhook][ew]
- [Ads · Parecer][af] · [Casos de uso][ac] · [Atividade][al]
- [O] [Aviso oficial de outubro][oct] e [documentação legada][av]
- [L] [Implementação da landing][ui] · [Provider][pr] · [CRM][crm]

A matriz distingue estado observado, histórico informado e condições futuras.
Nenhuma submissão, alteração de ativo, mensagem, execução de campanha, deploy ou
publicação foi realizada.

## ⧗ Adendo de Evidências · 22/12/2026 (05h20–14h23 BRT)

Evidências adicionais coletadas em produção (`Graph API v25.0` e logs Railway)
após a baseline de `03h18 BRT`. O veredito geral permanece inalterado:
**NO-GO para operar WhatsApp de terceiros.**

### Graph API `v25.0` (consultas ao vivo)

```text
GO · App subscriptions [H, R]
GET /v25.0/1500002841696407/subscriptions → active=true
callback_url = https://whatsapp.neoflowoff.agency/webhook
messages (v25.0) + 8 campos de conta/template inscritos.
Ausentes na leitura de 05h20 BRT: smb_message_echoes e smb_app_state_sync.

GO · Identidade e saúde WABA / Business / App [R]
WABA 1088669770361448 (neoone) → APPROVED / verified / AVAILABLE.
BUSINESS 966747715317311 → AVAILABLE.
APP 1500002841696407 → AVAILABLE (App Mode: Live confirmado em tela).
debug_token (SYSTEM_USER): is_valid=true, expires_at=0, escopos
whatsapp_business_management, whatsapp_business_messaging, public_profile
(sem business_management → HTTP 403 #200 em /{biz}/owned_whatsapp_business_accounts).
Nota: painel Meta aberto mostra business_id=227957544965390 (Flowoff Agency),
enquanto META_BUSINESS_ID no Railway aponta para 966747715317311 (Neo:one I.S.).

BLOCKED · Estado Coexistence do número 1257496907454505 (+55 62 8274-4565) [R]
status=CONNECTED · quality_rating=GREEN · platform_type=CLOUD_API · account_mode=LIVE
messaging_limit_tier=TIER_250 · verified_name=neoone · name_status=NON_EXISTS
is_on_biz_app=true · code_verification_status=NOT_VERIFIED
health_status phone: can_send_message=LIMITED ("display name not approved yet").
Erros 138024/138025 (can_receive_call_sip=BLOCKED) são exclusivos de voz SIP.
Operador confirmou recebimento da mensagem real apenas no WhatsApp Business App.
```

### Prova sintética ponta-a-ponta e Opção A (`22/12/2026`)

```text
GO · Webhook sintético messages v25.0 (12:12:57Z / 09:12:56 BRT) [R, W]
TLS + Client Certificate/mTLS + x-hub-signature-256 aprovados no Railway.
neo-provider-messaging → inbound_received (from=163****, id=ABGGFlA5Fpa)
  → meta_event_emit META_WHATSAPP_MESSAGE (http_status=202)
neo-event-ingestor → accepted (event_id=29d86b49-bf86-41b4-b1e8-6704abdad632)
neo-crm-core → processing → bloqueado por allowlist fail-closed (16315551181)
Conclusão: mTLS no ingress railway-hikari (sem CertificateRequest) não bloqueia
entrega HTTP; autenticação efetiva permanece via x-hub-signature-256.

GO · Re-sync Opção A WABA subscribed_apps (09:19 BRT) [R]
POST /v25.0/1088669770361448/subscribed_apps → 200 {"success":true}
Restaurado override_callback_uri=https://whatsapp.neoflowoff.agency/webhook
→ 200 {"success":true} (challenge GET aprovado sem erro) e confirmado via GET.

UNKNOWN · Pico invalid_signature (13:41:59Z–13:43:42Z / 10:41–10:43 BRT) [R]
8 requisições POST /webhook rejeitadas com status="invalid_signature".
Origem ainda não atribuída. Não alterar META_APP_SECRET antes de investigar
(o Test oficial do App 1500002841696407 passou HMAC em 12:12:57Z).
```

### Estado dos pilotos e próximo gate

- `neo-sdr-chat` (`48db153b`, `2f1d5d4`): número oficial reconciliado para
  `5562982744565` (`+55 62 8274-4565`), `23/23` testes e ASI1 `HTTP 200`.
- `neo-crm-core` (`95e38dc2`): allowlist fail-closed ativa para o piloto
  `flowoff`; `THAY TATTOO INK` isolada e desativada.
- **Próximo passo:** ativar `smb_message_echoes` e `smb_app_state_sync` na UI
  Meta, investigar os 8 `invalid_signature` (`13:41–13:43Z`), enviar nova
  mensagem real para `+55 62 8274-4565` e capturar `wa_id` + cadeia E2E. Se
  seguir retido no app do celular, aprovar display name `neoone` e/ou concluir
  verificação OTP/Coexistence (Opção B dedicada exige GO explícito).

────────────────────────────────────────

[run]:
  neo-flw-landing/docs/meta-app-review.md

[pkg]:
  neo-flw-landing/docs/meta-final-package-v4.md

[state]:
  ../neo-growth-system/STATE.md

[pilot]:
  ../docs/CONFERENCIA_GROWTH_PRODUCAO_2026-12-18.md

[er]:
  https://developers.facebook.com/apps/1500002841696407/app-review/submissions/

[ep]:
  https://developers.facebook.com/apps/1500002841696407/app-review/permissions/

[ea]:
  https://developers.facebook.com/apps/1500002841696407/alerts/archive/

[ec]:
  https://developers.facebook.com/apps/1500002841696407/business-login/configurations/

[eq]:
  https://developers.facebook.com/apps/1500002841696407/whatsapp-business/wa-dev-quickstart/

[ew]:
  https://developers.facebook.com/apps/1500002841696407/whatsapp-business/wa-settings/

[af]:
  https://developers.facebook.com/apps/470678155999569/app-review/submissions/feedback/?submission_id=470678209332897

[ac]:
  https://developers.facebook.com/apps/470678155999569/use_cases/

[al]:
  https://developers.facebook.com/apps/470678155999569/activity-log/

[oct]:
  https://developers.facebook.com/blog/post/2026/10/09/retiring-access-verification-for-tech-provider-apps

[av]:
  https://developers.facebook.com/documentation/development/release/access-verification

[ui]:
  neo-flw-landing/src/scripts/meta-signup.ts

[pr]:
  ../neo-growth-system/neo-provider-messaging/src/index.ts

[crm]:
  ../neo-growth-system/neo-crm-core/src/index.ts
