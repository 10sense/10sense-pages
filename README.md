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
   `releases/v<version>/` against its `SHA256SUMS`, signs the catalog with
   `pkg repo` on FreeBSD, renders the install page in `static/` with Jekyll
   (`actions/jekyll-build-pages`) for the release named in `release.json`,
   and deploys it all to GitHub Pages. It also runs on a
   manual dispatch, and when `main` changes the workflow, `keys/` or `static/`.
4. After the deploy, the `release` job of the same workflow creates a GitHub
   release `v<version>` of this repo, with `os-10sense-<version>.pkg`
   attached, for each version on the `packages` branch that has none yet, and
   marks the one in `release.json` as latest. Existing releases are left
   alone. The job has `contents: write` but no access to the `signing`
   environment.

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
| `static/index.html` | The install page, a Jekyll template; `{{ site.data.release.version }}` is the current release |
| `release.json` (on the `packages` branch) | The current release, written by the source repo. It picks the version shown on the page and served at `/os-10sense.pkg`; without it, the highest version is used |

The workflow refuses to sign when the key does not match `keys/10sense.pub`.

## Rotating the key

Generate a new key, replace `keys/10sense.pub` and `PKG_SIGNING_KEY` together,
and ship the new fingerprint in the plugin before the old one is revoked.
