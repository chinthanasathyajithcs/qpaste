<div align="center">

<img src="docs/readme/logo.svg" alt="QPaste logo" width="80">

# QPaste: a clipboard queue for Windows

Copy several things in a row with <kbd>Ctrl+C</kbd>. Each <kbd>Ctrl+V</kbd> then pastes the oldest one still waiting.

<a href="https://github.com/chinthanasathyajithcs/qpaste/releases/latest"><img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-a5d8ff?style=flat&amp;labelColor=30353d&amp;color=a5d8ff&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0iI2ZmZmZmZiI%2BPHBhdGggZD0iTTEgMWg2LjV2Ni41MDBIMXpNOC41MDAgMUgxNXY2LjUwMEg4LjUwMHpNMSA4LjUwMGg2LjUwMFYxNUgxek04LjUwMCA4LjUwMEgxNVYxNUg4LjUwMHoiLz48L3N2Zz4%3D" alt="Platform: Windows 10 and 11" width="248"></a>
<a href="https://www.python.org/"><img src="https://img.shields.io/badge/python-3.11%2B-bac8ff?style=flat&amp;labelColor=30353d&amp;color=bac8ff&amp;logo=python&amp;logoColor=ffffff" alt="Python 3.11 or newer" width="153"></a>
<a href="https://github.com/chinthanasathyajithcs/qpaste/releases/latest"><img src="https://img.shields.io/github/v/release/chinthanasathyajithcs/qpaste?style=flat&amp;labelColor=30353d&amp;color=fcc2d7&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0iI2ZmZmZmZiI%2BPHBhdGggZD0iTTIgMmg2bDYgNi02IDYtNi02eiIvPjxjaXJjbGUgY3g9IjUiIGN5PSI1IiByPSIxLjIiIGZpbGw9IiMzMDM1M2QiLz48L3N2Zz4%3D&amp;label=release" alt="Latest release" width="155"></a>
<br>
<a href="https://github.com/chinthanasathyajithcs/qpaste/releases"><img src="https://img.shields.io/github/downloads/chinthanasathyajithcs/qpaste/total?style=flat&amp;labelColor=30353d&amp;color=96f2d7&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0iI2ZmZmZmZiI%2BPHBhdGggZD0iTTcgMWgydjdoM2wtNCA0LTQtNGgzek0yIDEzaDEydjJIMnoiLz48L3N2Zz4%3D&amp;label=downloads" alt="Total downloads" width="164"></a>
<a href="src/tests"><img src="https://img.shields.io/badge/tests-336%20passed-b2f2bb?style=flat&amp;labelColor=30353d&amp;color=b2f2bb&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0iI2ZmZmZmZiI%2BPHBhdGggZD0iTTIgOC41MDBsNCA0IDgtOSIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmZmZmIiBzdHJva2Utd2lkdGg9IjIuNjAwIiBzdHJva2UtbGluZWNhcD0icm91bmQiIHN0cm9rZS1saW5lam9pbj0icm91bmQiLz48L3N2Zz4%3D" alt="Tests: 336 passed" width="178"></a>
<a href="LICENSE"><img src="https://img.shields.io/github/license/chinthanasathyajithcs/qpaste?style=flat&amp;labelColor=30353d&amp;color=d0bfff&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0iI2ZmZmZmZiI%2BPHBhdGggZD0iTTggMWw2IDJ2NWMwIDQtMyA2LTYgNy0zLTEtNi0zLTYtN1YzeiIvPjwvc3ZnPg%3D%3D&amp;label=license" alt="MIT license" width="133"></a>

