# Privacy

**Short version:** Clipass keeps everything on your Mac. There's no account, no cloud, no analytics and no ads, and
the app and its extension don't send your data anywhere.

*Last updated: 11 December 2026, for Clipass 1.3.0.*

## What Clipass collects

Nothing. Clipass has no servers, no sign-up and no tracking. Its code makes no network requests. The only time it
opens anything online is when you click a link to the author's website (husnaingohar.com) or **See releases** in
Settings → Updates (this GitHub repository). Those open in your browser.

Because Clipass doesn't go online, it can't check for updates by itself. You can watch this repository's releases
instead.

## What Clipass stores on your Mac

Everything lives in one folder: `~/Library/Application Support/Clipass`.

| What | Where | Protected by |
|---|---|---|
| Clipboard history and settings | `clipstack-data.json` | Your Mac user account (not encrypted) |
| Copied images | `clipboard-images/` | Your Mac user account (not encrypted) |
| Locked items | inside the history file and `clipboard-images/` | Hidden behind Touch ID or PIN; **encrypted** once you have a password vault |
| Password vault: logins, notes, folders | `vault.json` | **Encrypted** with your master password |
| Vault key for Touch ID / PIN unlock | macOS Keychain, item "Clipass Safe Storage" | The macOS Keychain |
| PIN | `clipstack-data.json`, as a scrypt hash | The PIN itself is never stored |

Some file names still say "clipstack", the app's first name. Clipass was called Tuckbox until version 1.3.0: if
you used Tuckbox, a link named `Tuckbox` in the same place points to the Clipass folder.

### Clipboard

While monitoring is on, Clipass reads the clipboard about twice a second and saves new text and images to its
history. You control it:

- **Private Mode** stops it for 10 minutes, 30 minutes, an hour or until you turn it off.
- **Block sensitive items** stops it from saving things that look like passwords, API keys or tokens.
- **History size** limits how much it keeps. **Clear History** deletes everything except pinned and locked items.
- **Clear on logout** empties the history when you log out of your Mac.

Clipboard history that isn't locked is a plain file in your user folder, readable by apps you run as yourself, like
your other documents. Lock anything private, and turn on FileVault so the disk is encrypted when your Mac is off.

### Password vault

- Your **master password** is never saved. Clipass turns it into a key with scrypt and uses that to unlock a random
  vault key.
- The vault is encrypted with **AES-256-GCM**.
- The **recovery key** you save at setup can also unlock the vault key. Keep it away from your Mac.
- **Touch ID and PIN unlock** keep the vault key in the macOS Keychain. Turn this off in Settings → Password Vault
  if you want only the master password to work.
- The vault **locks itself** after 15 minutes by default, and when your Mac sleeps or the screen locks.

Nobody, including the author, can open your vault without your master password or your recovery key.

## The Chrome extension

- **What it stores:** nothing permanent. After you sign in to a site, it holds that login in Chrome's in-memory
  session storage for up to a few minutes, until you choose Save or Not now. Your list of never-save sites is kept
  in the encrypted vault, not in Chrome.
- **Who it talks to:** only the Clipass app on the same Mac, through Chrome's native messaging. It doesn't talk to
  any server.
- **What it sees:** to find sign-in forms and show its fill menu, it runs on the web pages you visit. It reads
  login fields when you fill or submit them. It doesn't read or send anything else from the page.
- **Permissions:** `nativeMessaging` (to reach the Clipass app), `storage` (the short-lived session storage above),
  `activeTab` and access to `http` and `https` pages (to fill sign-in forms).

## Deleting your data

Quit Clipass and delete the folder `~/Library/Application Support/Clipass`. To remove the Keychain item too, open
Keychain Access and delete **Clipass Safe Storage** (and **Tuckbox Safe Storage**, if you used Tuckbox). [INSTALL.md](INSTALL.md#-uninstalling) has the steps.

## Changes

If a future version changes any of this, for example the planned Pro version, this page will say so before that
version is released.

## Contact

Questions about privacy: [open an issue](https://github.com/oyegohar/clipass/issues) or get in touch through
[husnaingohar.com](https://husnaingohar.com).
