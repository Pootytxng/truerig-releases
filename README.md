# PCDiff

**Find out what changed on your PC and what to try next.**

PCDiff looks at your hardware, recent changes and game sessions. It explains what it found, how certain it is and what you can try. This is a test build. A suggested cause can be wrong.

[View the latest tester release](https://github.com/Pootytxng/compy-releases/releases/latest) · [Report a problem](https://github.com/Pootytxng/compy-releases/issues)

This repository hosts installers and the update manifest. The app's source is closed. You may still see Compy or TrueRig in older links, program files and data folders.

## Install on Windows

Use 64-bit Windows 10 or 11. Setup needs Microsoft Edge WebView2 and may need an internet connection to install it.

1. Open the release you intend to install and check its version. Choose the Windows setup file listed under **Assets**. `latest.json` is for the updater.
2. Verify the file against the SHA-256 digest for **that exact asset and version** before running it. Stop if the digest differs or you cannot verify the source.
3. For v0.9.37, setup installs PCDiff for the machine and asks for administrator permission. This tester installer lacks a Windows publisher signature. A matching hash alone does not establish who published it.
4. Start **PCDiff** from the Start menu.

### Verify your file

Open PowerShell in the folder containing the download. For [v0.9.37](https://github.com/Pootytxng/truerig-releases/releases/tag/v0.9.37) only, run

```powershell
Get-FileHash -LiteralPath '.\PCDiff_0.9.37_x64-setup.exe' -Algorithm SHA256
```

The expected SHA-256 for that file is
`916C7C02452FA851224FAADA77560D5629C1D7EE92AFE066F9D97A0144FB1DA5`.

<details>
<summary>Historical example for v0.9.26 only</summary>

The v0.9.26 asset was named `Compy_0.9.26_x64-setup.exe`. Its SHA-256 was
`4B72D68120F2A2601D87B814ACCDB25C0E18B20AA79ADB63C9040BF9A9294E98`.
Keep the original filename when checking an older download. Other versions have different hashes.

</details>

## How PCDiff works

- It reads hardware and Windows information and explains recommendations in plain English.
- It records changes so you can review them and use Undo where available. A recorded action alone does not prove recovery. Check the result before taking another step.
- It installs no kernel driver and does not inject into games. The overlay is a separate window for windowed or borderless games. Anti-cheat compatibility can vary.

## Updates and privacy

In v0.9.37, **Settings → About** lets you turn automatic update checks off or choose **Check now**. PCDiff checks GitHub for `latest.json`. GitHub receives ordinary connection information such as your IP address. The check does not include your hardware inventory, sessions or settings.

Choose **Update now** to download an update. PCDiff checks the update signature using its built-in key. This check is separate from Windows publisher verification. See the [Privacy Policy](https://compy-bd6.pages.dev/privacy.html).

## Uninstall and keep your history

If you want to undo changes, review them in the app first, use Undo where appropriate and check the results. Uninstalling the app does not reverse Windows changes.

For v0.9.37, use **Settings → Uninstall PCDiff** in the app or find **PCDiff** in Windows Settings under **Apps** and choose **Uninstall**. Older installations may show **TrueRig** or **Compy**. Use the entry for the version you actually installed.

The normal v0.9.37 data folder is still `%APPDATA%\TrueRig`. Older versions may have used `%APPDATA%\Compy`. These folders can hold history and Undo records. Keep them in place. Use **Settings → Your data** to review what the app stores.

## Reporting a problem

Include your PCDiff version, Windows version, the screen you were on and what you expected. Leave private information out of [public issues](https://github.com/Pootytxng/compy-releases/issues). You can also use **Feedback & help** in Settings. Opening an email draft does not send it. Review the message and any attachments before sending it to `truerigsupport@gmail.com`.

## Legal

- [End User Licence Agreement](https://compy-bd6.pages.dev/eula.html)
- [Privacy Policy](https://compy-bd6.pages.dev/privacy.html)

PCDiff is proprietary software. © 2026 Pootytxng. All rights reserved.

