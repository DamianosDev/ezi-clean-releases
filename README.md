# Ezi Clean

A macOS app that finds what AI coding agents, builds and tests leave on your Mac, explains each item, and cleans only what you confirm.

**[Download the latest version](https://github.com/DamianosDev/ezi-clean-releases/releases/latest)**

![The Clean up page after a scan, with a ring chart, the first mate and one large button](images/clean-up.jpg)

The pictures show invented sample data.

## What It Does

- **Clean up:** finds leftovers of AI agents, builds, tests and shared caches. Low-risk items that nothing uses are ticked for you; everything else is your choice.
- **Apps:** uninstalls apps with their data, and finds data of apps that are gone.
- **Running now:** quits apps and stops forgotten dev servers.
- **Startup items and large files:** switches background items and finds files over 300 MB, including exact copies.
- **First mate:** one of eight animals shows what the app is doing. There are five themes.

![The first mate searches the ship's hold while a scan reads sizes](images/scan.jpg)

## Safety

- A scan only reads. Nothing is removed before you confirm the list.
- Every item is checked again right before it is cleaned. Anything in use, uncommitted or unpushed is kept.
- Memory, settings, credentials and skills of AI agents are never offered.
- When a check fails, the item is kept.

Caches and builds are deleted for good, because your tools make them again. The app shows what is deleted and what goes to the Trash before you confirm.

## Privacy

The app sends nothing by itself. If you ask it to explain unknown folders, it uses the `claude` command on your Mac and sends their paths, names, sizes, ages and file types, never file contents. You can turn this off in Settings.

## Install

Requires a Mac with Apple silicon and macOS 13 or later.

1. Download the `.zip` file from the [latest release](https://github.com/DamianosDev/ezi-clean-releases/releases/latest) and open it.
2. Move **Ezi Clean** to the Applications folder.
3. Open the app. macOS asks once whether to open an app from the internet.

The app is signed with a Developer ID and notarized by Apple. **Full Disk Access** is optional and only needed to put items back from the Trash.

To check the download, compare it with the `.sha256` file of the release:

```sh
shasum -a 256 -c Ezi-Clean-*.zip.sha256
```

To remove the app, delete it and the folder `~/Library/Application Support/ezi-clean`.

## Help

Report a problem under [Issues](https://github.com/DamianosDev/ezi-clean-releases/issues). Remove private paths and names from screenshots first.

This repository holds the downloads. The source code is not public.
