# 10sense-pages

The signed pkg repository of the os-10sense OPNsense plugin, served at
https://pkg.10sense.org/.

`.github/workflows/publish.yml` rebuilds it from every release of the source
repo whenever that repo's release workflow dispatches `os-unsense-released`
(or on a manual run). It downloads each release's `os-10sense-*.pkg`, checks it
against the release's `SHA256SUMS`, signs the catalog with `pkg repo` on
FreeBSD and deploys it to GitHub Pages.

## Secrets and files

| Name | What |
| --- | --- |
| `PKG_SIGNING_KEY` (secret) | RSA private key (PEM) that signs the catalog |
| `SOURCE_TOKEN` (secret) | Read access to the source repo's releases, while it is private |
| `keys/10sense.pub` | The matching public key. Firewalls trust its sha256 fingerprint |
| `static/10sense.conf` | The pkg repository configuration a firewall uses |

The workflow refuses to sign when the key does not match `keys/10sense.pub`.

## Rotating the key

Generate a new key, replace `keys/10sense.pub` and `PKG_SIGNING_KEY` together,
and ship the new fingerprint in the plugin before the old one is revoked.