[**Download**](https://github.com/chinthanasathyajithcs/qpaste/releases/latest) &nbsp;·&nbsp; [**What's New**](https://github.com/chinthanasathyajithcs/qpaste/releases/latest) &nbsp;·&nbsp; [**Report a Bug**](https://github.com/chinthanasathyajithcs/qpaste/issues) &nbsp;·&nbsp; [**Support**](https://ko-fi.com/chinthanasathyajith)

Now on winget: `winget install qpaste` &nbsp;·&nbsp; [Checked by Microsoft](https://github.com/microsoft/winget-pkgs/tree/master/manifests/c/ChinthanaSathyajith/QPaste)

</div>

<p>
<picture>
  <source media="(max-width: 600px), (min-width: 768px) and (max-width: 900px)" srcset="docs/readme/score-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/score-dark.svg">
  <img src="docs/readme/score-light.svg" alt="Two rows of keys: an email above, a form below. Without QPaste you press C, V, C, V, C, V and switch windows five times. With QPaste you press C, C, C, then V, V, V and switch once. Copy continuously. Paste sequentially." width="100%">
</picture>
</p>

Free and open source, for Windows 10 and 11. No account needed, and it works offline. There is more on the [product page](https://chinthanasathyajith.dev/products/qpaste).

## How it works

Say an email has a name, an address and an order number, and you need all three in a form. The Windows clipboard keeps only your last copy, so you copy, switch, paste, switch back, and start again. Three values take five window switches.

With QPaste you copy all three, switch once, and paste all three. They come out in the order you copied them.

<img src="docs/readme/counter.svg" alt="The QPaste counter: a small dark box with the number of items waiting" width="70" height="50" align="right">

This counter is most of what you will see. It appears for a moment in the corner of the screen, at about this size, each time you copy or paste. It goes up as you copy and down as you paste, and it never takes focus from the window you are working in.

- Queue Mode is on when QPaste starts. <kbd>F4</kbd> turns it off and on.
- When the queue is empty, or Queue Mode is off, <kbd>Ctrl+V</kbd> is a normal paste.

### The one-minute tour

https://github.com/user-attachments/assets/17b08c0d-9150-4a40-9a42-fcbbfdd1282c

## The two windows

<img src="docs/readme/queue-inspector.svg" alt="Drawing of the Queue Inspector, listing Sarah Mitchell, sarah@northwind.co and Order #48213, with Delete, Clear All and Close buttons" width="412"> <img src="docs/readme/quick-notepad.svg" alt="Drawing of Quick Notepad, a small dark window with a short list of notes" width="412">

**Queue Inspector** shows what is waiting. Delete one item or clear them all. Open it from the QPaste icon in the system tray.

**Quick Notepad** floats over any window. Press <kbd>F3</kbd> to show or hide it. It saves as you type.

<sub>These are drawings of the app, not screenshots.</sub>

## Shortcuts

| Keys | What they do |
|---|---|
| <kbd>Ctrl+C</kbd> | Copy, and add the text to the queue |
| <kbd>Ctrl+V</kbd> | Paste the oldest item waiting |
| <kbd>F4</kbd> | Turn Queue Mode off or on |
| <kbd>Shift+F4</kbd> | Clear the queue |
| <kbd>F3</kbd> | Show or hide Quick Notepad |

To change the last three, open the Queue Inspector, go to **Settings** and click **Record**. Shortcuts work on any keyboard layout.

## Good to know

- **Text only, up to 25 items.** If you copy a 26th, the oldest one is dropped. The queue is kept in memory, so it is empty again after you close QPaste.
- **Screenshots need <kbd>F4</kbd> first.** While items are waiting, pasting a screenshot pastes the next queued text instead, and the screenshot is lost from the clipboard. Turn Queue Mode off before you paste an image. This is a known problem, tracked in [issue #11](https://github.com/chinthanasathyajithcs/qpaste/issues/11).
- **Passwords join the queue too.** Anything you copy as text while Queue Mode is on is queued. Turn it off first if you would rather it wasn't.

## Privacy

QPaste has no account, no telemetry and no network access. Queued text is never written to a file. Quick Notepad text and your settings are saved on your PC without encryption, so keep passwords out of the notepad. The [privacy policy](PRIVACY.md) covers the details.

## Install

### With winget

```powershell
winget install qpaste
```

Then open QPaste from the Start menu. After that it starts with Windows.

[winget](https://learn.microsoft.com/windows/package-manager/winget/) is Microsoft's package manager, and it comes with Windows 11 and recent versions of Windows 10. Microsoft checks each version for malware before listing it. You can read [QPaste's listing](https://github.com/microsoft/winget-pkgs/tree/master/manifests/c/ChinthanaSathyajith/QPaste) yourself.

### Or download it

Both versions are on the [latest release](https://github.com/chinthanasathyajithcs/qpaste/releases/latest) page and run on Windows 10 and 11.

- **Installer (recommended):** the file that starts with `QPaste_Setup`. It adds a Start menu entry and an uninstaller, and starts QPaste with Windows unless you untick that option.
- **Portable:** [`QPaste.exe`](https://github.com/chinthanasathyajithcs/qpaste/releases/latest/download/QPaste.exe), a single file with nothing to install.

## Build from source

You need Windows 10 or 11 and Python 3.11 or newer.

```powershell
git clone https://github.com/chinthanasathyajithcs/qpaste.git
cd qpaste
python -m venv src\.venv
.\src\.venv\Scripts\Activate.ps1
pip install -r src\requirements.txt

python src\main.py     # run the app
python -m pytest       # run the tests
```

To package it, install PyInstaller and Inno Setup 6. The first command writes `dist\QPaste.exe`, the second writes the installer to `installer\Output`.

```powershell
python -m PyInstaller qpaste.spec
ISCC.exe installer\qpaste_setup.iss
```

The queue and keyboard handling are in `src/core`, the windows in `src/ui` and the tests in `src/tests`.

## Contributing

Bug reports and pull requests are welcome. The [open issues](https://github.com/chinthanasathyajithcs/qpaste/issues) are a good place to start. If you use a non-US keyboard layout, reports on how QPaste behaves with it are especially helpful.

## Support and license

QPaste is free. If it saves you time, you can [buy me a coffee on Ko-fi](https://ko-fi.com/chinthanasathyajith).

Released under the [MIT license](LICENSE).
