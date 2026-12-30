# Ezi Clean

An app for macOS, Windows and Linux that finds what AI coding agents, builds and tests leave on your computer, explains each item, and cleans only what you confirm.

**[Download the latest version](https://github.com/DamianosDev/ezi-clean-releases/releases/latest)**

![The Clean up page after a scan, with a ring chart, the first mate and one large button](images/clean-up.jpg)

The pictures show invented sample data.

Version 0.8.1 is out for the Mac. Its Windows and Linux versions follow; until then, use [0.7.3](https://github.com/DamianosDev/ezi-clean-releases/releases/tag/v0.7.3) there.

## What It Does

- **Clean up:** finds leftovers of AI agents, builds and tests, caches of tools, browsers and apps, AI models, older versions of tools, device backups and more. Low-risk items that nothing uses are ticked for you; everything else is your choice.
- **Apps:** uninstalls apps with their data, and finds data of apps that are gone.
- **Command-line tools (Mac, new in 0.8.0):** lists what package managers installed and each version of Node, Python and other languages, says what needs each tool, and shows the command that uninstalls it.
- **Running now:** quits apps and stops forgotten dev servers.
- **App monitor:** shows for an app that you choose where it connects, what starts it by itself and what its program can do. **Block internet** cuts that app off while the others stay online.
- **Isolation (Mac):** closes a suspicious app and starts it again where it cannot read your files or passwords, and shows what it sends.
- **Startup items and large files:** switches background items and finds files over 300 MB, including exact copies.
- **Keys and backups:** shows where keys, password files and backups lie and which ones are at risk. It never opens or deletes them.
- **Advice for your agents:** instructions to copy, so that AI agents leave less behind.
- **Folders to skip:** choose folders that are never scanned, listed or cleaned.
- **Ask AI:** a conversation about your disk with Claude or Codex through your subscription, a local model in Ollama, or your own API key for Anthropic, OpenAI, Gemini or OpenRouter. Write once what every AI should respect, for example the language of its answers.
- **Updates:** tells you about a new version and installs it when you ask.
- **First mate:** one of eight animals shows what the app is doing. There are five themes.
- **Adventure film:** a cleanup of 10 GB or more becomes a battle in 3D that shows what is really cleaned. Choose 3D, simple or off in Settings.
- **Trash:** lists what went there by cleanup, and puts one item or a whole cleanup back.

![The first mate searches the ship's hold while a scan reads sizes](images/scan.jpg)

## Safety

- A scan only reads. Nothing is removed before you confirm the list.
- Every item is checked again right before it is cleaned. Anything in use is kept.
- Uncommitted or unpushed work is kept too, unless you choose **Clean anyway** for that item. It then goes to the Trash, so you can put it back.
- Memory, settings, credentials and skills of AI agents are never offered.
- When a check finds something new, the item is kept.

Caches and builds are deleted for good, because your tools make them again. To be able to put them back, turn on **Move everything to the Trash first** in Settings. The app shows what is deleted and what goes to the Trash before you confirm.

## Privacy

- Once a day the app asks GitHub which version is the newest. It sends nothing about you or your files, and you can turn it off in Settings.
- An AI is asked only when you ask it. You choose what it may know: sizes from the scan, names and paths of unknown folders, or nothing. The app shows the exact text first. The contents of your files are never sent.
- With a model in Ollama, nothing leaves your computer.
- API keys are kept in the Keychain of macOS, the Credential Manager of Windows or the keyring of Linux.
- The AI cannot select, change or delete anything. Only when you ask it about a program that you examined with Ghidra, it can look up parts of the code of that program, which then go to the AI you chose.
- The App monitor writes only about apps that you choose, keeps the log on your computer and deletes it after 7 days. Requests are decrypted only for an app that you isolate, and stay in memory.

## Install on a Mac

Requires a Mac with Apple silicon and macOS 13 or later.

1. Download the `.zip` file from the [latest release](https://github.com/DamianosDev/ezi-clean-releases/releases/latest) and open it.
2. Move **Ezi Clean** to the Applications folder.
3. Open the app. macOS asks once whether to open an app from the internet.

The app is signed with a Developer ID and notarized by Apple. **Full Disk Access** is optional and only needed to move data of sandboxed apps, which macOS protects, and to put items back from the Trash.

Version 0.1.1 cannot update itself. Download the newest version once, and later ones install from the app.

To remove the app, choose **End all blocks** in the App monitor if you blocked an app, then delete it and the folder `~/Library/Application Support/ezi-clean`.

## Install on Windows

For 64-bit Windows 11. Windows 10 should work but was not tried.

1. Download the file that ends in `windows-x64-setup.exe` from the [latest release](https://github.com/DamianosDev/ezi-clean-releases/releases/latest) and open it.
2. The installer has no Windows certificate, so Windows may show **Windows protected your PC**. Choose **More info**, then **Run anyway**. To be sure first, check the download as described below.

It installs for your account only and downloads WebView2 from Microsoft when that is missing. If you blocked an app, choose **End all blocks** in the App monitor before you uninstall, because the rules of Windows Firewall stay. Uninstalling leaves settings and history in `%LOCALAPPDATA%\ezi-clean`.

## Install on Linux

For 64-bit x86 with glibc 2.35 or newer, such as Ubuntu 22.04 or Debian 12. Choose one from the [latest release](https://github.com/DamianosDev/ezi-clean-releases/releases/latest):

- **AppImage:** make it executable with `chmod +x Ezi-Clean-*.AppImage`, then open it. It updates itself.
- **Debian package:** `sudo apt install ./Ezi-Clean-*.deb`. For an update, install the new package.

**Block internet** needs AppArmor for apps from a package or an AppImage, as in Ubuntu and Debian. Elsewhere, such as in Fedora, it works for Flatpak apps only. If you blocked an app, choose **End all blocks** before you remove Ezi Clean.

The App monitor page, the tray icon, notifications and saved API keys were not tried on a real Linux desktop yet.

## Check the Download

Compare it with the `.sha256` file next to it in the release:

- **Mac:** `shasum -a 256 -c Ezi-Clean-*.sha256`
- **Windows**, in PowerShell: `Get-FileHash .\Ezi-Clean-*-setup.exe`
- **Linux:** `sha256sum -c Ezi-Clean-*.sha256`

## Help

Report a problem under [Issues](https://github.com/DamianosDev/ezi-clean-releases/issues). Remove private paths and names from screenshots first.

This repository holds the downloads. The source code is not public.
