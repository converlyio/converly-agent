# REST API fallback (no CLI)

For environments where npm is unavailable. Everything the CLI does is a `/v1` REST call. Full docs: https://developers.converly.io

Base URL: `https://app.converly.io/api/v1`

Auth: `Authorization: Bearer $CONVERLY_API_KEY` on every request. Without the CLI there is no browser login, so this path requires the key to already exist in the environment. Never echo it; use the env var in the command.

The rules from SKILL.md still apply, especially: set the site's website address first (connect links are refused until it is set), a human completes every connect URL, and success is only reported after one real test submission.

Two curl rules for agents:

- Always use `--fail-with-body`. Plain `curl -sS` exits 0 on HTTP 4xx/5xx, so a failed API call would look like success to your shell.
- Generate ONE idempotency key per logical create (`IDEM=$(uuidgen)`) and reuse that exact value on any retry of the same operation. A fresh key on a retry can double-create.

```bash
BASE="https://app.converly.io/api/v1"
AUTH="Authorization: Bearer $CONVERLY_API_KEY"
CURL="curl -sS --fail-with-body"

# 1. Sites
$CURL "$BASE/sites" -H "$AUTH"
$CURL -X PATCH "$BASE/sites/{site_id}" -H "$AUTH" \
  -H "Content-Type: application/json" -d '{"domain":"example.com"}'

# 2. Install snippet + status
$CURL "$BASE/sites/{site_id}/install-snippet" -H "$AUTH"
$CURL "$BASE/sites/{site_id}/install-status" -H "$AUTH"

# 3. Connect an ad platform (human opens `url`, then poll)
IDEM=$(uuidgen)   # keep this value; reuse it if you retry this exact call
$CURL -X POST "$BASE/handoffs" -H "$AUTH" -H "Content-Type: application/json" \
  -H "Idempotency-Key: $IDEM" \
  -d '{"purpose":"connect_destination","destination_type":"google-ads","site_id":"{site_id}"}'
$CURL "$BASE/handoffs/{handoff_id}" -H "$AUTH"   # until status == "completed"

# 4. Catalogues (public, no auth needed)
$CURL "$BASE/trigger-types"
$CURL "$BASE/destination-types"
$CURL "$BASE/action-types?destination_type=google-ads"
$CURL "$BASE/destinations/dest_google-ads/conversions?site_id={site_id}" -H "$AUTH"

# 5. Create, validate, publish a flow
IDEM=$(uuidgen)
curl -sS --fail-with-body -X POST "$BASE/flows" -H "$AUTH" -H "Content-Type: application/json" \
  -H "Idempotency-Key: $IDEM" -d '{
  "site_id": "{site_id}",
  "name": "Demo requests",
  "trigger_config": { "integrationId": "generic-form" },
  "actions_config": [{
    "id": "act-1",
    "integrationId": "google-ads",
    "config": { "conversion": { "id": "123456789" }, "enhancedConversions": true }
  }]
}'
$CURL -X POST "$BASE/flows/{flow_id}/validate" -H "$AUTH"
$CURL -X POST "$BASE/flows/{flow_id}/publish" -H "$AUTH" -H "Idempotency-Key: $(uuidgen)"

# 6. After one real form submission, find it by time and flow if details were not collected
#    (whether emails show in results depends on the key's permissions)
$CURL "$BASE/events?email=person%40example.com" -H "$AUTH"
$CURL "$BASE/events?flow_id={flow_id}&limit=20" -H "$AUTH"
$CURL "$BASE/events?status=no_consent&limit=20" -H "$AUTH"
$CURL "$BASE/events?limit=20" -H "$AUTH"
$CURL "$BASE/events/{event_id}" -H "$AUTH"
```

Notes that differ from what you might assume:

- IDs are prefixed (`site_`, `flow_`, `hdf_`, `evt_`). Use them verbatim in paths.
- For creates, use one `Idempotency-Key` per logical operation, reused verbatim on retries. Consent writes use the revision check below and do not replay an earlier saved response.
- `meta-ads` is rejected as a slug; the Meta slug is `meta`.
- `value`/`currency` nest INSIDE the `conversion` object; the enhanced conversions toggle is top level `enhancedConversions`.
- To narrow a flow, send `trigger_config.filters` with the rules shape from `GET /trigger-types?integration_id=<tool>` (its `example_filters`). Values in angle brackets are examples and are refused.
- Events list is a bounded snapshot (limit max 100, no cursors). Narrow with `occurred_after`, `flow_id`, `email`, `status`.

## Cookie consent

Follow the offer and confirmation steps in SKILL.md and [consent.md](consent.md). These paths are relative to the base URL above and use the public `site_id`.

| Method and path | Body |
| --- | --- |
| `GET /sites/{site_id}/consent-settings` | None. Read before every change. |
| `POST /sites/{site_id}/consent-settings/enable` | `integration`, `confirmed_with_user: true`, and `banner_confirmed: true` only after confirming an unseen banner. |
| `PUT /sites/{site_id}/consent-settings` | Only supplied `banner_missing` (`hold` or `send`) or `gpc_mode` (`off` or `on`) settings. |
| `POST /sites/{site_id}/consent-settings/disable` | `confirmed_with_user: true`. |

Reads require `sites:read`. Writes require `sites:write`, an active entitlement and `If-Match: "<rev>"` with the integer from `consent_settings.rev`. Keep the quotes around the revision. Successful responses return `ETag: "<rev>"` and `Cache-Control: no-store`. Missing revision returns 428, invalid input 400, changed settings 412, and an unseen banner without confirmation or a second enabled integration 409. Read again after a 412. Never bypass a refusal or repeat a saved change to repair its history.

The consent note, consent section and field states on events have the meaning described in SKILL.md. No consent is not a failure and needs no repair. Read the consent note as written. The choice lives on the Consent tab in the website’s settings. A No consent conversion proves the script and flow work, but not delivery to an ad platform. When contact details were not collected, search by time and flow without an email filter.
