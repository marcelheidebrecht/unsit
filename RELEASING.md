# Releasing

Pushing a tag `vX.Y.Z` runs `.github/workflows/release.yml` on a macOS runner
(the macOS tray needs cgo, so darwin builds there; linux and windows
cross-compile). It:

1. runs the tests,
2. builds linux amd64/arm64, darwin arm64/amd64 and windows amd64 with
   GoReleaser, and publishes a GitHub release with the archives, `.deb`,
   `.rpm` and Arch (`.pkg.tar.zst`) packages for Linux, and `checksums.txt`,
3. attests the archives' build provenance,
4. updates the Homebrew cask in `marcelheidebrecht/homebrew-tap`,
5. pushes a winget manifest to your fork of `winget-pkgs` and opens a pull
   request against `microsoft/winget-pkgs` (paused for now, see winget below).

Tags with a pre-release suffix (`v1.1.0-rc1`) make a GitHub pre-release and
skip steps 4 and 5.

The `release-snapshot` job in `ci.yml` runs the same build without
publishing on every push, so a broken release config shows up before you tag.

## One-time setup

1. **Homebrew tap.** Create a public repository `marcelheidebrecht/homebrew-tap` with
   an initial commit (a README is enough). Create a fine-grained personal
   access token with *Contents: read and write* on that repository only, and
   save it as the repository secret `HOMEBREW_TAP_TOKEN`.

2. **winget.** Fork `microsoft/winget-pkgs` into your account. Create a
   classic personal access token with the `public_repo` scope (opening a pull
   request on a repository you don't own needs a classic token) and save it
   as the secret `WINGET_TOKEN`. The package identifier is
   `marcelheidebrecht.unsit`. GoReleaser derives it and the manifest path
   from `publisher` under `winget` in `.goreleaser.yaml`, so `publisher` is
   a fixed name instead of the repository owner: the identifier should
   not change later. Microsoft reviews each pull request, the first one more
   closely; until it merges, `winget install unsit` finds nothing and
   Windows users need `install.ps1`.

   While that first pull request (1.1.0) is open, `skip_upload` under
   `winget` is `true`, so releases open no further pull requests. Set it
   back to `auto` once it merges, and submit the versions released in
   between by hand if you want them listed.

## Cutting a release

```sh
git tag -a v1.0.0 -m "v1.0.0"
git push origin v1.0.0
```

Then check that `brew install marcelheidebrecht/tap/unsit`, the Linux
packages from the release and, once Microsoft has merged the pull request,
`winget install unsit` install the new version.

## Signing

The binaries are not code-signed. The cask removes the quarantine flag after
install, as GoReleaser recommends for unsigned casks, so macOS lets it run
without a Gatekeeper prompt. Apple may stop honoring that; the lasting fix is
signing and notarizing through GoReleaser's `notarize` section, which needs a
paid Apple Developer account. On Windows, `install.ps1` downloads with
PowerShell, which does not mark files as coming from the internet, so
SmartScreen does not prompt; signing would still help reputation checks.

## Future work

- **AUR.** An `unsit-bin` package would give Arch and Omarchy users
  `yay -S unsit` with updates. The release config pushed it until December
  2026, but AUR account sign-ups have been closed since mid-2026 after a wave
  of malicious packages, so it never ran and was removed. Once sign-ups
  reopen, add GoReleaser's `aurs` section back with an SSH key secret.
- **Package repositories.** The Linux packages are plain downloads without
  automatic updates. An apt/dnf repository or Flathub would add updates, at
  the cost of hosting or a review and sandbox permissions for the tray.
