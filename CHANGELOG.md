# Changelog

## 1.3.0 · 11 December 2026

The first public release of Clipass (earlier versions were private).

- **Apple silicon and Intel.** One download, `Clipass-1.3.0-universal.dmg`, works on any Mac with macOS 12 or later.

**Mac app**

- Clipboard history for text and images, opened with `⌘ ⇧ V` from any app, and Quick Search with `⌘ ⇧ Space`.
- Items sorted into Text, Code, Links, Emails, Images, Sensitive, Locked and Pinned. Code shows its language.
- Locked items with titles, opened with Touch ID or a PIN, and encrypted once you have a password vault.
- Sensitive items (API keys, tokens, private keys, card numbers) marked, with hidden previews and an option to
  block them.
- Private Mode for 10 minutes, 30 minutes, an hour or until turned off.
- Password vault: master password, recovery key, Touch ID or PIN unlock, auto-lock, folders, favourites, search,
  password generator, password history and secure notes.
- Import logins and notes from a RoboForm, Chrome or similar CSV file. Rows too long to import are listed instead
  of being cut short.

**Chrome extension**

- Popup with tabs for This site, Logins, Notes and Generator. The login you pick opens as a card with clearly
  labelled **Username · Copy** and **Password · Copy** buttons and **Fill on this page**. After you copy a password,
  a countdown shows when Clipass clears it from the clipboard (90 seconds). Tooltips on every icon, full keyboard
  use, and dark and light mode.
- Fill menu on sign-in fields, and "Fill and log in".
- Offers to save new logins and update changed passwords, keeping staging sites separate from the main site.
- The popup never receives your saved passwords. A page gets a login only after the extension checks that the
  login belongs to that page's site.
- Keeps nothing in the browser: it talks only to the Clipass app on your Mac.
