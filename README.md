# 10sense-pages

The signed pkg repository of the os-10sense OPNsense plugin, served at
https://pkg.10sense.org/.

`.github/workflows/publish.yml` rebuilds it from the packages under
`releases/` whenever they change on `main` (or on a manual run). It checks each
`releases/v<version>/` against its `SHA256SUMS`, signs the catalog with
`pkg repo` on FreeBSD and deploys it to GitHub Pages.

`releases/v<version>/` holds `os-10sense-<version>.pkg` and `SHA256SUMS`. The
release workflow of peterzen/unsense pushes it through a deploy key with write
access to this repo only; nobody needs to add it by hand.

## Secrets and files

| Name | What |
| --- | --- |
| `PKG_SIGNING_KEY` (secret) | RSA private key (PEM) that signs the catalog |
| `releases/v<version>/` | A released package and its `SHA256SUMS`, pushed by the source repo |
| `keys/10sense.pub` | The matching public key. Firewalls trust its sha256 fingerprint |
| `static/10sense.conf` | The pkg repository configuration a firewall uses |

The workflow refuses to sign when the key does not match `keys/10sense.pub`.

## Rotating the key

Generate a new key, replace `keys/10sense.pub` and `PKG_SIGNING_KEY` together,
and ship the new fingerprint in the plugin before the old one is revoked.
