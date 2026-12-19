# n-seiji/homebrew-tap

Homebrew cask for [just-desktops](https://github.com/n-seiji/just-desktops).

```sh
brew install --cask n-seiji/tap/just-desktops
```

[Update just-desktops](https://github.com/n-seiji/homebrew-tap/actions/workflows/update-just-desktops.yml) checks the latest public release hourly. To update sooner, select **Run workflow** on `main`. The job only accepts newer versions and verifies the zip against the published SHA-256 and the just-desktops release workflow's build attestation before updating the cask.

NovakeyR is no longer distributed here. From 0.1.3 it ships as a signed `.pkg` on [its Releases](https://github.com/n-seiji/novakey-r/releases/latest), so updates keep it in Input Sources. If you installed it from this tap, run `brew uninstall --cask novakey-r` (without `--zap`), then install the `.pkg` and add NovakeyR to Input Sources again.
