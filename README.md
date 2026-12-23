# ETRACS Backup for Windows

ETRACS Backup schedules encrypted database backups from MySQL, MariaDB, PostgreSQL and Firebird servers.

## Download

**[Download ETRACS Backup v2.2.1 for Windows](https://github.com/dexterrejoy/etracs-backup-releases/releases/download/v2.2.1/ETRACS-Backup-Setup-v2.2.1.exe)**

This installer is unsigned. [Check the published SHA-256 checksum](https://github.com/dexterrejoy/etracs-backup-releases/releases/tag/v2.2.1) before opening it.

Open [Releases](https://github.com/dexterrejoy/etracs-backup-releases/releases) and choose the versioned Windows installer under **Assets**. The automatically generated source archives contain repository documentation.

## Before installing

- Use 64-bit Windows with a graphical desktop, .NET Framework 4.8 or later and Windows administrator access.
- Check the release notes for tested database versions and required client utilities.
- Compare the installer's SHA-256 hash with the release checksum before opening it. You can use PowerShell to calculate it.

```powershell
Get-FileHash .\ETRACS-Backup-Setup-v*.exe -Algorithm SHA256
```

## First backup

1. Install the application and set an administrator password.
2. Open **Database tools** to check installed client utilities.
3. Configure a server profile and choose **Test and load**.
4. Choose the databases, destination, schedule and a separate ZIP password. Store that password securely.
5. Choose **Back up now**, then test a restore on a separate system before relying on the schedule.

Keep credentials, connection details, database files and backup archives private.
