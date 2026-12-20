# AGENTS.md — lockerless/pay-lockerless-com

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-lockerless-com`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/lockerless.com/pay-lockerless-com-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
