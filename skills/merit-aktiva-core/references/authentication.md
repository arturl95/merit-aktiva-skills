# Authentication — full reference

Verified against [api.merit.ee/connecting-robots/reference-manual/authentication/](https://api.merit.ee/connecting-robots/reference-manual/authentication/) and cross-checked with three OSS client libraries.

## The recipe

```
dataToSign     := utf8_bytes( apiId + timestamp + httpBody )
hmacKey        := ascii_bytes( apiKey )
signatureBytes := hmac_sha256( hmacKey, dataToSign )
signature      := base64( signatureBytes )         // standard alphabet
url            := base + endpoint
                  + "?apiId="     + apiId
                  + "&timestamp=" + timestamp
                  + "&signature=" + url_encode(signature)
```

Rules:

- **HMAC-SHA256**, not plain SHA-256. The API Key is the HMAC secret. Use its characters as they are: the key looks like base64, but must **not** be base64-decoded.
- Concatenation order: `apiId + timestamp + body`. No separators. A POST without parameters sends `{}`, and that `{}` is part of the signed string.
- A **GET** has no body, so the signed string is `apiId + timestamp`. This follows from the manual's "HTTP request body (if any)"; it is untested live.
- `timestamp` format: `yyyyMMddHHmmss` (14 digits).
- **UTC** — not Tallinn local. Requests "too old or in future" are rejected. The manual does not say how much skew is allowed, so keep the clock NTP-synced.
- Create a **new timestamp and signature for every attempt**, including a retry after 429.
- Standard base64 (`+ / =`), then **URL-encode** before placing in the query string. `+` becomes a space otherwise.
- Place all three of `apiId`, `timestamp`, `signature` in the query string. Never in headers.
- Sign the exact bytes you will POST. If you `JSON.stringify` and sign, send those same bytes — pretty-printing or re-ordering keys after signing desyncs the signature.

## Test vector

Merit publishes one complete example. Run your signer against it before the first live call:

```
ApiId      = 670fe52f-558a-4be8-ade0-526e01a106d0
ApiKey     = AoCmZGUfWMMhLJ+Eb6oRF4pAEw9XJP9b/RL5c2Gqk2w=
timestamp  = 20240624205902     # UTC
body       = {"CustName":"Kliendinimi","CustId":"3a274294-9c60-4a3d-93f0-1874253f073e","OverDueDays":5,"DebtDate":"20220501"}
signature  = dt6dkfuj+OfX01YkvvAoN/fekAUGr6AvVlQhUUja9Qc=
```

The manual prints the body indented, but the published signature is over the **compact** JSON shown here (no spaces, no line breaks). Signing the indented text gives a different result.

```python
import base64, hashlib, hmac
from urllib.parse import quote

def sign(api_id: str, api_key: str, timestamp: str, body: str) -> str:
    data = (api_id + timestamp + body).encode("utf-8")
    return base64.b64encode(hmac.new(api_key.encode("ascii"), data, hashlib.sha256).digest()).decode("ascii")

signature = sign(
    "670fe52f-558a-4be8-ade0-526e01a106d0",
    "AoCmZGUfWMMhLJ+Eb6oRF4pAEw9XJP9b/RL5c2Gqk2w=",
    "20240624205902",
    '{"CustName":"Kliendinimi","CustId":"3a274294-9c60-4a3d-93f0-1874253f073e","OverDueDays":5,"DebtDate":"20220501"}',
)
assert signature == "dt6dkfuj+OfX01YkvvAoN/fekAUGr6AvVlQhUUja9Qc="
assert quote(signature, safe="") == "dt6dkfuj%2BOfX01YkvvAoN%2FfekAUGr6AvVlQhUUja9Qc%3D"
```

The resulting URL, as published:

```
POST /api/v1/getcustdebtrep?apiId=670fe52f-558a-4be8-ade0-526e01a106d0&timestamp=20240624205902&signature=dt6dkfuj%2BOfX01YkvvAoN%2FfekAUGr6AvVlQhUUja9Qc%3D
```

Note `%2B` (`+`), `%2F` (`/`), `%3D` (`=`) — confirms standard base64 + URL-encoding.

## curl script

```bash
#!/usr/bin/env bash
# usage: merit.sh POST v1/getcustomers '{"RegNo":"12345678"}'
#        merit.sh GET  v2/taxes
set -euo pipefail

METHOD="$1"
ENDPOINT="$2"
BODY="${3-}"

sign() {  # apiId apiKey timestamp body
  printf '%s' "$1$3$4" | openssl dgst -sha256 -mac HMAC -macopt "key:$2" -binary | base64
}

TS=$(date -u +%Y%m%d%H%M%S)
SIG=$(sign "$MERIT_API_ID" "$MERIT_API_KEY" "$TS" "$BODY")
SIG_ENC=$(printf '%s' "$SIG" \
  | python3 -c "import sys, urllib.parse; print(urllib.parse.quote(sys.stdin.read(), safe=''))")
URL="https://aktiva.merit.ee/api/${ENDPOINT}?apiId=${MERIT_API_ID}&timestamp=${TS}&signature=${SIG_ENC}"

if [ "$METHOD" = GET ]; then
  curl -sS -w '\nHTTP %{http_code}\n' "$URL"
else
  curl -sS -w '\nHTTP %{http_code}\n' -X POST \
    -H "Content-Type: application/json; charset=utf-8" --data-binary "$BODY" "$URL"
fi
```

The same string is signed and sent. For a POST without parameters pass `'{}'`.

## Cross-library notes

| Library | Hash | Encoding | Notes |
|---|---|---|---|
| `jgangso/merit-aktiva-api-client` (PHP) | HMAC-SHA256 raw bytes | base64 (standard) + URL-encode | ✅ Canonical. |
| `akosmarton/merit-aktiva-api-go` (Go) | HMAC-SHA256 raw bytes | **`base64.URLEncoding`** | Non-canonical: `-`/`_` produce a different string than the documented one, so it works only if the server normalises them. Not verified; do not copy. |
| `infira/MeritAktivaAPI` (PHP) | HMAC-SHA256 returning **hex** (`raw=false`), then base64'd | base64 of hex string | ❌ Signature is twice the length of the canonical one. Do not copy. |

## Common pitfalls

1. **URL-encoding** — without it, `+` in the signature becomes a space when the server parses the query string, breaking validation.
2. **Hex vs raw bytes** — `hash_hmac()` in PHP without `$raw_output=true`, or `digest('hex')` in Node, gives hex; base64 of hex is wrong.
3. **URL-safe vs standard base64** — use the standard alphabet, then URL-encode.
4. **Base64-decoding the key** — gives a valid-looking but wrong signature. Use the key as ASCII text.
5. **Timestamp clock skew** — sync to NTP.
6. **Body bytes mismatch** — sign the exact bytes you POST. If you `json_encode` once and sign that string, send that same string.
7. **Whitespace in credentials** — copy/paste of `ApiId` often includes a trailing space. Reject or strip it on read.
8. **ID and key from different pairs** — a new key belongs to a new ID. Replace both together.
9. **Wrong path** — a bare 404 with correct signing usually means the wrong version, method or a missing id in the URL. See the version table in [SKILL.md](../SKILL.md#base-urls-and-versions).

What each authentication failure looks like is in [error-playbook.md](error-playbook.md#401--authentication-and-licence).

## Source

- https://api.merit.ee/connecting-robots/reference-manual/authentication/
- https://github.com/akosmarton/merit-aktiva-api-go — `aktiva/http.go`
- https://github.com/jgangso/merit-aktiva-api-client — `src/Util/MeritApiClient.php`
- https://github.com/infira/MeritAktivaAPI — `src/API.php` (base64 of hex)
