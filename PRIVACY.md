# QPaste Privacy Policy

**Effective date:** December 19, 2026
**Last updated:** December 19, 2026

## 1. Introduction

This Privacy Policy explains how the QPaste app ("QPaste" or "the app") handles information when you use it. QPaste is a free, open source clipboard queue for Windows, published by the QPaste Project ("we" or "us").

This policy applies to QPaste for Windows, version 1.2.0 and later, including the installed and portable versions.

## 2. Summary

- QPaste works entirely on your own PC. It does not send your information to us or to anyone else.
- QPaste has no accounts, advertising, analytics or telemetry.
- Text you copy while Queue Mode is on is held in memory only. QPaste does not save it to a file. Queue Mode is on each time QPaste starts.
- Text you type in Quick Notepad, and your settings, are saved automatically in a file on your PC. This file is not encrypted.

## 3. Information QPaste Accesses and Saves

### 3.1 Clipboard text

QPaste reads the text on the Windows clipboard each time the clipboard changes. It does not read images or files.

- **When Queue Mode is on**, QPaste adds the text to the queue so that you can paste it later in the order you copied it. Queue Mode is on each time QPaste starts. If QPaste is set to start with Windows, it begins queueing copied text when you sign in.
- **When Queue Mode is off**, QPaste discards the text immediately and does not add it to the queue.

### 3.2 Passwords and other sensitive text

QPaste does not check what kind of text you copy. If you copy a password or other sensitive text while Queue Mode is on:

- It is added to the queue in your PC's memory, like any other text. QPaste does not save it to a file or send it anywhere.
- It leaves the queue when you paste it, delete it or clear the queue, or when QPaste closes.
- If you copied it from a password manager that clears the clipboard after a short time, the copy in the QPaste queue is not cleared with it.
- Some password managers mark copied text as private so that Windows does not keep it in clipboard history. QPaste does not recognize or pass on these markers. If you have turned on Windows clipboard history or sync, Windows may keep the text when you paste it from the queue.

To keep a password out of the queue, turn Queue Mode off before you copy it.

### 3.3 Keyboard input

QPaste detects key presses across Windows so that its keyboard shortcuts work in any app, and so that it can paste the next queued item when you press Ctrl+V. It checks each key press in memory to see whether it matches a shortcut. It does not keep a history of what you type in other apps, save it or send it anywhere.

### 3.4 Quick Notepad text

QPaste automatically saves the text in Quick Notepad shortly after you type or change it, and again when you close the notepad.

### 3.5 Settings

QPaste saves your preferences when you change them. These include your keyboard shortcuts, auto-clear options, and the notepad's size, position and font size.

## 4. How QPaste Uses Information

QPaste uses information only to provide its features:

| Information | Why QPaste uses it |
|---|---|
| Clipboard text | To queue the text you copy and paste it in order |
| Keyboard input | To respond to your shortcuts and to Ctrl+V |
| Quick Notepad text | To keep your notes for the next time you open the notepad |
| Settings | To remember your preferences |

QPaste does not use this information for any other purpose.

## 5. Storage and Retention

| Information | Where it is kept | How long it is kept |
|---|---|---|
| Queued clipboard text (up to 25 items) | In memory only | Until you paste it, delete it or clear the queue; until the Auto-Clear Timer clears it, if you have turned that on; until newer items replace it when the queue is full; or until QPaste closes |
| The last item queued or pasted, used to detect duplicate copies | In memory only | Until another item replaces it or QPaste closes |
| Quick Notepad text | `%APPDATA%\QPaste\config.json` | Until you delete it |
| Settings | `%APPDATA%\QPaste\config.json` | Until you change or delete them |
| Start with Windows entry (contains only the location of the app). The installer adds it unless you clear that option during setup. The portable version adds it only if you turn it on. | Windows registry, for your user account | Until you turn off **Start with Windows** in the tray menu. Uninstalling also removes it if the installer added it. |

When you paste a queued item, QPaste places it on the Windows clipboard. It is then handled by Windows like any other copied text, including by clipboard history and sync if you have turned them on. QPaste does not control those features.

## 6. Sharing and Transmission

QPaste does not transmit, sell or share your information. The app has no features that connect to the internet, and we have no access to your clipboard, notes or settings.

## 7. Security

QPaste does not write the queue to a file, and it does not create log files. While items are in the queue, they can be seen in the Queue Inspector window.

Quick Notepad text and settings are saved as plain, unencrypted text in your Windows user profile. Anyone using your Windows account, an administrator of the PC, and other programs running under your account may be able to read this file. **Do not store passwords, financial details, health information or other sensitive information in Quick Notepad.** For passwords, use a password manager instead.

## 8. Your Choices and Controls

You can control your information at any time:

- **Keep text out of the queue:** turn Queue Mode off before you copy it. The default shortcut is F4.
- **Remove one queued item:** right-click the tray icon, choose **Open Queue Inspector**, select the item and choose **Delete**.
- **Clear the whole queue:** press Shift+F4 (default), or choose **Clear All** in the Queue Inspector.
- **Clear the queue automatically:** in the Queue Inspector, choose the **Settings** tab and turn on **Auto-clear queue after**. It is off by default.
- **Delete your notes:** delete the text in Quick Notepad. The saved copy is updated automatically. Until you exit QPaste, Ctrl+Z may still bring the deleted text back.
- **Stop QPaste from starting with Windows:** turn off **Start with Windows** in the tray menu.

Turning Queue Mode off does not remove items already in the queue. Clearing the queue does not clear the Windows clipboard, and QPaste still remembers the last item queued or pasted until another item replaces it. To remove everything QPaste holds in memory, right-click the tray icon and choose **Exit**.

### Deleting all saved data

Uninstalling QPaste, or deleting the portable version, does not delete your saved notes and settings. Both versions keep them in the same folder. To remove them (if you have already uninstalled QPaste, start at step 3):

1. If **Start with Windows** is turned on in the tray menu, turn it off.
2. Right-click the QPaste tray icon and choose **Exit**. If QPaste is still running, it can save the file again.
3. Press Windows+R, enter `%APPDATA%` and press Enter.
4. Delete the `QPaste` folder.

QPaste does not send us this information, so we cannot access, recover or delete it for you. If your PC is backed up, or your employer or school syncs your Windows profile, copies may also exist there.

## 9. Third-Party Services

Websites and services outside the app, such as GitHub, the Windows Package Manager and Ko-fi, have their own privacy policies. Those policies apply when you use them to download QPaste, report an issue or make a donation. If you open an issue or make a donation, we can see the information you choose to share there.

## 10. Children's Privacy

QPaste is a general-purpose tool and is not directed at children. We do not collect personal information from anyone, including children, through the app.

## 11. Changes to This Policy

We may update this policy when QPaste changes. The latest version will be available on this page, with a new "Last updated" date. If a future version of QPaste handles information differently, we will update this policy when that version is released. Earlier versions of this policy can be seen in the file's history on GitHub.

## 12. Contact

If you have a question about this policy, please open an issue at <https://github.com/chinthanasathyajithcs/qpaste/issues>. Issues are public, so please do not include personal or sensitive information.
