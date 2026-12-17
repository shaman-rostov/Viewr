# Security Policy

## Supported Versions

Security fixes are made against the latest release; older versions are not patched separately.

| Version | Supported |
| --- | --- |
| Latest release | ✅ |
| Older releases | ❌ |

---

## Reporting a Vulnerability

If you find a security vulnerability in Viewr, please **do not open a public GitHub issue**.

Instead, report it privately using [GitHub Security Advisories](https://github.com/shaman-rostov/Viewr/security/advisories/new) for this repository. This creates a private discussion visible only to you and the maintainers until a fix is ready.

Please include:

- A description of the vulnerability and its potential impact.
- Steps to reproduce, or a sample file if a particular file triggers it.
- The Viewr version, macOS version and Mac model.

We'll acknowledge reports as soon as possible and keep you updated as the issue is investigated and fixed. Once a fix is released, we'll credit reporters who wish to be credited.

---

## Scope

Viewr opens files you choose and decodes them with Apple's frameworks (ImageIO, PDFKit, AVFoundation). Its security surface mainly concerns:

- **File handling** — a crafted picture, PDF, text, video or audio file that makes Viewr run code, read outside the folder you opened or corrupt files.
- **App Sandbox** — Viewr runs in the App Sandbox and can only open folders you choose. Any way around this is a security issue.
- **Deletion** — Delete must move a file to the Trash; only Delete Immediately (⌥⌘⌫), after its confirmation, may remove a file for good. Anything else that deletes or changes a file is a security issue.
- **Network** — Viewr makes no network connections. Any code path that sends data off the Mac is a security issue.

A file that simply fails to open, or a format macOS cannot decode, is a regular [bug](https://github.com/shaman-rostov/Viewr/issues), not a security issue.

---

## Disclosure Policy

We follow coordinated disclosure: once a reported vulnerability is confirmed and a fix is available, we'll publish a security advisory describing the issue and crediting the reporter (unless anonymity is requested).
