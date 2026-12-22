# RepoVault

RepoVault keeps the GitHub repos you star, fork and own in one place, with notes, tags, collections and AI search.

This repo holds RepoVault's releases. To install it on Windows, open the [latest release](https://github.com/seanrobertwright/repovault-releases/releases/latest) and download `RepoVault_X.Y.Z_x64-setup.exe`, where `X.Y.Z` is the version.

## What you need

- Windows 10 or 11, 64-bit.
- WebView2. Windows 11 has it. If it's missing, the installer sets it up, which needs the internet.

The installer installs RepoVault for your Windows account only, without an admin prompt. After that, RepoVault offers each new version itself, and installs it when you choose **Update and restart**.

## Windows will warn you about the installer

The installer, the app and the uninstaller have no Windows code signature, so Windows doesn't know who made them. Before you install, expect one of the following.

### "Windows protected your PC"

Microsoft Defender SmartScreen shows this for programs it hasn't seen often.

1. Check that you downloaded the installer from this repo's [releases](https://github.com/seanrobertwright/repovault-releases/releases).
2. Choose **More info**.
3. Check that the file name is `RepoVault_X.Y.Z_x64-setup.exe`, then choose **Run anyway**.

Each new version can show this warning again. Windows judges each unsigned file on its own, so a new version starts without the trust that the last one built up.

### Smart App Control blocked it

On Windows 11, Smart App Control may block RepoVault outright. Windows then shows no **Run anyway**. You can't allow only RepoVault: Smart App Control can only be turned off for the whole PC, under **Windows Security → App & browser control → Smart App Control settings**.

Turning it off lowers the protection of the whole PC, so decide with that in mind. If you'd rather keep it on, don't install RepoVault on that PC.

### Your organisation blocks it

A work or school PC can have a policy that blocks programs without a signature. Ask whoever manages the PC.

## Your data

Your data stays on your PC, in `%LOCALAPPDATA%\com.repovault.desktop`. The key that protects your stored credentials is in Windows Credential Manager. Uninstalling keeps both, unless you tick the box in the uninstaller that deletes them.

## Privacy

RepoVault sends nothing to its author. [PRIVACY.md](PRIVACY.md) says what it keeps, what leaves your machine, and when. The app's About page shows the same note.

## Licence

RepoVault is MIT-licensed: see [LICENSE](LICENSE). The app's About page shows the licences of the software in it.
