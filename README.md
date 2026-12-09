# CAS Curator v2.1.0

A faster, more comprehensive and intuitive custom content management tool for **The Sims 3**, designed to make everyday CC management easier, especially for large collections.

## Download

**Latest stable release: [v2.1.0](https://github.com/Taemaly/CAS-Curator/releases/tag/v2.1.0).** Visit the [official GitHub releases](https://github.com/Taemaly/CAS-Curator/releases) for downloads and release notes.

| File | Purpose |
| --- | --- |
| [`CAS_Curator_v2.1.0_Setup.exe`](https://github.com/Taemaly/CAS-Curator/releases/download/v2.1.0/CAS_Curator_v2.1.0_Setup.exe) | Recommended Windows 64-bit installer |
| [`CAS_Curator_v2.1.0_APP.zip`](https://github.com/Taemaly/CAS-Curator/releases/download/v2.1.0/CAS_Curator_v2.1.0_APP.zip) | Portable Windows application; extract the entire folder before running |
| [`CAS_Curator_v2.1.0_SOURCE.zip`](https://github.com/Taemaly/CAS-Curator/releases/download/v2.1.0/CAS_Curator_v2.1.0_SOURCE.zip) | Complete matching application and installer source and build files |
| [`CAS_Curator_v2.1.0_THIRD_PARTY_SOURCE.zip`](https://github.com/Taemaly/CAS-Curator/releases/download/v2.1.0/CAS_Curator_v2.1.0_THIRD_PARTY_SOURCE.zip) | Corresponding third-party source files |
| [`CAS_Curator_v2.1.0_Setup.exe.sha256`](https://github.com/Taemaly/CAS-Curator/releases/download/v2.1.0/CAS_Curator_v2.1.0_Setup.exe.sha256) | Installer checksum used by the automatic updater |
| [`RELEASE_SHA256_v2.1.0.txt`](https://github.com/Taemaly/CAS-Curator/releases/download/v2.1.0/RELEASE_SHA256_v2.1.0.txt) | Release file integrity checksums |

## What's new in v2.1.0

- New Organisation Queue for managing CC organisation tasks.
- Improved Automatic CC Organisation and destination previews.
- Improved Profile File Placement and file recovery.
- Expanded Shift + Hover help throughout the application.
- Redesigned Getting Started instructions.
- Improved table highlighting and selection visibility.
- Better theme compatibility and automatic text contrast.
- Numerous layout improvements, bug fixes and usability refinements.

## Main features introduced in v2.0

- **SQLite Library database:** replaces the previous Excel-based Master Database (MDB) with a SQLite `.db` Library, improving scanning performance and Library management, particularly for large CC collections.
- **Package merging:** build merged packages with conflict checks and merge history, retaining original source packages.
- **Automatic CC organisation:** sort by CC type or design a custom folder structure; preview destinations and review held files before moving anything.
- **Profiles and placement:** manage which files belong in the game or storage, review planned placements, and apply changes separately.
- **Merge management:** identify merged outputs and their original source packages in the Library.
- **Improved Library and scanner:** clearer package details, filtering, selection, editing and scan progress.
- **Theme Colour Studio:** customise existing themes or start with a blank canvas.
- **More intuitive interface:** redesigned layouts, clearer controls, simplified navigation and improved theme consistency.
- **Built-in Guide:** searchable instructions for setup, scanning, organisation, Profiles, merging and recovery.

## Getting started

1. Install CAS Curator or extract the portable APP ZIP into a writable folder.
2. Check your Sims 3 folders and choose an Inactive CC Storage folder outside the game's loaded folders.
3. Open or create a Library DB.
4. Select a CC source folder on Scan and run the scan.
5. Review the results and use **Set Up Automatic CC Organisation…** if you want to organise the files.

See the built-in Guide for detailed instructions.

## Updating from v2.0.x

Check for updates within CAS Curator or download the latest Windows installer manually. Setup automatically suggests your existing installation location. Install into that folder to upgrade. Back up your Libraries, custom themes and important files before updating.

## Upgrading from v1.x

Back up your existing Libraries, CC files and themes first. Install v2.1.0 into a **separate folder** rather than over your v1.x installation. If Setup detects an earlier registered installation and prevents installation into a different folder, back up your data and uninstall that earlier version first.

To convert an older Excel (`.xlsx`) Master Database, choose **File → Open Library…**, select the workbook and accept **Convert to SQLite…** when offered. Choose a destination for the new database and verify the converted records. The original workbook is preserved. Keep it and your backups.

## Windows security

CAS Curator is currently unsigned, so Windows may display an unknown-publisher warning. Download only from official release locations. SHA-256 checksums are provided to verify download integrity.

## File safety

Scanning and saving Library information do not move CC. Organisation and Profile file movements require a separate reviewed action and confirmation. Merging creates a new package while retaining the originals. CAS Curator includes safety checks, database backups and recovery tools, but always keep independent backups.

## Source code and previous versions

The full matching v2.1.0 application and installer source is provided in the named **CAS_Curator_v2.1.0_SOURCE.zip** release asset, including build instructions. GitHub's automatically generated **Source code (zip)** and **Source code (tar.gz)** archives contain this repository's landing-page files, not the complete application source. The named source archive also includes the reference data needed for the build.

The previous source trees remain available on the [legacy-v1.1.0](https://github.com/Taemaly/CAS-Curator/tree/legacy-v1.1.0) and [legacy-v1.0.1](https://github.com/Taemaly/CAS-Curator/tree/legacy-v1.0.1) branches. Earlier commits and versioned release notes are preserved.

## Special thanks

- **S3PI / s3pe developers** — for the package-handling libraries and tools.
- **Inspiration:** Tools such as CC Magic helped inspire CAS Curator's approach to custom content management. CC Magic is not required to use CAS Curator.
- **The Sims 3 modding community** — for its continued creativity, knowledge and support.

## Licence

CAS Curator is proprietary software with publicly available source code, not open-source software. See [LICENSE](LICENSE). Third-party components remain under their own licences; see the notices included with the application and source packages and the corresponding third-party source archive.

Copyright © 2026 Taemaly. All Rights Reserved.
