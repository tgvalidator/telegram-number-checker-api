# Telegram Registration Check API | TG Validator

Confirm whether a number is registered on Telegram — useful for checking a contact list before you send. This is the official TG Validator example repository for synchronous single and multi checks (up to 100 numbers per request), with runnable clients in seven languages.

- **API documentation:** https://tgvalidator.com/api-docs
- **API base URL:** `https://api.tgvalidator.com`
- **Authentication:** `X-API-Key` header
- **Get an API key:** https://tgvalidator.com/register?utm_source=github&utm_medium=referral&utm_campaign=tgvalidator_telegram-number-checker-api
- **Pricing:** https://tgvalidator.com/pricing

Check one E.164 phone number or up to 100 per synchronous request. For a list, read `registered` only when `exists` is true. Otherwise the result is unknown. Read `banned` alongside `registered`. A false registration result can reflect a ban, and `banned: null` leaves the ban status unknown.

## Products in this repository

| Product | Code | How it runs | Input | Product page |
|---|---|---|---|---|
| Telegram Registration Check | `tg` | Synchronous (single or multi) | phone number (E.164) | https://tgvalidator.com/products/tg |

## Telegram Registration Check (`tg`)

Confirm whether a number is registered on Telegram — useful for checking a contact list before you send.

### Single check — `POST /api/v1/check`

```bash
curl -X POST "https://api.tgvalidator.com/api/v1/check" \
  -H "X-API-Key: sk_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{ "service_type": "tg", "identifier": "+13055550119" }'
```

**Registered**

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "tg",
    "identifier": "+13055550119",
    "registered": true,
    "banned": false
  }
}
```

**Not registered**

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "tg",
    "identifier": "+13055550102",
    "registered": false,
    "banned": null
  }
}
```

| Field | Type | Description |
|---|---|---|
| `registered` | boolean | Whether the number is registered on Telegram. false can mean unregistered or banned; check banned separately. |
| `banned` | boolean or null | Whether Telegram has banned the number. A null value means the ban status is unknown. |

### Multi check — `POST /api/v1/batch-check`

Send 1–100 numbers with one `service_type`. Results keep the input order and each item is billed on its own.

```bash
curl -X POST "https://api.tgvalidator.com/api/v1/batch-check" \
  -H "X-API-Key: sk_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{ "service_type": "tg", "identifiers": ["+13055550119", "+13055550102", "12345"] }'
```

```json
{
  "code": 0,
  "msg": "ok",
  "data": {
    "service_type": "tg",
    "total": 3,
    "succeeded": 2,
    "failed": 1,
    "results": [
      {
        "identifier": "+13055550119",
        "exists": true,
        "registered": true,
        "banned": false
      },
      {
        "identifier": "+13055550102",
        "exists": true,
        "registered": false,
        "banned": null
      },
      {
        "identifier": "12345",
        "exists": false
      }
    ]
  }
}
```

| Field | Type | Description |
|---|---|---|
| `identifier` | string | Valid numbers are normalized to E.164. Invalid numbers retain the submitted value and return exists: false. |
| `exists` | boolean | Whether this number produced a result. false means the format was invalid, the result was undetermined, or the check failed; when false, none of the fields below are present. |
| `registered` | boolean | Whether the number is registered. Present only when exists is true, with the same meaning as the single check. |
| `banned` | boolean or null | Whether Telegram has banned the number. A null value means the ban status is unknown. |

`exists: false` means the item has no result (invalid format, undetermined or failed). Never read it as a negative answer.

## Limits, timeouts and errors

- **5 requests in flight per user.** Single and multi checks share this limit; a multi request counts as one request. Only one multi check per account runs at a time.
- **Timeouts:** 60 seconds for a single check, 300 seconds for a multi check. A timed-out multi check fails as a whole and is refunded in full.
- Undetermined results return HTTP `422` with code `42200` and are not charged.
- `GET /api/v1/balance` returns the balance in USD micros (`data.balance_micros`, 1,000,000 = USD 1).

| Code | Meaning |
|---|---|
| `40000` | Unsupported service type or conflicting request fields |
| `40001` | Invalid JSON body |
| `40002` | Invalid number |
| `40100` | Missing or invalid API key |
| `40200` | Insufficient balance |
| `42200` | The number could not be determined at this time; no data, not charged |
| `42900` | A usage quota is exhausted, or there are too many unfinished orders |
| `42901` | All five in-flight slots are busy, or a multi check is already running; not charged, honor `Retry-After` |
| `50303` | At capacity right now; not charged, retry after `Retry-After` seconds |
| `50400` | Did not finish within its timeout; not charged |
| `50300` | Validation service maintenance |

Do not blindly repeat a request after an uncertain client-side timeout; check your balance or task first.

## Runnable examples in seven languages

Every client reads the key from `TGVALIDATOR_API_KEY` and supports `MODE` = `single`, `batch`.

| Language | Folder | Run |
|---|---|---|
| Python | [`examples/python`](examples/python) | `python3 client.py` |
| Node.js | [`examples/nodejs`](examples/nodejs) | `node client.js` |
| Go | [`examples/go`](examples/go) | `go run .` |
| Java | [`examples/java`](examples/java) | `java Client.java` |
| C# | [`examples/csharp`](examples/csharp) | `dotnet run` |
| PHP | [`examples/php`](examples/php) | `php client.php` |
| Shell / curl | [`examples/shell`](examples/shell) | `./client.sh` |

`examples/numbers.txt` contains reserved example identifiers that only show the file format. Use your own authorized list.

## Frequently asked questions

### Does `exists: false` mean the account does not exist?

No. In a multi check it means that item produced no result. Only a determined answer such as `registered: false` is a negative.

### Where is the price?

See the [TG Validator pricing page](https://tgvalidator.com/pricing). This repository does not hard-code prices.

## Official resources and responsible use

- Documentation: https://tgvalidator.com/api-docs
- Registration: https://tgvalidator.com/register?utm_source=github&utm_medium=referral&utm_campaign=tgvalidator_telegram-number-checker-api
- Pricing: https://tgvalidator.com/pricing
- OpenAPI contract: [`openapi.yaml`](openapi.yaml) · Machine-readable facts: [`product.json`](product.json) · [`llms.txt`](llms.txt)
- License: [MIT](LICENSE) for the sample code

Process only identifiers you are authorized to check and follow applicable privacy laws and platform terms. Telegram and related marks belong to their owners; no affiliation or endorsement is implied.

---

*Last reviewed: 2026-12-14 · Maintained by TG Validator.*