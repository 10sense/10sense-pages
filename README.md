# 10sense-pages

The signed pkg repository of the os-10sense OPNsense plugin, served at
https://pkg.10sense.org/.

## How a release gets here

1. The release workflow of peterzen/unsense replaces the `packages` branch of
   this repo. The branch always has exactly one commit (an orphan, force-pushed
   each time) holding `releases/v<version>/` for the five newest versions, each
   with `os-10sense-<version>.pkg` and `SHA256SUMS`, plus a copy of
   `.github/workflows/packages-pushed.yml`. The push uses a deploy key with
   write access to this repo; nobody needs to add packages by hand.
2. That push runs `.github/workflows/packages-pushed.yml`. It has no secrets
   and only starts Publish on `main`.
3. `.github/workflows/publish.yml` runs on `main` in the `signing`
   environment. It reads the packages from the `packages` branch, checks each
   `releases/v<version>/` against its `SHA256SUMS`, signs the catalog with
   `pkg repo` on FreeBSD and deploys it to GitHub Pages. It also runs on a
   manual dispatch, and when `main` changes the workflow, `keys/` or `static/`.

## Why it is built this way

Any workflow on any branch can read repository-level secrets. The deploy key
writes to the `packages` branch, so a workflow it pushed there could read
them. Therefore:

- `PKG_SIGNING_KEY` is a secret of the `signing` environment, which only
  `main` may use.
- `packages-pushed.yml` uses no secrets. It starts Publish with `GITHUB_TOKEN`
  (`actions: write`); a workflow dispatched that way is allowed to start runs.
- A ruleset protects `main`: changes go through pull requests only, and the
  deploy key cannot bypass it. The deploy key can therefore write the
  `packages` branch only.
- Publish refuses to run on any ref but `main`.

## Secrets and files

| Name | What |
| --- | --- |
| `PKG_SIGNING_KEY` (secret of the `signing` environment) | RSA private key (PEM) that signs the catalog |
| `packages` branch | One commit with the last five released packages and their `SHA256SUMS`, written by the source repo |
| `keys/10sense.pub` | The matching public key. Firewalls trust its sha256 fingerprint |
| `static/10sense.conf` | The pkg repository configuration a firewall uses |

The workflow refuses to sign when the key does not match `keys/10sense.pub`.

## Rotating the key

Generate a new key, replace `keys/10sense.pub` and `PKG_SIGNING_KEY` together,
and ship the new fingerprint in the plugin before the old one is revoked.
