# Download Viewr

## Latest Version

The latest version of Viewr is available on GitHub Releases.

[Download Viewr](https://github.com/shaman-rostov/Viewr/releases/latest)

Each release contains `Viewr-<version>.dmg`, signed with an Apple Developer ID certificate and notarized by Apple, and its SHA-256 checksum.

With [Homebrew](https://brew.sh):

```bash
brew install --cask shaman-rostov/tap/viewr
```

Homebrew checks the DMG against the same SHA-256 before installing it.

---

## System Requirements

Viewr requires **macOS 12.0 Monterey or newer**, on a Mac with Apple silicon or an Intel processor. One Universal app runs natively on both. See [Compatibility](compatibility.md).

---

## Verify Download

Each release includes the SHA-256 checksum of the DMG (`Viewr-<version>.dmg.sha256`, also in the release notes). To check your download, run in Terminal:

```bash
cd ~/Downloads
shasum -a 256 -c Viewr-1.0.0.dmg.sha256
```

It should print `Viewr-1.0.0.dmg: OK`. You can also check Apple's notarization:

```bash
spctl --assess --type open --context context:primary-signature --verbose=2 Viewr-1.0.0.dmg
```

which should report `accepted` and `source=Notarized Developer ID`.
