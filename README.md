# 10sense-pages

The signed pkg repository of the os-10sense OPNsense plugin, served at
https://10sense.github.io/pkg/.

## How a release gets here

1. The release workflow of peterzen/unsense replaces the `packages` branch of
   this repo. The branch always has exactly one commit (an orphan, force-pushed
   each time) holding `releases/v<version>/` for the five newest versions, each
   with `os-10sense-<version>.pkg` and `SHA256SUMS`, `release.json` naming
   the version just released, and a copy of
   `.github/workflows/packages-pushed.yml`. The push uses a deploy key with
   write access to this repo; nobody needs to add packages by hand.
2. That push runs `.github/workflows/packages-pushed.yml`. It has no secrets
   and only starts Publish on `main`.
3. `.github/workflows/publish.yml` runs on `main` in the `signing`
   environment. It reads the packages from the `packages` branch, checks each
   `releases/v<version>/` against its `SHA256SUMS` and checks that each package
   is byte-identical to the asset of the same name on the `v<version>` release
   of 10sense/10sense (see below), signs the catalog with
   `pkg repo` on FreeBSD, renders the install page in `static/` with Jekyll
   (`actions/jekyll-build-pages`) for the release named in `release.json`,
   and deploys it all to GitHub Pages. It also runs on a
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
- `SHA256SUMS` comes from the same branch as the package, so it proves
  integrity, not origin. Publish therefore only signs a package that is
  byte-identical to the asset on the matching release of 10sense/10sense
  (`SOURCE_REPO` in `publish.yml`). A package that differs fails the run. A
  version with no such release is left out of the catalog with a warning, so
  deleting a source release withdraws that version on the next publish.
- A release asset alone does not prove the release workflow built it: anyone
  with write access to 10sense/10sense can upload one by hand. Publish also
  requires a build provenance attestation signed for that repo's
  `release.yml` running on `main` (`gh attestation verify`), which the release
  job makes before it creates the release. A package without one fails the
  run. The packages released before attestations (0.8, 0.9, 0.11, 0.12) are
  accepted by exact SHA-256 instead (`PRE_ATTESTATION_SHA256`). Neither the
  deploy key nor write access to 10sense/10sense alone can get anything
  signed.

## Secrets and files

| Name | What |
| --- | --- |
| `PKG_SIGNING_KEY` (secret of the `signing` environment) | RSA private key (PEM) that signs the catalog |
| `packages` branch | One commit with the last five released packages and their `SHA256SUMS`, written by the source repo |
| `keys/10sense.pub` | The matching public key. Firewalls trust its sha256 fingerprint |
| `static/10sense.conf` | The pkg repository configuration a firewall uses |
| `static/index.html` | The install page, a Jekyll template; `{{ site.data.release.version }}` is the current release |
| `release.json` (on the `packages` branch) | The current release, written by the source repo. It picks the version shown on the page and served at `/os-10sense.pkg`; without it, the highest version is used |

The workflow refuses to sign when the key does not match `keys/10sense.pub`.

## Rotating the key

Generate a new key, replace `keys/10sense.pub` and `PKG_SIGNING_KEY` together,
and ship the new fingerprint in the plugin before the old one is revoked.
