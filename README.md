# OpenBindings for Homebrew

Install [`ob`](https://github.com/openbindings/ob/releases/tag/v0.1.0), the
OpenBindings command-line tool, on macOS or Linux. This tap contains one
[cask](Casks/ob.rb) with Intel and Arm builds for both operating systems.

**Which version?** This cask installs the **0.1.0** release. Use the
[0.1.0 guide](https://github.com/openbindings/ob/blob/v0.1.0/README.md)
for its commands. The [0.2 development CLI](https://github.com/openbindings/ob)
uses different commands and builds from source.

## Install and check

```sh
brew install --cask openbindings/tap/ob
ob --version
ob --help
```

If the version differs, check `command -v ob` to see which executable your
shell selected. Inspect the installed cask with `brew info --cask openbindings/tap/ob`.
To remove it, run `brew uninstall --cask openbindings/tap/ob`.

## Maintaining the tap

GoReleaser generates the cask. Check the release version, download URLs and
checksums against the release assets before accepting an update.

## Validation

Run `ruby -c Casks/ob.rb` to check cask syntax, as ordinary CI does. Binary
installation and release qualification remain part of the release process.
