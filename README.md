# AI-BIM Engine - releases

This repository only hosts the Windows downloads of **AI-BIM Engine** and the signed update information the program
reads. It contains no source code.

- **Download:** the latest version is always at
  [releases/latest/download/AI-BIM-Windows.zip](https://github.com/Gleb2130/ai-bim-releases/releases/latest/download/AI-BIM-Windows.zip).
  Each release also has the same file named with its version (`AI-BIM-<version>.zip`).
- **Checksum:** the SHA-256 of each ZIP is in the release notes and on the website's download page. In PowerShell:
  `Get-FileHash .\AI-BIM-Windows.zip -Algorithm SHA256`.
- **Windows SmartScreen:** the program is not code-signed yet, so Windows may say it protected your PC. Click
  *More info*, then *Run anyway*. Every update the program installs later is checked against its signature first.
- **Updates:** the release `update-info` holds `latest.json`, the signed file the program checks for new versions.
  Do not rely on it directly.
- **Licence:** AI-BIM Engine is proprietary software under its End User License Agreement (`LICENSE` inside the ZIP);
  a 14-day trial key is free. What the program sends over the network is listed in `PRIVACY.md` inside the ZIP.
