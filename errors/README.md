# Katalog błędów `lockerless/pay-lockerless-com`

Maszynowo weryfikowany katalog błędów zgodny ze standardem `wellmanifest/logs`: [`catalog.v1.json`](catalog.v1.json).

| Kod błędu | HTTP | Znaczenie | Runbook |
| --- | --- | --- | --- |
| `PAYLOCKERLESS-AUTH-REQUIRED` | `401` Auth | Niezalogowany dostęp do kanału `pay.lockerless.com` | [PAYLOCKERLESS-AUTH-REQUIRED](runbooks/PAYLOCKERLESS-AUTH-REQUIRED.md) |
| `PAYLOCKERLESS-CSRF-INVALID` | `403` CSRF | Brak nagłówka `X-Pay-Channel: 1` lub niezgodny `X-CSRF` | [PAYLOCKERLESS-CSRF-INVALID](runbooks/PAYLOCKERLESS-CSRF-INVALID.md) |
| `PAYLOCKERLESS-ROUTER-UNAVAILABLE` | `502` Router | Router `api.prototypowanie.pl` niedostępny lub brak sekretu HMAC | [PAYLOCKERLESS-ROUTER-UNAVAILABLE](runbooks/PAYLOCKERLESS-ROUTER-UNAVAILABLE.md) |
