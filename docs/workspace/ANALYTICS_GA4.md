# GA4 · Padrão do Workspace NEO-FlowOFF

```text
========================================
   NEO-FlowOFF · ANALYTICS GA4
========================================
Status:     ACTIVE
Authority:  manifests/analytics.json
Doctor:     scripts/ga4-doctor
Mode:       CLI-first (Admin + Data API)
========================================
```

## Contrato para Agentes e Devs

- **Uma propriedade para tudo:** todas as superfícies `*.neoflowoff.agency` enviam telemetria pelo mesmo Measurement ID (`G-EQRKXQD7FW`).
- **Fonte única:** [manifests/analytics.json](../../manifests/analytics.json). IDs, política CSP, modos de entrega e consumidores ficam ali. Não copie valores para docs paralelos.
- **Repos filhos replicam, o root fiscaliza:** cada repo soberano mantém o ID no próprio código (deploys são independentes). O [scripts/ga4-doctor](../../scripts/ga4-doctor) valida código rastreado, HTML/headers CSP em produção e a API do GA4.
- **Novo site ou subdomínio:**
  1. Registrar o novo consumidor em `consumers[]` no `manifests/analytics.json`.
  2. Aplicar o `measurementId` e a política `cspPolicy` no repo filho.
  3. Rodar `python3 scripts/ga4-doctor --api` até retornar `0` falhas.
- **Segurança:** nunca versionar tokens OAuth, `client_secret`, `GA4_API_SECRET`, e-mails pessoais de operadores ou caminhos de cofres locais de segredos em repositórios públicos.

## Valores Canônicos

Resumo (o manifesto prevalece em caso de divergência):

| Campo | Valor |
| :--- | :--- |
| Propriedade | `properties/484621286` |
| Data Stream | `principal` · `10494498886` |
| Measurement ID | `G-EQRKXQD7FW` |
| ID descontinuado | `G-5VD6EVN3C4` (não usar) |

## CSP Obrigatória

Toda superfície que emite `Content-Security-Policy` e carrega GA4 em modo `direct-gtag` deve incluir:

```http
script-src  ... https://www.googletagmanager.com
connect-src ... https://www.google-analytics.com https://analytics.google.com https://*.analytics.google.com https://www.google.com
```

- `https://*.analytics.google.com` **não** cobre o domínio raiz `https://analytics.google.com`.
- `https://www.google.com` recebe hits `/g/collect` quando Google Signals / Ads estão ativos.

## Modos de Entrega

- **`cloudflare-tag-gateway`:** `gtag.js` first-party em `/n4py` (ex.: `neo-flw-landing`).
- **`direct-gtag`:** `gtag.js` direto de `https://www.googletagmanager.com` (ex.: `neo-sdr-chat`). Exige a CSP acima.

## Diagnóstico (`ga4-doctor`)

```bash
python3 scripts/ga4-doctor            # repo + produção (HTML e CSP)
python3 scripts/ga4-doctor --api      # + validação na GA4 Admin/Data API via ADC local
python3 scripts/ga4-doctor --offline  # somente código rastreado nos repos locais
```

Saída diferente de zero indica drift e bloqueia encerramento da entrega.

## Autenticação CLI-First (ADC Local)

O client OAuth padrão do `gcloud` é bloqueado pelo Google para escopos do Google Analytics. Para autenticar ou renovar o Application Default Credentials (ADC) localmente, utilize um OAuth Client ID do tipo **Desktop app** (armazenado fora do git, com `chmod 600`):

```bash
gcloud auth application-default login \
  --client-id-file="$GA4_OAUTH_CLIENT_FILE" \
  --scopes="openid,https://www.googleapis.com/auth/userinfo.email,https://www.googleapis.com/auth/cloud-platform,https://www.googleapis.com/auth/analytics.readonly,https://www.googleapis.com/auth/analytics.edit" \
  --billing-project="$GA4_QUOTA_PROJECT"
```

> Em `zsh`, nunca use `~` após `=` (`--client-id-file=~/...` não expande); use `$HOME/...` ou caminho absoluto. Para notas específicas do ambiente local do operador, consulte `_standards/GA4_ANALYTICS_STANDARD.md` no diretório pai local.

## Consultas Manuais via API (Sem UI)

Toda chamada usa `Authorization: Bearer` com token efêmero gerado em memória. Nunca imprima nem persista o token.

```bash
GA4_TOKEN="$(gcloud auth application-default print-access-token --quiet)"
GA4_PROJECT="${GA4_QUOTA_PROJECT:-$(gcloud config get-value project --quiet)}"
GA4_HDR=(-H "Authorization: Bearer ${GA4_TOKEN}" -H "X-Goog-User-Project: ${GA4_PROJECT}" -H "Content-Type: application/json")

# Data Streams da propriedade
curl -sS "${GA4_HDR[@]}" "https://analyticsadmin.googleapis.com/v1beta/properties/484621286/dataStreams"

# Eventos por hostname (últimos 7 dias)
curl -sS -X POST "${GA4_HDR[@]}" "https://analyticsdata.googleapis.com/v1beta/properties/484621286:runReport" \
  -d '{"dateRanges":[{"startDate":"7daysAgo","endDate":"today"}],"dimensions":[{"name":"hostName"}],"metrics":[{"name":"eventCount"}]}'

# Tempo real (últimos 30 minutos)
curl -sS -X POST "${GA4_HDR[@]}" "https://analyticsdata.googleapis.com/v1beta/properties/484621286:runRealtimeReport" \
  -d '{"dimensions":[{"name":"eventName"}],"metrics":[{"name":"eventCount"}]}'
```

> A Realtime API não aceita a dimensão `hostName` e rejeita certas combinações (ex.: `unifiedScreenName` + `eventCount` + `activeUsers` retorna `400 INVALID_ARGUMENT`). Para quebra por subdomínio, use `runReport`.

## Measurement Protocol (Server-Side)

Para eventos server-side, valide payloads no endpoint de debug antes de enviar para produção:

- Debug: `https://www.google-analytics.com/debug/mp/collect?measurement_id=G-EQRKXQD7FW&api_secret=<GA4_API_SECRET>`
- Produção: `https://www.google-analytics.com/mp/collect?measurement_id=G-EQRKXQD7FW&api_secret=<GA4_API_SECRET>`

`GA4_API_SECRET` deve existir apenas nas variáveis de ambiente do runtime, nunca no repositório.
