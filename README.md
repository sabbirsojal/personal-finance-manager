# Personal Finance Manager - Release Repository

[![GitHub release](https://img.shields.io/github/v/release/sabbirsojal/personal-finance-manager?include_prereleases)](https://github.com/sabbirsojal/personal-finance-manager/releases)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

This repository contains **APK releases only** for the Personal Finance Manager app. No source code is hosted here—this is solely for distributing the latest builds and enabling in-app updates.

## About Personal Finance Manager

A privacy-friendly Android financial management application that helps you track income, expenses, and accounts without compromising your data. All data is stored locally on your device—no cloud sync or tracking.

### Key Features

- **Transaction Management**: Record income and expenses with categories, dates, and notes
- **Account Management**: Track multiple accounts and their balances
- **Analytics Dashboard**: Month-wise income and expense analysis
- **Privacy-First**: All data stored locally; no internet connectivity required
- **In-App Updates**: Automatic update checks directly from GitHub Releases
- **Multi-Language Support**: English and German (Deutsch) localization

## 📥 Installation

### Download Latest APK

1. Visit the [Releases](https://github.com/sabbirsojal/personal-finance-manager/releases) page
2. Download the latest `pfa-finance-manager-release-vX.Y.Z.apk` file
3. Transfer the APK to your Android device or download directly on the device
4. Tap the APK to install (you may need to enable "Install from Unknown Sources" in Settings)

### Using ADB (Advanced Users)

```bash
adb install -r pfa-finance-manager-release-vX.Y.Z.apk
```

The `-r` flag allows reinstalling the app while preserving your data.

## 🔄 In-App Updates

The app automatically checks for updates every 24 hours. You can also manually check:

1. Open the app and navigate to the Dashboard
2. Tap the menu icon (⋮) in the top-right corner
3. Select **"Check for Updates"**
4. If an update is available, a dialog will appear with:
   - **Download**: Opens the release page in your browser
   - **Skip This Version**: Dismiss the update notification
   - **Remind Me Later**: Check again tomorrow

## 📋 Version Numbering

Releases follow **semantic versioning** format: `vX.Y.Z`

- **X (Major)**: Breaking changes or major feature additions
- **Y (Minor)**: New features or significant improvements
- **Z (Patch)**: Bug fixes and minor improvements

Example: `v2.3.2` → Major version 2, Minor version 3, Patch version 2

## 🔐 Security & Privacy

- ✅ All data stored **locally** on your device
- ✅ **No telemetry** or tracking
- ✅ **No internet connection** required for basic functionality
- ✅ **No ads** or in-app purchases
- ✅ Updates delivered via **GitHub Releases API** (public, no authentication needed)

## 📖 Release Notes

Each release includes detailed **Release Notes** explaining:
- New features added
- Bug fixes and improvements
- Known issues (if any)
- Data migration notes (if applicable)

Check the [Releases](https://github.com/sabbirsojal/personal-finance-manager/releases) page for the complete changelog.

## 🚀 Release History

| Version | Release Date | Notes |
|---------|-------------|-------|
| v2.3.2+ | 2026 | Latest releases and updates |
| [See all releases](https://github.com/sabbirsojal/personal-finance-manager/releases) | | Complete version history |

## 📱 System Requirements

- **Android 7.0 (API 24)** or higher
- Approximately 5-10 MB storage space
- No special permissions required for core functionality

## 💡 Troubleshooting

### Installation Issues

- **"App not installed"**: Ensure you have enabled "Unknown Sources" in Settings → Security
- **"App blocked"**: Your device may flag APKs from unknown sources; check Google Play Protect settings
- **"Version too old"**: Uninstall the app completely, then reinstall the new APK

### Update Issues

- **"Update not detected"**: Wait 24 hours or manually check via the menu option
- **"Download link not working"**: Ensure you have internet connectivity; the app will open the GitHub release page in your browser

### App Issues

For bug reports and feature requests, please check the [main project repository](https://github.com/sabbirsojal/privacy-friendly-finance-manager-master) or contact the developer directly.

## 📦 File Integrity

To verify the authenticity of downloaded APKs, you can check the SHA-1 fingerprint of your release APK:

```bash
keytool -printcert -jarfile pfa-finance-manager-release-vX.Y.Z.apk
```

Compare the output with checksums provided in release notes (if available).

## 🔗 Links

- **Source Code**: [privacy-friendly-finance-manager-master](https://github.com/sabbirsojal/privacy-friendly-finance-manager-master)
- **Issue Tracking**: Report bugs in the main repository
- **Latest Releases**: [GitHub Releases](https://github.com/sabbirsojal/personal-finance-manager/releases)

## 📄 License

This project is licensed under the **GNU General Public License v3.0** - see the [LICENSE](https://github.com/sabbirsojal/privacy-friendly-finance-manager-master/blob/master/LICENSE) file in the source repository for details.

## ⚠️ Disclaimer

This application is provided "as-is" for personal use. The developer is not responsible for:
- Data loss or corruption
- Financial inaccuracies resulting from app misuse
- Incompatibility issues on specific devices

Always maintain regular backups of your financial data.

---

**Last Updated**: April 2026  
**Repository**: [sabbirsojal/personal-finance-manager](https://github.com/sabbirsojal/personal-finance-manager)

