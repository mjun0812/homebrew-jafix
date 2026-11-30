# Homebrew tap for jafix

Install [jafix](https://github.com/mjun0812/jafix) on Apple Silicon Mac or Linux (x86_64 or ARM64).

```sh
brew install mjun0812/jafix/jafix
```

To upgrade after a new version is published, run these commands.

```sh
brew update
brew upgrade mjun0812/jafix/jafix
```

## Updating the formula

After publishing a stable [jafix release](https://github.com/mjun0812/jafix/releases), update `version` and the three `sha256` values in `Formula/jafix.rb` from the release's `checksums.txt`. The installation workflow checks all three platforms.
