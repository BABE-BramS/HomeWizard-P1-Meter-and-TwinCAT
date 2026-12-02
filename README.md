# TwinCAT HomeWizard P1 Meter HTTP REST Poller

This TwinCAT PLC example polls a P1 smart-meter REST API every two seconds, parses the JSON response, and stores the values in `ST_P1Data`:

<img width="1421" height="117" alt="image" src="https://github.com/user-attachments/assets/f7e3f24e-da5c-47b1-b834-f082e8391313" />

The HTTP host name is loaded at PLC startup from a local JSON environment file so that connection settings are kept outside the application logic.

The same approach can probably also be used to read and write to other HomeWizard devices eg. smart power plugs, water meter....

nPowerAverage_W can be used to monitor your 15 minute power peak in Belgium (capacity tariff).

nActivePower_W could be used to control energy producers (batteries) and energy consumers (washing machine, electric boiler).

## Overview

The application uses a simple three-state startup sequence:

1. `LOAD_ENV` — invokes `FB_EnvLoader` to load `C:\Secrets\env.json`.
2. `INIT` — copies `sHostName` from the environment loader into `FB_IotHttpClient`.
3. `APPLICATION` — cyclically executes the HTTP client, polls `/api/v1/data`, parses the JSON, and updates `stP1`.

Within `APPLICATION`, `nState` controls the HTTP request workflow:

| `nState` | Purpose |
|---:|---|
| `0` | Idle. Waits for the two-second poll timer, then sends a `GET` request. |
| `10` | Waits for completion and validates the HTTP response (`200 OK`). |
| `20` | Reads JSON values into `ST_P1Data`, marks data valid, and returns to idle. |

`nOkCount`, `nErrCount`, and `nLastHttp` provide basic diagnostics. `stP1.bValid` is reset on request, HTTP, or JSON parsing errors.

## Configuration

Create the file `C:\Secrets\env.json` on the TwinCAT runtime with the API host name:

```json
{
  "sHostName": "192.168.1.100"
}
```

## Notes

- The API field names intentionally use `montly_...`; as this is how the P1 meter returns its data.
