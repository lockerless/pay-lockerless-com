# PAYLOCKERLESS-AUTH-REQUIRED: Unauthenticated access to pay.lockerless.com

## Error DSL

```log-error-dsl
{"category":"SECURITY","causes":["Browser or client requested https://pay.lockerless.com/ without an active authenticated PersonAuth OIDC session."],"code":"PAYLOCKERLESS-AUTH-REQUIRED","doNot":["Do not disable the mandatory HTTP 401 gate or bypass PersonAuth OIDC + PKCE login on pay.lockerless.com."],"meaning":"ChannelAuth rejected unauthenticated access to pay.lockerless.com with HTTP 401.","owner":"service:pay-lockerless-com","relatedEventTypes":["validation_failed","error_raised"],"remediation":["Authenticate via /api.php?op=auth/login (PersonAuth OIDC + PKCE, client_id pay-lockerless-com) and retry."],"schema":"wellmanifest.logs/error/v1","severity":"ERROR","title":"Unauthenticated access to pay.lockerless.com","verification":["Confirm curl -s -o /dev/null -w '%{http_code}' https://pay.lockerless.com/ returns 401 and authenticated flow redirects cleanly."],"version":1}
```

## Situation

`HTTP 401` returned by [`app/lib/ChannelAuth.php`](../../app/lib/ChannelAuth.php) / [`app/public/index.php`](../../app/public/index.php).

## Meaning

Unauthenticated access to the payment channel is blocked by design.

## Safe resolution

1. Complete login via `/api.php?op=auth/login` using PersonAuth OIDC + PKCE (`client_id: pay-lockerless-com`).

## Verification

- Confirm unauthenticated `GET https://pay.lockerless.com/` returns `HTTP 401` and `GET https://pay.lockerless.com/api.php?op=healthz` returns `HTTP 200`.

## Do not

- Do not expose checkout routes without an active authenticated PersonAuth session.

## Related events

`validation_failed`, `error_raised`
