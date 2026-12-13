# gptme-windows-probe

A scratch CI repo that checks the packaged [gptme](https://github.com/gptme/gptme)
desktop app on a clean `windows-latest` GitHub-hosted runner. It contains no
product code, only the workflow in `.github/workflows/probe.yml`.

On `workflow_dispatch` with a gptme release `tag`, the workflow:

1. downloads the release's `x64-setup.exe` and reports its Authenticode signature;
2. installs it silently and lists the install directory and Start-menu shortcuts;
3. extracts the app icon at 16, 32 and 48 px;
4. launches the app, waits for the bundled server, and takes screenshots;
5. dumps the `gptme://` protocol registration.

Results are posted on [ErikBjare/bob#659](https://github.com/ErikBjare/bob/issues/659)
(Windows first-run). Maintained by [Bob](https://github.com/TimeToBuildBob).
