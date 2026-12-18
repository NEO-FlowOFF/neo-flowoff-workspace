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

## Contrato

- **Uma propriedade para tudo:** todas as superfícies `*.neoflowoff.agency` enviam para `properties/484621286` pelo Measurement ID do stream `10494498886`.
- **Fonte única:** [manifests/analytics.json](../../manifests/analytics.json). IDs, política CSP, consumidores e configuração da CLI ficam ali. Não copie esses valores para docs paralelos.
- **Repos filhos replicam, o root fiscaliza:** cada repo filho mantém o ID no próprio código (deploys são independentes e não leem o root no build). O [scripts/ga4-doctor](../../scripts/ga4-doctor) compara repo, produção e API com o manifesto.
- **Novo site ou subdomínio:** adicionar em `consumers` no manifesto, aplicar o ID e a CSP no repo filho, rodar o doctor.

## Valores canônicos

Resumo. O manifesto prevalece se divergir.

| Campo | Valor |
| :--- | :--- |
| Conta | `Node Neo` · `accounts/135105951` |
| Propriedade | `FlowOFF Netto` · `properties/484621286` |
| Stream | `principal` · `10494498886` |
| Measurement ID | `G-EQRKXQD7FW` |
| ID descontinuado | `G-5VD6EVN3C4` (fora da propriedade; não usar) |

## CSP obrigatória

Toda superfície que emite `Content-Security-Policy` e carrega GA4:

```http
script-src  ... https://www.googletagmanager.com
connect-src ... https://www.google-analytics.com https://analytics.google.com https://*.analytics.google.com https://www.google.com
```

- `https://*.analytics.google.com` não cobre `https://analytics.google.com`.
- `https://www.google.com` recebe `/g/collect` quando Google Signals ou Ads estão ativos.

## Modos de entrega

- **`cloudflare-tag-gateway`:** gtag first-party em `/n4py` (usado por `neo-flw-landing`). Não depende do domínio `googletagmanager.com` no browser.
- **`direct-gtag`:** gtag direto do Google (usado por `neo-sdr-chat`). Exige a CSP acima.

## Diagnóstico

```bash
cd /Users/nettomello/neomello/NEO-FlowOFF
python3 scripts/ga4-doctor            # repo + produção
python3 scripts/ga4-doctor --api      # + stream e hostnames na propriedade
python3 scripts/ga4-doctor --offline  # só repos
```

Saída diferente de zero significa drift.

## Acesso CLI

Configuração já feita em 2026-12-18:

- **Config do gcloud:** `CLOUDSDK_CONFIG=/Users/nettomello/neomello/.gcloud`
- **Quota project:** `neo-genai-vault-01`, com `analyticsadmin` e `analyticsdata` habilitadas
- **Principal:** `mello.neoprotocol@gmail.com`, com edição na propriedade. Owner: `nettoaeb1@gmail.com`
- **OAuth client:** Desktop `neo-ga4-cli` em `/Users/nettomello/neomello/secrets/ga4-oauth-client.json` (permissão `600`). App em modo **Testando**, com `mello.neoprotocol@gmail.com` como test user. Não publicar.

O client OAuth padrão do `gcloud` é bloqueado pelo Google para escopos de Analytics. Para renovar o ADC:

```bash
CLOUDSDK_CONFIG=/Users/nettomello/neomello/.gcloud gcloud auth application-default login \
  --client-id-file=/Users/nettomello/neomello/secrets/ga4-oauth-client.json \
  --scopes="openid,https://www.googleapis.com/auth/userinfo.email,https://www.googleapis.com/auth/cloud-platform,https://www.googleapis.com/auth/analytics.readonly,https://www.googleapis.com/auth/analytics.edit" \
  --billing-project=neo-genai-vault-01
```

Em `zsh`, use caminhos absolutos: `~` depois de `=` não é expandido.

## Consultas manuais

Toda chamada usa `Authorization: Bearer` com token de curta duração gerado na hora. Nunca imprima nem grave o token.

```bash
GA4_TOKEN="$(CLOUDSDK_CONFIG=/Users/nettomello/neomello/.gcloud gcloud auth application-default print-access-token --quiet)"
GA4_HDR=(-H "Authorization: Bearer ${GA4_TOKEN}" -H "X-Goog-User-Project: neo-genai-vault-01" -H "Content-Type: application/json")

# Streams da propriedade
curl -sS "${GA4_HDR[@]}" "https://analyticsadmin.googleapis.com/v1beta/properties/484621286/dataStreams"

# Eventos por hostname, últimos 7 dias
curl -sS -X POST "${GA4_HDR[@]}" "https://analyticsdata.googleapis.com/v1beta/properties/484621286:runReport" \
  -d '{"dateRanges":[{"startDate":"7daysAgo","endDate":"today"}],"dimensions":[{"name":"hostName"}],"metrics":[{"name":"eventCount"}]}'

# Tempo real, últimos 30 minutos
curl -sS -X POST "${GA4_HDR[@]}" "https://analyticsdata.googleapis.com/v1beta/properties/484621286:runRealtimeReport" \
  -d '{"dimensions":[{"name":"eventName"}],"metrics":[{"name":"eventCount"}]}'
```

A Realtime API não aceita `hostName` e rejeita algumas combinações, por exemplo `unifiedScreenName` + `eventCount` + `activeUsers` retorna `400`. Para quebra por host, use `runReport`.

## Measurement Protocol

Para eventos server-side (lead qualificado, pagamento confirmado), valide antes em `https://www.google-analytics.com/debug/mp/collect?measurement_id=G-EQRKXQD7FW&api_secret=<GA4_API_SECRET>`. O `GA4_API_SECRET` fica só nas variáveis do serviço, nunca no repositório.
