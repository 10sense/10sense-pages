# 10sense-pages

The signed pkg repository of the os-10sense OPNsense plugin, served at
https://10sense.github.io/pkg/.

## How a release gets here

1. The release workflow of 10sense/10sense builds `os-10sense-<version>.pkg`,
   makes a build provenance attestation for it, and creates the immutable
   release `v<version>` with the package and its `SHA256SUMS`.
2. It then starts `.github/workflows/publish.yml` here with a
   `workflow_dispatch` on `main`, using a GitHub App token that can only
   start workflows in this repo. The dispatch carries no data.
3. Publish runs on `main` in the `signing` environment. It lists the releases
   of 10sense/10sense and takes the five newest by version that are
   published, not prereleases, immutable, and carry the package. For each it
   downloads the package and `SHA256SUMS`, checks one against the other, and
   verifies the package's attestation (see below). It signs the catalog with
   `pkg repo` on FreeBSD, renders the install page in `static/` with Jekyll
   (`actions/jekyll-build-pages`) for the highest version, and deploys it all
   to GitHub Pages. It also runs on a manual dispatch, and when `main`
   changes the workflow, `keys/` or `static/`.

This repo stores no packages: the releases are the only copy. Deleting a
release withdraws that version on the next publish, and the highest
remaining version becomes current, which is also how to roll back. A failed
listing, download or check fails the run without retrying; rerun it.

## Why it is built this way

- `PKG_SIGNING_KEY` is a secret of the `signing` environment, which only
  `main` may use, and Publish refuses to run on any other ref.
- A ruleset protects `main`: changes go through pull requests only.
- What gets signed is decided here, not by whoever starts Publish. The
  dispatch carries nothing; every run reads the releases itself. A forged or
  extra dispatch only rebuilds the same catalog, so the credential that
  starts Publish only needs to start workflows.
- A release asset alone does not prove the release workflow built it: anyone
  with write access to 10sense/10sense can upload one by hand. Publish
  therefore requires a build provenance attestation signed for that repo's
  `release.yml` running on `main` on a GitHub-hosted runner
  (`gh attestation verify`). A package without one fails the run. The
  packages released before attestations (0.8, 0.9, 0.11, 0.12) are accepted
  by exact SHA-256 instead (`PRE_ATTESTATION_SHA256`); that list never grows.
- The source repo and workflow are named in `publish.yml`
  (`SOURCE_REPO`, `SOURCE_WORKFLOW`); nothing Publish downloads can change
  them.

## Secrets and files

| Name | What |
| --- | --- |
| `PKG_SIGNING_KEY` (secret of the `signing` environment) | RSA private key (PEM) that signs the catalog |
| `keys/10sense.pub` | The matching public key. Firewalls trust its sha256 fingerprint |
| `static/10sense.conf` | The pkg repository configuration a firewall uses |
| `static/index.html` | The install page, a Jekyll template; `{{ site.data.release.version }}` is the current release |
| `KEEP` in `publish.yml` | How many versions the catalog holds (5) |

The workflow refuses to sign when the key does not match `keys/10sense.pub`.

`.github/workflows/packages-pushed.yml` and the `packages` branch belong to
the previous setup, in which the source repo pushed the packages here with a
deploy key. Publish no longer reads them; they are removed once the source
repo starts Publish by dispatch.

## Rotating the key

Generate a new key, replace `keys/10sense.pub` and `PKG_SIGNING_KEY` together,
and ship the new fingerprint in the plugin before the old one is revoked.
