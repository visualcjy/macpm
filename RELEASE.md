# Releasing macpm 3.4.1

This checklist prepares a GitHub tag and a PyPI upload.  It does not push or
publish anything by itself.

## 1. Preconditions

- macOS Apple Silicon, Python 3.9+.
- Clean working tree (`git status`), all tests passing.
- Version is `3.4.1` in:
  - `setup.py`
  - `macpm/__init__.py` (`__version__`)
  - the banner and `--version` derive from it (`macpm/macpm.py`)
- `CHANGELOG.md` has the `3.4.1` entry.

## 2. Test from source

```sh
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install -e .
python3 -m unittest discover -s tests -v

macpm --help
macpm-dump           # one sample per second, Ctrl+C to stop
```

## 3. Build and validate PyPI artifacts

```sh
python3 -m pip install --upgrade build twine
rm -rf dist build *.egg-info
python3 -m build
python3 -m twine check dist/*
```

Test the wheel in a **clean** venv (this is the real "no source tree" test):

```sh
python3 -m venv /tmp/macpm-wheel-test
/tmp/macpm-wheel-test/bin/pip install dist/macpm-3.4.1-py3-none-any.whl
/tmp/macpm-wheel-test/bin/macpm --help
/tmp/macpm-wheel-test/bin/macpm-dump   # Ctrl+C
```

## 4. Publish to PyPI

Publishing uses PyPI Trusted Publishing (OIDC) — no API token is stored in
the repository or in GitHub secrets.

One-time setup:

1. On PyPI, add a trusted publisher.  Because `macpm` already exists on
   PyPI, use the project settings page —
   <https://pypi.org/manage/project/macpm/settings/publishing/> —
   not the account-level "pending publisher" page (that one is only for
   projects that do not exist yet).

   | Field | Value |
   |---|---|
   | Owner | `visualcjy` |
   | Repository name | `macpm` |
   | Workflow name | `release.yml` |
   | Environment name | `pypi` |

2. On GitHub, keep the repository variable
   `PUBLISH_PYPI=true` (Settings → Secrets and variables → Actions →
   Variables) and the `pypi` environment.  Without the variable the release
   workflow only creates the GitHub release.

After that, pushing a `v*` tag builds and uploads to PyPI automatically:
the `release.yml` workflow runs in the `pypi` environment, and the PyPI job
skips files that already exist, so re-runs are safe.  A manual
`workflow_dispatch` on the tag re-runs only the build and PyPI jobs.

Manual alternative (fallback, e.g. when OIDC is unavailable):

```sh
# requires a PyPI API token in ~/.pypirc or TWINE_PASSWORD
python3 -m twine upload --non-interactive \
    dist/macpm-3.4.1.tar.gz dist/macpm-3.4.1-py3-none-any.whl
```

Then verify:

```sh
python3 -m pip install --upgrade macpm==3.4.1
macpm --version
```

## 5. Publish to GitHub

```sh
git add setup.py pyproject.toml MANIFEST.in README.md CHANGELOG.md RELEASE.md \
        macpm packaging tests .github bin
git commit -m "Release macpm 3.4.1: model view polling and macOS discovery fixes"
git tag -a v3.4.1 -m "macpm 3.4.1"
git push origin main
git push origin v3.4.1
```

The `Release` workflow builds the sdist/wheel, checks metadata and attaches
the artifacts to a GitHub release.  The release body is generated from the
matching `CHANGELOG.md` section, so the tag version must have an entry before
pushing.  The PyPI job is opt-in: set the repository
variable `PUBLISH_PYPI=true` (Settings → Secrets and variables → Actions →
Variables) to publish to PyPI via trusted publishing.  Leaving it unset keeps
tag pushes to a GitHub release only.
If you prefer a manual release, create one from the tag and upload
`dist/*.whl`, `dist/*.tar.gz` and the standalone tarball.

## 6. Standalone binaries (optional)

### macOS (arm64)

On an Apple Silicon build machine:

```sh
PYTHON=python3 packaging/build.sh
```

This produces:

```text
dist/macpm-3.4.1-macos-arm64.tar.gz
```

Attach it to the GitHub release.  The binaries are ad-hoc signed, not
notarized; see `packaging/README.txt` for the Gatekeeper note.  To notarize,
pass `CODESIGN_ID` to the build script and submit/staple the archive with
`notarytool`.

### Linux (x86_64 / aarch64)

The `Release` workflow builds these four files on native Ubuntu runners
(`ubuntu-22.04` and `ubuntu-22.04-arm`) on every `v*` tag push and attaches
them to the release.  The manual steps below are only needed for a local
build.

On a Linux build host (an arm64 Ubuntu VM in OrbStack is enough: the script
runs the x86_64 interpreter through Rosetta):

```sh
packaging/build-linux.sh both --deb
```

The first run downloads python-build-standalone (cached in
`~/.cache/macpm-build/pbs`) and produces:

```text
dist/macpm-3.4.1-linux-x86_64.tar.gz
dist/macpm-3.4.1-linux-aarch64.tar.gz
dist/macpm_3.4.1_amd64.deb
dist/macpm_3.4.1_arm64.deb
```

Both architectures keep a glibc 2.17 floor.  Building x86_64 on an arm64 host
needs `binutils-x86-64-linux-gnu` (for `objcopy`) and the amd64 glibc
(`dpkg --add-architecture amd64`, `libc6:amd64`).  Attach the four files to
the release next to the macOS tarball.

## 7. Update the Homebrew tap

`brew install visualcjy/macpm/macpm` installs the standalone tarball from the
tap at <https://github.com/visualcjy/homebrew-macpm>.  After attaching a new
`dist/macpm-X.Y-macos-arm64.tar.gz` to the release, bump the formula:

```sh
shasum -a 256 dist/macpm-X.Y-macos-arm64.tar.gz
```

then in the tap repository, `Formula/macpm.rb`:

```ruby
url "https://github.com/visualcjy/macpm/releases/download/vX.Y/macpm-X.Y-macos-arm64.tar.gz"
sha256 "<the hash above>"
```

Verify before pushing:

```sh
brew audit --strict visualcjy/macpm/macpm
brew style visualcjy/macpm/macpm
brew reinstall visualcjy/macpm/macpm
brew test macpm
```

The formula only needs a version/sha bump; `version` is derived from the URL.
