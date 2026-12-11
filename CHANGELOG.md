# Changelog

## 1.3.0 · 11 December 2026

**Tuckbox is now Clipass.** Same app, new name: "Tuckbox" was already used by other products.

- **Runs on Intel Macs too.** One download, `Clipass-1.3.0-universal.dmg`, works on Apple silicon and Intel Macs
  with macOS 12 or later.
- **Your data comes with you.** On its first start, Clipass moves your history, settings and vault from
  `~/Library/Application Support/Tuckbox` to `~/Library/Application Support/Clipass`, and leaves a link with the old
  name so Chrome keeps finding the extension. [Coming from Tuckbox](INSTALL.md#coming-from-tuckbox) has the steps.
- **New extension popup:** tabs for This site, Logins, Notes and Generator. The login you pick opens as a card
  with clearly labelled **Username · Copy** and **Password · Copy** buttons and **Fill on this page**. After you copy a
  password, a countdown shows when Clipass clears it from the clipboard (90 seconds). Tooltips on every icon, full
  keyboard use, and dark and light mode. The fill menu on sign-in pages and the save prompt have the new look too.
- **Safer filling.** The popup never receives your saved passwords. A page gets a login only after the extension
  checks that the login belongs to that page's site.
- Site matching uses a fresh copy of the Public Suffix List.

After updating, Clipass asks for your master password once, because the Touch ID key was saved under the old name.

## 1.2.1 · 6 December 2026

The first public release of Tuckbox (earlier versions were private, under the name ClipStack).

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

- Fill menu on sign-in fields, and "Fill and log in".
- Offers to save new logins and update changed passwords, keeping staging sites separate from the main site.
- Popup with search, copy username, fill, edit, password generator and your notes.
- Keeps nothing in the browser: it talks only to the Tuckbox app on your Mac.

**Moving from ClipStack:** if you used a private ClipStack build, Tuckbox moves your data from
`~/Library/Application Support/clipstack` to `~/Library/Application Support/Tuckbox` on first start.
