# Ezi Clean

A macOS app that finds what AI coding agents, builds and tests leave on your Mac, explains each item, and cleans only what you confirm.

**[Download the latest version for macOS](https://github.com/DamianosDev/ezi-clean-releases/releases/latest)**

For Windows and Linux there is a [preview](https://github.com/DamianosDev/ezi-clean-releases/releases/tag/v0.4.0-preview.1). Its page says how to install it and what was not tried yet.

![The Clean up page after a scan, with a ring chart, the first mate and one large button](images/clean-up.jpg)

The pictures show invented sample data.

## What It Does

- **Clean up:** finds leftovers of AI agents, builds, tests and shared caches. Low-risk items that nothing uses are ticked for you; everything else is your choice.
- **Apps:** uninstalls apps with their data, and finds data of apps that are gone.
- **Running now:** quits apps and stops forgotten dev servers.
- **Startup items and large files:** switches background items and finds files over 300 MB, including exact copies.
- **Keys and backups:** shows where keys, password files and backups lie and which ones are at risk. It never opens or deletes them.
- **Advice for your agents:** instructions to copy, so that AI agents leave less behind.
- **Folders to skip:** choose folders that are never scanned, listed or cleaned.
- **Ask AI:** a conversation about your disk with Claude or Codex through your subscription, a local model in Ollama, or your own API key for Anthropic, OpenAI, Gemini or OpenRouter. Write once what every AI should respect, for example the language of its answers.
- **Updates:** tells you about a new version and installs it when you ask.
- **First mate:** one of eight animals shows what the app is doing. There are five themes.

![The first mate searches the ship's hold while a scan reads sizes](images/scan.jpg)

## Safety

- A scan only reads. Nothing is removed before you confirm the list.
- Every item is checked again right before it is cleaned. Anything in use, uncommitted or unpushed is kept.
- Memory, settings, credentials and skills of AI agents are never offered.
- When a check fails, the item is kept.

Caches and builds are deleted for good, because your tools make them again. The app shows what is deleted and what goes to the Trash before you confirm.

## Privacy

- Once a day the app asks GitHub which version is the newest. It sends nothing about you or your files, and you can turn it off in Settings.
- An AI is asked only when you ask it. You choose what it may know: sizes from the scan, names and paths of unknown folders, or nothing. The app shows the exact text first. File contents are never sent.
- With a model in Ollama, nothing leaves your Mac.
- API keys are kept in the macOS Keychain.
- The AI has no tools. It cannot select or delete anything.

## Install on a Mac

Requires a Mac with Apple silicon and macOS 13 or later.

1. Download the `.zip` file from the [latest release](https://github.com/DamianosDev/ezi-clean-releases/releases/latest) and open it.
2. Move **Ezi Clean** to the Applications folder.
3. Open the app. macOS asks once whether to open an app from the internet.

The app is signed with a Developer ID and notarized by Apple. **Full Disk Access** is optional and only needed to put items back from the Trash.

Version 0.1.1 cannot update itself. Download the newest version once, and later ones install from the app.

To check the download, compare it with the `.sha256` file of the release:

```sh
shasum -a 256 -c Ezi-Clean-*.zip.sha256
```

To remove the app, delete it and the folder `~/Library/Application Support/ezi-clean`.

## Help

Report a problem under [Issues](https://github.com/DamianosDev/ezi-clean-releases/issues). Remove private paths and names from screenshots first.

This repository holds the downloads. The source code is not public.
