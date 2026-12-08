# nginx configuration

Canonical copies of the nginx config for Sapio. The live files on the Pi are
installed from these.

## Files

- `checksap.io.conf`      -> `/etc/nginx/sites-available/checksap.io`
                             (website + API, the current configuration)
- `legacy-redirects.conf` -> `/etc/nginx/sites-available/legacy-redirects.conf`
                             (`sapio.ovh`, `www.sapio.ovh`, `website.sapio.ovh`)
- `strapi.conf`           -> `/etc/nginx/sites-available/strapi.conf`
                             (retired `server.sapio.ovh`, answers 410)
- `legacy-log.conf`       -> `/etc/nginx/conf.d/legacy-log.conf`
- `bootstrap.sh`          -> run once on a fresh machine, see below
- `upstream.conf`         -> `/etc/nginx/conf.d/upstream.conf`
- `sapio-cache.conf`      -> `/etc/nginx/conf.d/sapio-cache.conf`
                             (website `Cache-Control` per file type)
- `sapio-write-limit.conf` -> `/etc/nginx/conf.d/sapio-write-limit.conf`
                             (per-IP rate limit on API writes)

`checksap.io.conf` also needs the website's language negotiation files,
`lang-map.conf` (`/etc/nginx/conf.d/`) and `lang-home.conf`
(`/etc/nginx/snippets/`). They live in the Sapio repository, under
`website/nginx/`.

The vhost files are symlinked into `/etc/nginx/sites-enabled/`. Keep them as
symlinks: three of these used to be independent copies in `sites-enabled`, and
they silently drifted from `sites-available` - edits to the tracked file had no
effect on the running server.

## Domains

`checksap.io` replaced `sapio.ovh` in July 2026.

| Host | Role |
|------|------|
| `checksap.io`, `www.checksap.io` | website |
| `server.checksap.io` | API (Strapi) |
| `server.sapio.ovh` | retired API, answers 410 Gone - see `strapi.conf` |
| `sapio.ovh`, `www.sapio.ovh`, `website.sapio.ovh` | redirect to `checksap.io` |

## Logging

`access_log off` is set on every server block deliberately. The README promises
that visitor IPs never reach a log file. If you add a vhost, carry that setting
over.

The single exception is the `:443` block of `strapi.conf`, which uses the
`legacy_count` format: timestamp, method, path and status, and nothing that
identifies anyone. It exists only to answer "can server.sapio.ovh be retired
yet?", which is otherwise unanswerable with logging off.

```sh
wc -l /var/log/nginx/legacy-usage.log     # still in use?
```

## Fresh machine

```sh
sudo ./deploy/nginx/bootstrap.sh you@example.com
```

The vhosts reference `/etc/letsencrypt/live/<name>/fullchain.pem`, and nginx
refuses to start when those are missing - but certbot needs nginx on :80 to
answer the HTTP-01 challenge. `bootstrap.sh` breaks the deadlock: a `:80`-only
config, then certbot for all four certificates, then the real vhosts.

DNS for every name must already point at the machine. To migrate without a
cutover window, obtain the certificates via a DNS-01 challenge beforehand and
the script will skip the ones already present.

## Install / update on a machine that already has certificates

```sh
sudo cp deploy/nginx/checksap.io.conf      /etc/nginx/sites-available/checksap.io
sudo cp deploy/nginx/legacy-redirects.conf /etc/nginx/sites-available/legacy-redirects.conf
sudo cp deploy/nginx/strapi.conf           /etc/nginx/sites-available/strapi.conf
sudo cp deploy/nginx/legacy-log.conf       /etc/nginx/conf.d/legacy-log.conf
sudo cp deploy/nginx/upstream.conf         /etc/nginx/conf.d/upstream.conf
sudo cp deploy/nginx/sapio-cache.conf      /etc/nginx/conf.d/sapio-cache.conf
sudo cp deploy/nginx/sapio-write-limit.conf /etc/nginx/conf.d/sapio-write-limit.conf

for f in checksap.io legacy-redirects.conf strapi.conf; do
    sudo ln -sf /etc/nginx/sites-available/$f /etc/nginx/sites-enabled/$f
done

sudo nginx -t        # validate before reloading
sudo systemctl reload nginx
```

## TLS

Certificates are issued by Certbot (Let's Encrypt) and live under
`/etc/letsencrypt/`. They are NOT in git.

```sh
sudo certbot --nginx -d checksap.io -d www.checksap.io -d server.checksap.io
sudo certbot certonly --cert-name sapio.ovh --webroot -w /var/www/sapio-website \
    -d sapio.ovh -d www.sapio.ovh -d website.sapio.ovh
```
