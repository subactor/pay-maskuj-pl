# AGENTS.md — subactor/pay-maskuj-pl

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-maskuj-pl`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/maskuj.pl/pay-maskuj-pl-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
