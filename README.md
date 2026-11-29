# SEDA Browser

SEDA Browser is a beta web browser for Android and Windows x64. This repository distributes builds and release notes. The browser source code is not published here.

[Download the latest beta](https://github.com/Salt2221/Seda-Browser/releases/latest)

## Android

- Download the APK from the latest release and open it to install.
- The default browsing mode uses Android System WebView.
- To try the experimental SEDA Engine, open a page and select **Открыть в SEDA Engine** in the tab menu. It uses Rust for layout and styling.

## Windows x64

- Install .NET 8 Desktop Runtime x64, then download and extract the Windows ZIP.
- Run `Start SEDA Browser.cmd`.
- This beta uses the experimental SEDA Engine. Some sites and features are still incomplete. In v1.14, YouTube's search bar appears, but its feed and video playback are still in development.

## Verify your download

Compare the SHA-256 of the file with the digest under **Assets** on the corresponding release page.

- Windows PowerShell: `Get-FileHash .\your-file.zip -Algorithm SHA256`
- Linux: `sha256sum your-file.apk`
- macOS: `shasum -a 256 your-file.apk`
