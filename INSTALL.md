# Install Clipass, step by step

This guide takes about five minutes. It covers the Mac app, the first-time security prompt from macOS, and the
Chrome extension. At the end are [updating](#-updating), [coming from Tuckbox](#coming-from-tuckbox),
[uninstalling](#-uninstalling) and [fixes for common problems](#-troubleshooting).

The screenshots are from macOS 27 in dark mode. Other versions look a little different, but the buttons have the
same names.

**Contents**

1. [Check your Mac](#-step-1-check-your-mac)
2. [Download Clipass](#-step-2-download-clipass)
3. [Move it to Applications](#-step-3-move-it-to-applications)
4. [Open it the first time](#-step-4-open-it-the-first-time)
5. [Allow pasting](#-step-5-allow-pasting)
6. [Add the Chrome extension](#-step-6-add-the-chrome-extension) (optional)
7. [Set up the password vault](#-step-7-set-up-the-password-vault) (optional)

> [!NOTE]
> **Why does macOS warn you about Clipass?** Apple lets an app open without a warning only when its maker pays for
> an Apple Developer ID and Apple checks ("notarizes") each version. Clipass doesn't have that yet, so macOS says
> it can't verify the app. You allow it once and macOS remembers. If you'd like to be sure your download is the
> real one, check its SHA-256 in [Step 2](#-step-2-download-clipass).

## 💻 Step 1: Check your Mac

Click the **Apple menu  → About This Mac**.

- **macOS** must be **12 Monterey** or later.
- **Chip** can be Apple silicon (**Apple M1** or newer) or Intel (shown as **Processor**, for example
  **Intel Core i5**). The same download works on both.

Intel Macs that can run macOS 12 are mostly from 2015 or later. Older Macs can't install Clipass.

Note your macOS version: Step 4 is different for macOS 15 and later.

## 📥 Step 2: Download Clipass

1. Open the [latest release](https://github.com/oyegohar/clipass/releases/latest).
2. Under **Assets**, click **`Clipass-1.3.0-universal.dmg`**. It goes to your **Downloads** folder.

<details>
<summary><b>Optional: check that the download is genuine</b></summary>

Each release lists a SHA-256 for the DMG in its notes and in `SHA256SUMS.txt`. To compare:

1. Open **Terminal** (Applications → Utilities → Terminal).
2. Type this and press `Return`:

   ```sh
   shasum -a 256 ~/Downloads/Clipass-1.3.0-universal.dmg
   ```

3. The long line of letters and numbers it prints must match the release's SHA-256 exactly. If it doesn't, delete
   the file and download it again from this page only.

</details>

## 📂 Step 3: Move it to Applications

1. Double-click **`Clipass-1.3.0-universal.dmg`** in Downloads. A window opens with the Clipass icon and an
   Applications folder.
2. **Drag the Clipass icon onto the Applications folder.**

   <img src="assets/install/01-dmg-window.png" width="540" alt="The Clipass disk image window: the Clipass icon on the left, an arrow, and the Applications folder on the right.">

3. Close the window, then eject the disk: in Finder's sidebar, click the ⏏ next to **Clipass 1.3.0**.

Always open Clipass from your Applications folder, not from the disk image.

## 🔓 Step 4: Open it the first time

Pick the steps for your macOS version. You do this only once per version you install.

### macOS 15 Sequoia or later

macOS 15 removed the old right-click shortcut, so you allow the app in System Settings.

1. Open **Applications** in Finder and double-click **Clipass**.
2. macOS says **"Clipass" Not Opened**. Click **Done**.
   **Don't click Move to Trash**, even though it's the blue, highlighted button: it moves Clipass to the Trash.

   <img src="assets/install/02-not-opened.png" width="300" alt="The macOS message: &quot;Clipass&quot; Not Opened. Apple could not verify &quot;Clipass&quot; is free of malware. The Done button is highlighted, below the blue Move to Trash button.">

3. Open the **Apple menu  → System Settings → Privacy & Security**.
4. Scroll down to the **Security** section. You'll see **"Clipass" was blocked to protect your Mac.**
   Click **Open Anyway**.

   <img src="assets/install/03-open-anyway.png" width="548" alt="System Settings, Privacy &amp; Security, Security section: &quot;Clipass&quot; was blocked to protect your Mac, with the Open Anyway button highlighted.">

5. macOS asks **Open "Clipass"?** Click **Open Anyway**. Again, **Move to Trash** is the blue button: skip it.

   <img src="assets/install/04-open-anyway-confirm.png" width="300" alt="The macOS message: Open &quot;Clipass&quot;? The Open Anyway button is highlighted, between Move to Trash and Done.">

6. If macOS asks, confirm with **Touch ID** or your **Mac login password**.

Clipass opens, and macOS won't ask again for this version.

> [!TIP]
> The **Open Anyway** button shows only for about an hour after you tried to open the app. If it isn't there,
> double-click Clipass in Applications again, click **Done**, and go back to Privacy & Security.

### macOS 12 Monterey, 13 Ventura or 14 Sonoma

1. Open **Applications** in Finder.
2. **Right-click** (or Control-click) **Clipass** and choose **Open**.
3. In the message that appears, click **Open**.

If you only see **Cancel** or **Move to Trash**, use the macOS 15 steps above: the **Open Anyway** button is in
**System Settings → Privacy & Security** on these versions too.

<details>
<summary><b>Another way: allow it from Terminal (any macOS version)</b></summary>

If you're comfortable with Terminal, this one command clears the "downloaded from the internet" flag on Clipass
only. Do this only for a Clipass you downloaded from this page.

```sh
xattr -dr com.apple.quarantine /Applications/Clipass.app
```

Then open Clipass normally.

</details>

Apple's own guide to these steps: [Safely open apps on your Mac](https://support.apple.com/en-us/102445).

**You're in.** Clipass shows its icon in the menu bar at the top right of your screen. Press **`⌘ ⇧ V`** in any app
to open it. Copy something, and it appears in the list.

## 📋 Step 5: Allow pasting

Clipass pastes into the app you were using by pressing `⌘ V` for you. macOS asks your permission for that the
first time.

1. Copy something, press **`⌘ ⇧ V`**, pick an item and press **`Enter`**.
2. If macOS asks you to give Clipass access, click **Open System Settings**. You can also go there yourself:
   **System Settings → Privacy & Security → Device Control and Data Access**. On older macOS versions this list
   is called **Accessibility**.
3. Turn on the switch next to **Clipass**. Confirm with Touch ID or your password.
   If Clipass isn't in the list, click **+** at the bottom, choose **Clipass** in Applications, and turn it on.

   <img src="assets/install/05-device-control.png" width="420" alt="System Settings, Device Control and Data Access: the switch next to Clipass is on and highlighted. The other apps in the list are blurred.">

4. If macOS asks whether Clipass may control **System Events**, click **Allow** (or **OK**).
5. Try the paste again.

Without this permission, Clipass still saves your history, and `⌘ C` in Clipass copies an item so you can paste it
yourself.

## 🧩 Step 6: Add the Chrome extension

*Optional. Needed only if you want Clipass to fill and save passwords in Chrome.*

The extension comes inside the Clipass app, and Clipass puts a copy in its folder every time it starts. You add it
to Chrome once, as a developer extension. A Chrome Web Store version is planned.

1. In Clipass, open **Settings** (the gear icon) and scroll to **Browser Extension**. Click **Show folder**.
   Finder opens a folder named **Chrome Extension**. Leave that window open.

   <img src="assets/install/06-settings-extension.png" width="760" alt="Clipass Settings, Browser Extension: Not connected yet, ready for Chrome. The Show folder button is highlighted. Below are the three steps and the folder path.">

2. In Chrome, type **`chrome://extensions`** in the address bar and press `Return`.
3. Turn on **Developer mode** (the switch at the top right).
4. Click **Load unpacked**, choose the **Chrome Extension** folder from step 1, and click **Select**.

   <img src="assets/install/07-chrome-extensions.png" width="700" alt="Chrome's Extensions page with Developer mode switched on and the Load unpacked button, both highlighted. Below, the Clipass 1.3.0 extension card.">


   > Tip: in the file picker, press **`⌘ ⇧ G`**, paste
   > `~/Library/Application Support/Clipass/Chrome Extension` and press `Return`.

5. Click the puzzle-piece icon in Chrome's toolbar and **pin Clipass**, so its icon stays visible.
6. Click the Clipass icon. If it shows your logins or says **Clipass is locked**, it's connected.

> [!IMPORTANT]
> Keep the **Chrome Extension** folder where it is. Chrome loads the extension from it every time. If you delete or
> move it, Chrome turns the extension off.

The extension works only while the Clipass app is running on your Mac, and it keeps no passwords in Chrome.

## 🔑 Step 7: Set up the password vault

*Optional. The clipboard history works without it.*

1. In Clipass, open the **Passwords** tab.

   <img src="assets/install/08-vault-setup.png" width="640" alt="Clipass's Passwords tab, first visit: Set up your password vault, with fields for the master password, an option to unlock with Touch ID or a PIN, and the Create vault button.">

2. Choose a **master password** (at least 8 characters) and type it twice. Use one you'll remember: Clipass can't
   see or reset it.
3. Leave **Unlock with Touch ID or my Clipass PIN on this Mac** on if you want quick unlocks, and click
   **Create vault**.
4. **Save your recovery key.** It's shown only once. Click **Save as file…**, print it or write it down, and keep it
   away from this Mac. Then delete the file. Tick **I've saved my recovery key** and click **Continue**.
5. To unlock with a PIN instead of Touch ID, or on a Mac without Touch ID, set one in
   **Settings → Locked Items → Set PIN**.

**Bring your passwords over (optional).** Export a CSV from RoboForm, Chrome or your current password manager,
then click **Import** in the Passwords tab and choose the file. Clipass shows what it found before it imports
anything. Afterwards, **delete the CSV file and empty the Trash**: it holds your passwords as plain text.

## 🔄 Updating

1. Download the new DMG from the [latest release](https://github.com/oyegohar/clipass/releases/latest).
2. Quit Clipass: click its menu bar icon and choose **Quit Clipass**.
3. Open the new DMG and drag Clipass onto Applications. Click **Replace** when asked.
4. Open Clipass and allow it again as in [Step 4](#-step-4-open-it-the-first-time). macOS treats each new version
   as a new app.
5. Using the extension? Open `chrome://extensions` and click the reload arrow on the Clipass card.

Your history, settings and vault stay in `~/Library/Application Support/Clipass` and aren't touched by an update.

After an update you may need to:

- **Turn on pasting again.** If `Enter` stops pasting, see [Paste stopped working](#paste-stopped-working).
- **Allow Keychain access.** If macOS asks whether Clipass may use **Clipass Safe Storage** in your keychain, enter
  your Mac login password and click **Always Allow**. That's where Touch ID unlock keeps your vault key.
- **Enter your master password once.** If Touch ID can't unlock the vault after an update, Clipass asks for your
  master password one time and then Touch ID works again.

### Coming from Tuckbox

Clipass is the new name of Tuckbox, from version 1.3.0. Your history, settings, vault and locked notes come with
you.

1. Quit Tuckbox: click its menu bar icon and choose **Quit Tuckbox**.
2. Install Clipass as in [Steps 2 to 4](#-step-2-download-clipass).
3. Open Clipass. On its first start it moves your data from `~/Library/Application Support/Tuckbox` to
   `~/Library/Application Support/Clipass`, and leaves a link named **Tuckbox** that points to the new folder.
   Chrome keeps finding the extension through that link, so **don't delete it** unless you add the extension again
   (below).
4. **Delete Tuckbox:** drag **Tuckbox** from Applications to the Trash. Don't keep both apps.
5. **Turn on pasting for Clipass** as in [Step 5](#-step-5-allow-pasting). You can remove Tuckbox from that list.
6. **Unlock with your master password once.** Touch ID and your PIN work again after that. If macOS asks whether
   Clipass may use **Clipass Safe Storage** in your keychain, click **Always Allow**.
7. **Extension:** open `chrome://extensions` and click the reload arrow on the Tuckbox card. It turns into
   Clipass 1.3.0.

To tidy up later (optional): in Chrome, **Remove** the extension and add it again from the Clipass folder
([Step 6](#-step-6-add-the-chrome-extension)). Then you can delete the **Tuckbox** link in Application Support, and
the **Tuckbox Safe Storage** item in Keychain Access.

### Hearing about new versions

Clipass doesn't go online to check for updates. To hear about new versions, click **Watch → Custom → Releases** on
[this repository](https://github.com/oyegohar/clipass). In Clipass, **Settings → Updates** shows your version, and
**See releases** opens this repository's list of versions.

## 🧹 Uninstalling

1. Quit Clipass from its menu bar icon.
2. Drag **Clipass** from Applications to the Trash.
3. In Chrome, open `chrome://extensions` and click **Remove** on Clipass.

That leaves your data in place, in case you reinstall. To delete it too:

> [!WARNING]
> This permanently deletes your clipboard history **and your password vault**. Export or copy anything you need
> first.

4. In Finder, choose **Go → Go to Folder…**, paste `~/Library/Application Support/` and press `Return`.
5. Move the **Clipass** folder to the Trash, and empty the Trash. If you used Tuckbox before, move the **Tuckbox**
   link there too.
6. Optional: open **Keychain Access**, search for **Clipass Safe Storage** and delete it (and **Tuckbox Safe
   Storage**, if it's there).

## 🔧 Troubleshooting

### "Open Anyway" isn't in Privacy & Security

The button appears only after you've tried to open Clipass, and only for about an hour. Double-click Clipass in
Applications, click **Done**, and look again. Make sure you're opening the copy in **Applications**, not the one on
the disk image.

### macOS says Clipass "is damaged and can't be opened"

First [check the SHA-256](#-step-2-download-clipass). If it doesn't match, download the DMG again. If it matches,
the download is intact and macOS is blocking it because of the internet flag: use the
[Terminal command in Step 4](#-step-4-open-it-the-first-time), then open Clipass.

### `⌘ ⇧ V` doesn't open Clipass

Another app may already use that shortcut. Click the Clipass icon in the menu bar, choose **Settings...**, and pick
another shortcut under **Keyboard Shortcuts**. Also check that the menu bar shows **✓ Monitoring Active**.

### Paste stopped working

macOS ties this permission to one exact copy of an app, so it can stop working after an update.

1. Open **System Settings → Privacy & Security → Device Control and Data Access** (called **Accessibility** on
   older macOS versions).
2. Select **Clipass** and click **−** to remove it.
3. Click **+**, choose **Clipass** in Applications, and turn its switch on.
4. Quit Clipass and open it again.

### Nothing new appears in the history

- Click the Clipass menu bar icon. If it says **✓ Private Mode On**, click it to turn Private Mode off.
- If it says **Monitoring Paused**, click it to turn monitoring back on.
- If **Block sensitive items** is on in Settings, things that look like passwords, API keys or tokens aren't saved.

### The extension says "Clipass isn't running" or "isn't connected yet"

1. Make sure Clipass is open (its icon is in the menu bar).
2. Quit Clipass and open it again. On start it registers itself with Chrome.
3. In `chrome://extensions`, click the reload arrow on the Clipass card, then reload the web page.

### The extension doesn't offer to fill on a site

- Unlock Clipass first: click the extension icon and follow the unlock prompt on your Mac.
- If you once clicked **Never for this site**, unlock the vault, open **Settings → Password Vault** and click
  **Clear** next to **Never-save sites**.
- Some sites build their sign-in form in an unusual way. Open the extension popup and use **Fill on this page**.

### Still stuck?

[Open an issue](https://github.com/oyegohar/clipass/issues/new/choose) with your macOS version, your Mac's chip,
the Clipass version and what you see. Never include passwords, notes or anything from your vault.
