# Installing Viewr

Viewr is distributed as a signed and notarized DMG through GitHub Releases.

---

## Requirements

- macOS 12.0 Monterey or newer
- A Mac with Apple silicon or an Intel processor

---

## Install

1. Download the latest `Viewr-<version>.dmg` from [GitHub Releases](https://github.com/shaman-rostov/Viewr/releases/latest).
2. Optionally [verify the download](download.md#verify-download).
3. Open the DMG.
4. Drag **Viewr** to the **Applications** folder.
5. Eject the DMG and launch Viewr from Applications.

On first launch macOS may show the standard "downloaded from the Internet" prompt — click **Open**.

---

## Install with Homebrew

If you use [Homebrew](https://brew.sh), install Viewr from its tap instead:

```bash
brew install --cask shaman-rostov/tap/viewr
```

Homebrew downloads the same signed and notarized DMG from GitHub Releases and puts Viewr in Applications. If Homebrew refuses to load the cask from an untrusted tap, run `brew trust shaman-rostov/tap` first.

---

## First Steps

Choose **File → Open Folder…** (⇧⌘O) and pick a folder. macOS lets Viewr open only the folders you choose; **File → Open Recent Folder** opens them again later. See [Using Viewr](usage.md).

---

## Update

Viewr does not check for updates itself (it makes no network connections). Watch this repository's releases on GitHub (**Watch → Custom → Releases**) to be notified, then download the new DMG and drag Viewr to Applications again, choosing **Replace**. Your settings and recent folders are kept.

With Homebrew, run `brew upgrade --cask viewr`.

---

## Uninstall

Quit Viewr and move it from Applications to the Trash. Its settings and recent folders are stored in its sandbox container, `~/Library/Containers/com.shinkarenko.viewr`; move that folder to the Trash too to remove them.

With Homebrew, `brew uninstall --cask viewr` removes the app, and `brew uninstall --zap --cask viewr` also removes its settings and recent folders.
