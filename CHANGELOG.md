# Changelog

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
