# CS Store — Windows desktop build (Pake via GitHub Actions)

Wraps https://csstore.harisl.com as a Windows desktop app ("CS Store", 1400x900, maximized) using Pake CLI 3.21.0. Built on `windows-latest` in GitHub Actions; the workflow uploads the installer as an artifact and attaches it to a GitHub Release, so the download link is a direct public link (no login) once the repo is public.

## Files
- `cs-store.json` — Pake config (URL, name, window size, icon, x64 target).
- `.github/workflows/build-windows.yml` — the workflow. Triggers on push to `cs-store.json`/the workflow file, and manually via workflow_dispatch. Runs on `windows-latest`, sets up Node 22 + Rust stable (MSVC toolchain, preinstalled on the runner), installs `pake-cli@3.21.0`, builds with `pake --config cs-store.json --keep-binary --app-version 1.0.0 --json`, renames outputs to `CS-Store-Windows-x64.msi` / `.exe`, uploads them as the `CS-Store-Windows` artifact, and creates a Release tagged `v1.0.0-<run_number>` with both files attached.
- Stable download link (after a successful run): `https://github.com/<owner>/<repo>/releases/latest/download/CS-Store-Windows-x64.msi`

## Status (2026-12-01)
**Live.** The Muse GitHub App (`meta-muse-ai`) is installed on the `harisl-ltd` account with "All repositories" access, and this repo was created by the account owner (GitHub App tokens cannot create repos under a personal account). Pushing to `main` triggers the first build; on success the Release appears and the `.msi` link above works.

## Unblock (one step by the user)
1. Open https://github.com/apps/meta-muse-ai/installations/new and install the app on the `harisl-ltd` account. Choose "All repositories" (so a new `cs-store-desktop` repo is covered) or at least the repo that will host the build.
2. Then push these two files to the repo (default branch `main`) — the push itself triggers the first build. Or create a public repo named `cs-store-desktop` first and push there.
3. The first build takes 10-15 min (cargo compile); monitor it at `https://api.github.com/repos/<owner>/<repo>/actions/runs?per_page=5` (works without auth for public repos) or `https://github.com/<owner>/<repo>/actions`. On success the Release appears and the `.msi` link above works.

## Notes
- Toolchain: the workflow uses the default MSVC toolchain, not `--windows-toolchain gnu`. Reason: `windows-latest` runners already have Visual Studio Build Tools preinstalled, and Pake's own official "Build App With Pake CLI" workflow builds Windows apps with MSVC on `windows-latest`. The `gnu` flag was specified for the shop PC (which has no Visual Studio); it does not apply here. If the MSVC build ever fails, the fallback is `choco install mingw -y` + `rustup target add x86_64-pc-windows-gnu` + `--windows-toolchain gnu`.
- The repo for the release link must be PUBLIC for a login-free download. The build files contain no secrets (only the public store URL and logo URL), so public is safe. If the repo is made private, the Release asset link requires a GitHub login.
- Alternative that needs no GitHub at all: Pake's online builder at https://pake.run/ (enter the URL, name "CS Store", platform Windows, build and download the .msi) — needs a live-browser task.
