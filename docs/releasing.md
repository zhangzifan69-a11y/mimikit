# Publishing Mimikit Workflow

Windows x64 releases come from `release/workflow` in [this fork](https://github.com/zhangzifan69-a11y/mimikit/releases).
Keep the fork-specific public key, updater URL and Windows installer identity on this branch. Merge tested feature
commits from `contrib/asset-library-workflow` into it when preparing a release.

## Version and build

1. Increment the complete SemVer version, for example from `1.0.1-workflow.1` to `1.0.1-workflow.2`. Keep
   `package.json`, `package-lock.json`, `src-tauri/tauri.conf.json`, `src-tauri/Cargo.toml` and `src-tauri/Cargo.lock`
   in sync. Put the user-facing notes under the matching version heading in `CHANGELOG.md`.
2. Run the checks listed in the Makefile. Commit and push the release branch.
3. Use the original workflow signing key and password. The release script reads `TAURI_SIGNING_PRIVATE_KEY`
   or defaults to `~/.tauri/mimikit-workflow.key`. The public half must match the key embedded in the app.
   Keep an independent, secure backup of the private key and its password. Losing either requires a manual
   reinstall to change keys.
4. Run `node scripts/release.mjs --dry-run` on Windows. It builds NSIS, signs it, stages the release and verifies
   both Windows feed entries. Use an absolute `CARGO_TARGET_DIR` outside the live executable directory.
5. Publish the verified files as a stable GitHub release targeting the exact tested commit. Mark it latest so
   `/releases/latest/download/latest.json` resolves to it. The public files are the installer, its `.sig`,
   `latest.json` and optionally `SHA256SUMS.txt`. With an authenticated GitHub CLI, running
   `node scripts/release.mjs` builds, verifies and publishes directly.

## Windows signing example

When the password was saved locally using PowerShell's `ConvertFrom-SecureString` with Windows DPAPI, run the
following under the Windows account that protected it. The encrypted password file is specific to that account
and computer. Never include it or the key in repository files, logs or release uploads.

```powershell
$version = (Get-Content src-tauri/tauri.conf.json -Raw | ConvertFrom-Json).version
$env:CARGO_TARGET_DIR = Join-Path $PWD "release/v$version/target"
$env:TAURI_SIGNING_PRIVATE_KEY = Join-Path $HOME ".tauri/mimikit-workflow.key"
$protected = Get-Content -LiteralPath "$env:TAURI_SIGNING_PRIVATE_KEY.password.dpapi" -Raw | ConvertTo-SecureString
try {
    $env:TAURI_SIGNING_PRIVATE_KEY_PASSWORD = [System.Net.NetworkCredential]::new('', $protected).Password
    node scripts/release.mjs --dry-run
} finally {
    Remove-Item Env:\TAURI_SIGNING_PRIVATE_KEY_PASSWORD -ErrorAction SilentlyContinue
}
```

## Verify a public download offline

Put the downloaded `latest.json` and installer in the same directory. The verifier checks the endpoint, URLs,
platform aliases, signature and signed version against this branch's public key.

```sh
cargo run --locked --manifest-path src-tauri/Cargo.toml --example verify_feed -- release/v1.0.1-workflow.1 1.0.1-workflow.1 --windows-only
```

The inherited macOS and Linux packaging workflow is outside the current Windows release channel.
