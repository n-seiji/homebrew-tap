# n-seiji/homebrew-tap

Homebrew cask for [just-desktops](https://github.com/n-seiji/just-desktops).

```sh
brew install --cask n-seiji/tap/just-desktops
```

## Updating the cask

After publishing a just-desktops release, update the cask by hand. `main` only accepts signed commits, so a workflow cannot push there with `git push`. Check that the zip matches the published SHA-256 and was built by the just-desktops release workflow from `main` before trusting its checksum:

```sh
version=X.Y.Z
zip=just-desktops-$version.app.zip
dir=$(mktemp -d) && cd "$dir"
gh release download "v$version" -R n-seiji/just-desktops -p "$zip" -p "$zip.sha256"
shasum -a 256 -c "$zip.sha256"
gh attestation verify "$zip" -R n-seiji/just-desktops \
  --signer-workflow n-seiji/just-desktops/.github/workflows/release.yml \
  --source-ref refs/heads/main
cut -d' ' -f1 "$zip.sha256"
```

If both checks pass, set `version` and `sha256` in `Casks/just-desktops.rb` to the new version and the printed hash, then open a pull request.

NovakeyR is no longer distributed here. From 0.1.3 it ships as a signed `.pkg` on [its Releases](https://github.com/n-seiji/novakey-r/releases/latest), so updates keep it in Input Sources. If you installed it from this tap, run `brew uninstall --cask novakey-r` (without `--zap`), then install the `.pkg` and add NovakeyR to Input Sources again.
