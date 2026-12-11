<p align="center">
  <img src="assets/banner.png" width="100%" alt="Clipass: clipboard history and a password vault for your Mac, with a Chrome extension. Everything stays on your Mac.">
</p>

<p align="center">
  <a href="https://github.com/oyegohar/clipass/releases/latest"><img src="https://img.shields.io/github/v/release/oyegohar/clipass?style=flat-square&color=3A6CF0&label=download" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-12%2B-1F2A44?style=flat-square&logo=apple&logoColor=white" alt="macOS 12 or later">
  <img src="https://img.shields.io/badge/chip-Apple%20silicon%20%2B%20Intel-1F2A44?style=flat-square" alt="Apple silicon and Intel">
  <img src="https://img.shields.io/badge/price-free-1F8A5B?style=flat-square" alt="Free">
  <img src="https://img.shields.io/badge/data-stays%20on%20your%20Mac-1F2A44?style=flat-square" alt="Your data stays on your Mac">
</p>

**Clipboard history and a password vault for your Mac, in one small app.** Press `⌘ ⇧ V` in any app to find
something you copied earlier and paste it. Keep your passwords and private notes in an encrypted vault, and fill
them in Chrome with the Clipass extension.

> **Clipass was called Tuckbox** until version 1.3.0. Same app, new name, and it now runs on Intel Macs too.
> Coming from Tuckbox? Your data comes with you: see [Coming from Tuckbox](INSTALL.md#coming-from-tuckbox).

- 📋 **Clipboard history** for text and images, sorted into code, links, emails and more
- 🔒 **Locked notes** that open only with Touch ID or your PIN
- 🔑 **Password vault** with a master password, Touch ID unlock and a password generator
- 🧩 **Chrome extension** that fills your logins and offers to save new ones
- 🏠 **Local only:** no account, no cloud, no tracking. Clipass never sends your data anywhere

<p align="center">
  <a href="https://github.com/oyegohar/clipass/releases/latest"><img src="assets/buttons/download.png" width="420" alt="Download for Mac: free, Apple silicon and Intel"></a>
  <a href="INSTALL.md"><img src="assets/buttons/install-guide.png" width="420" alt="Install guide: every step, with screenshots"></a>
</p>

> [!IMPORTANT]
> Clipass isn't notarized by Apple yet, so the first time you open it macOS blocks it. You allow it once in
> System Settings. **[The install guide](INSTALL.md)** shows every click, with screenshots.

## 📸 Screenshots

<p align="center">
  <img src="assets/screenshots/clipboard.png" width="100%" alt="Clipass clipboard history with a JavaScript snippet selected, its language detected and shown in the preview.">
</p>

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/passwords.png" alt="The Passwords tab: logins in folders, one login open with its username, hidden password and website."></td>
    <td width="50%"><img src="assets/screenshots/locked-note.png" alt="A locked note in the clipboard history. Its content stays hidden until you unlock it with Touch ID or your PIN."></td>
  </tr>
  <tr>
    <td><img src="assets/screenshots/extension-fill.png" alt="The Clipass extension on a sign-in page, showing the saved logins for that site under the email field."></td>
    <td><img src="assets/screenshots/extension-save.png" alt="After signing in with a new account, the Clipass extension asks whether to save the password."></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/extension-popup.png" width="360" alt="The Clipass extension popup, Logins tab: a search for alex, the first login open as a card with labelled Copy buttons for the username and the password."></td>
    <td align="center"><img src="assets/screenshots/extension-notes.png" width="360" alt="The Clipass extension popup, Notes tab: two notes and two locked notes that ask your Mac before they open."></td>
  </tr>
</table>

## 📥 Download

1. Download **`Clipass-1.3.0-universal.dmg`** from the [latest release](https://github.com/oyegohar/clipass/releases/latest).
2. Open it and drag Clipass into Applications.
3. Open Clipass. When macOS says it was **Not Opened**, click **Done** (not Move to Trash).
4. Go to **System Settings → Privacy & Security**, click **Open Anyway**, then **Open Anyway** again.

That's the short version. **[INSTALL.md](INSTALL.md)** has every step with screenshots, for macOS 12 to the
latest, plus the Chrome extension, updating, uninstalling and fixes for common problems.

<p align="center">
  <a href="INSTALL.md"><img src="assets/buttons/install-guide.png" width="420" alt="Install guide: every step, with screenshots"></a>
</p>

**Requirements:** a Mac with macOS 12 Monterey or later, with Apple silicon (M1 or newer) or an Intel processor.
One download works on both. The extension needs Google Chrome 116 or later.

## ✨ Features

### 📋 Clipboard history

- **`⌘ ⇧ V` from any app** opens your history next to the mouse. Pick an item and press `Enter` to paste it into
  the app you were using.
- **`⌘ ⇧ Space` opens Quick Search**, a small window for finding and pasting fast.
- **Text and images:** screenshots and copied pictures are kept too.
- **Sorted for you:** All, Text, Code, Links, Emails, Images, Sensitive, Locked and Pinned. Code is labelled with
  its language: HTML, CSS, JavaScript, TypeScript, PHP, Python, SQL, Shell, JSON, Markdown or XML.
- **Search** across everything you copied.
- **Pin** what you use often. Pinned items are never cleared.
- **Sensitive items spotted:** API keys, tokens, private keys and card numbers are marked and their previews hidden.
  You can also tell Clipass not to save them at all.
- **Private Mode** pauses the history for 10 minutes, 30 minutes, an hour or until you turn it off.
- **Your rules:** history size, open at login, a sound on copy, clear history when you log out, your own
  shortcuts. Dark and light mode follow your Mac.

### 🔒 Locked notes

- **Lock any item** in your history and give it a title. Its content is hidden until you unlock it with
  **Touch ID** or your **PIN**.
- **Encrypted** once you set up the password vault.
- Locked items stay when you clear your history.
- Too many wrong PINs and Clipass waits before letting you try again.

### 🔑 Password vault

- **One master password** protects the vault. It's never stored, and the vault file is encrypted with AES-256.
- **A recovery key** you save when you create the vault, in case you forget the master password.
- **Unlock with Touch ID or your PIN** day to day.
- **Locks itself** after 15 minutes (you choose), and when your Mac sleeps or the screen locks.
- **Folders, favourites and search** to keep logins organised.
- **Password generator:** length, upper and lower case, digits, symbols, and an option to skip look-alike
  characters such as `l` and `1`.
- **Password history:** the last 5 passwords of each login are kept when you change one.
- **Secure notes** for anything else private.
- **Import from a CSV** file exported from RoboForm, Chrome and most password managers.

### 🧩 Chrome extension

- **Fill in one click:** click a login field and pick from your saved logins for that site.
- **Save and update:** after you sign in, Clipass offers to save a new login or update a changed password.
- **Staging sites stay separate:** `staging.example.com` and `example.com` keep their own logins, and you can
  share one login across a whole domain when you want.
- **Popup** with tabs for This site, Logins, Notes and Generator. Copy a username or a password with clearly
  labelled buttons (passwords clear from the clipboard after 90 seconds), fill the page, edit a login, make a new
  password and open your notes.
- **Safer filling:** the popup never receives your saved passwords, and a page gets a login only
  after the extension checks that it belongs to that site.
- **Nothing is stored in the browser.** The extension asks the Clipass app on your Mac each time, and works only
  while the app is running.

The extension comes inside the app. Clipass → **Settings → Browser Extension** shows its folder, and
[the install guide](INSTALL.md#-step-6-add-the-chrome-extension) shows how to add it to Chrome.

## ⌨️ Keyboard shortcuts

| Action | Shortcut |
|---|---|
| Open Clipass | `⌘ ⇧ V` (you can change it) |
| Quick Search | `⌘ ⇧ Space` (you can change it) |
| Move through items | `↑` `↓` |
| Paste the selected item | `Enter` |
| Copy without pasting | `⌘ C` |
| Close | `Esc` |

## 🛡️ Privacy and security

- **No account, no sign-up, no analytics, no ads.** Clipass makes no network requests of its own. Links to the
  author's website and to this page open in your browser only when you click them.
- **Your data lives in one folder** on your Mac: `~/Library/Application Support/Clipass`.
- **The vault is encrypted** with AES-256-GCM. Your master password is turned into a key with scrypt and is never
  saved. Touch ID and PIN unlock keep the vault key in the macOS Keychain.
- **Plain clipboard history isn't encrypted.** It's protected by your Mac user account, like your other files.
  Lock anything private, and turn on FileVault.
- **The extension keeps nothing.** It talks only to the Clipass app on the same Mac, through Chrome's native
  messaging.

More detail: [PRIVACY.md](PRIVACY.md). To report a security problem: [SECURITY.md](SECURITY.md).

## 💸 Free now, Pro later

Clipass is free to download and use. A paid **Pro** version with more features is planned for later and will be
released separately. Everything you save stays in your own folder either way.

## ❓ FAQ

**Why does macOS block Clipass the first time?**
Apple lets an app open without a warning only when it's signed with a paid Apple Developer ID and checked by Apple
(notarized). Clipass isn't yet. You allow it once, and macOS remembers. [INSTALL.md](INSTALL.md) shows how, and how
to check that your download matches the published SHA-256.

**Do I have to use the password vault?**
No. The clipboard history works on its own. The vault, the Passwords tab and the extension are there when you
want them.

**Does it work on Intel Macs, Windows or other browsers?**
Intel Macs, yes: since version 1.3.0 one download runs on Apple silicon and Intel Macs with macOS 12 or later.
Windows and other browsers aren't supported yet. The extension is tested in Google Chrome.

**What if I forget my master password?**
Use the recovery key you saved when you created the vault. Without the master password or the recovery key, the
vault can't be opened, by you or anyone else.

**How do I hear about updates?**
Clipass doesn't connect to the internet, so it can't check for new versions itself. On this page, click
**Watch → Custom → Releases** to get an email when a new version is out. In the app, **Settings → Updates → See
releases** opens the list of versions.

**Where's the source code?**
Clipass is free to use, but its source code isn't public. This repository holds the downloads, the guides and the
issue tracker.

## 🐞 Feedback and bugs

Found a bug or have an idea? [Open an issue](https://github.com/oyegohar/clipass/issues/new/choose). Please never
paste passwords, notes or anything from your vault into an issue.

## 🎁 More free tools from the author

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://wordpress.org/plugins/wrensafe/"><img src="assets/products/wrensafe.png" alt="Wrensafe: free backup, restore and migration plugin for WordPress"></a>
      <p>🛡️ <b><a href="https://wordpress.org/plugins/wrensafe/">Wrensafe</a></b>: a free WordPress plugin to back up, restore and migrate sites, with checks at every step.</p>
    </td>
    <td width="33%" valign="top">
      <a href="https://chromewebstore.google.com/detail/random-auto-reload-auto-r/gckailjhecgadihdihkhljijhbednbef"><img src="assets/products/random-auto-reload.png" alt="Random Auto Reload: free Chrome extension that auto refreshes pages at random intervals"></a>
      <p>🔄 <b><a href="https://chromewebstore.google.com/detail/random-auto-reload-auto-r/gckailjhecgadihdihkhljijhbednbef">Random Auto Reload</a></b>: a free Chrome extension that refreshes pages at random or exact intervals, and alerts you when text appears or disappears.</p>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/oyegohar/wp-release-gate"><img src="assets/products/wp-release-gate.png" alt="wp-release-gate: AI agents and skills that check a WordPress plugin before it ships"></a>
      <p>✅ <b><a href="https://github.com/oyegohar/wp-release-gate">wp-release-gate</a></b>: free AI agents and skills that check a WordPress plugin before it ships.</p>
    </td>
  </tr>
</table>

## 📄 License

Free to download and use, at home or at work. All rights reserved. See [LICENSE](LICENSE).

## 👤 Author

**Husnain Gohar** · maker of [Wrensafe](https://wordpress.org/plugins/wrensafe/) and
[wp-release-gate](https://github.com/oyegohar/wp-release-gate) · [husnaingohar.com](https://husnaingohar.com) ·
[GitHub](https://github.com/oyegohar)
