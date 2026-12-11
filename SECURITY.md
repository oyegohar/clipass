# Security

## Reporting a problem

If you find a security problem in Clipass or its Chrome extension, please report it privately:

- **Preferred:** on this repository, open the **Security** tab and click **Report a vulnerability**. Only the author
  can see the report.
- Or get in touch through [husnaingohar.com](https://husnaingohar.com) and ask for a private channel.

Please don't open a public issue for a security problem, and never include real passwords or vault files. Say which
Clipass version and macOS version you used, what you did, and what happened.

Supported version: the [latest release](https://github.com/oyegohar/clipass/releases/latest). Fixes go into a new
release.

## How Clipass protects your data

- **Password vault:** AES-256-GCM encryption. The vault key is a random key, unlocked by a key derived from your
  master password with scrypt, or by your recovery key. The master password is never saved.
- **Touch ID and PIN unlock:** the vault key is kept in the macOS Keychain. The PIN is stored only as a scrypt
  hash, and repeated wrong PINs make Clipass wait longer before the next try.
- **Locked items:** hidden in every window until you unlock them, and encrypted once you have a vault.
- **Auto-lock:** the vault locks after 15 minutes by default, and when your Mac sleeps or the screen locks.
- **App windows:** sandboxed with context isolation and a strict Content Security Policy. They can't load remote
  content or navigate away.
- **Extension:** talks only to the Clipass app on the same Mac, through Chrome's native messaging, and keeps no
  passwords in Chrome.

## What it can't protect against

Be clear about the limits, as with any password manager:

- **Malware already running on your Mac as you** can read what you type and what's on screen, and can reach your
  data while the vault is unlocked. Keep macOS up to date and install software only from sources you trust.
- **Clipboard history that isn't locked is not encrypted.** It's protected by your Mac user account, like your other
  files. Lock anything private and turn on FileVault.
- **Clipass is not notarized by Apple yet.** It's signed ad hoc, so macOS can't confirm who made it. Download it only
  from this repository's releases and check the SHA-256 listed with each release (see [INSTALL.md](INSTALL.md)).
