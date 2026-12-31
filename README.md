# CAS Curator v2.1.2

A faster, more comprehensive and intuitive custom content management tool for **The Sims 3**, designed to make everyday CC management easier, especially for large collections.

## Download

**Latest stable release: [v2.1.2](https://github.com/Taemaly/CAS-Curator/releases/tag/v2.1.2).** Visit the [official GitHub releases](https://github.com/Taemaly/CAS-Curator/releases) for downloads and release notes.

| File | Purpose |
| --- | --- |
| [`CAS_Curator_v2.1.2_Setup.exe`](https://github.com/Taemaly/CAS-Curator/releases/download/v2.1.2/CAS_Curator_v2.1.2_Setup.exe) | Recommended Windows 64-bit installer |
| [`CAS_Curator_v2.1.2.0_APP.zip`](https://github.com/Taemaly/CAS-Curator/releases/download/v2.1.2/CAS_Curator_v2.1.2.0_APP.zip) | Windows 64-bit APP ZIP; extract the entire folder to run without installing |
| [`CAS_Curator_v2.1.2_SOURCE.zip`](https://github.com/Taemaly/CAS-Curator/releases/download/v2.1.2/CAS_Curator_v2.1.2_SOURCE.zip) | Complete matching application and installer source and build files |
| [`CAS_Curator_v2.1.2_THIRD_PARTY_SOURCE.zip`](https://github.com/Taemaly/CAS-Curator/releases/download/v2.1.2/CAS_Curator_v2.1.2_THIRD_PARTY_SOURCE.zip) | Corresponding third-party source files |
| [`CAS_Curator_v2.1.2_Setup.exe.sha256`](https://github.com/Taemaly/CAS-Curator/releases/download/v2.1.2/CAS_Curator_v2.1.2_Setup.exe.sha256) | Installer checksum used by the automatic updater |
| [`CAS_Curator_v2.1.2.0_APP.zip.sha256`](https://github.com/Taemaly/CAS-Curator/releases/download/v2.1.2/CAS_Curator_v2.1.2.0_APP.zip.sha256) | APP ZIP checksum |
| [`CAS_Curator_v2.1.2_SHA256SUMS.txt`](https://github.com/Taemaly/CAS-Curator/releases/download/v2.1.2/CAS_Curator_v2.1.2_SHA256SUMS.txt) | Release file integrity checksums |

## What's new in v2.1.2

- Fixed scan results failing to save when different packages have identical filenames.
- Improved scanning of very long paths and handling of individual unreadable packages or helper failures.
- Improved Library saving, backups and recovery safeguards.
- Improved Open Current Location so users can locate the correct package.
- **Full Scan:** resume saved scan progress after an interruption.
- **Scan in Batches:** choose 100, 250, 500 or 1,000 files at a time, with progress retained between sessions.
- **Restore Missing Thumbnails:** restore missing Library previews without performing a full scan.

Existing Library metadata, profiles, themes and settings remain compatible. Performance Risk scoring and Health Status are unchanged. See the [release notes](https://github.com/Taemaly/CAS-Curator/releases/tag/v2.1.2) for details.

Application build: **v2.1.2.0**.

## Main features

- **SQLite Library database:** replaces the previous Excel-based Master Database (MDB) with a SQLite `.db` Library, improving scanning performance and Library management, particularly for large CC collections.
- **Package merging:** build merged packages with conflict checks and merge history, retaining original source packages.
- **Automatic CC organisation:** sort by CC type or design a custom folder structure; preview destinations and review held files before moving anything.
- **Profiles and placement:** manage which files belong in the game or storage, review planned placements, and apply changes separately.
- **Merge management:** identify merged outputs and their original source packages in the Library.
- **Library and scanner:** searchable Table and Gallery views, extracted thumbnails, configurable columns, pinned packages, editable tags and creator information, supported CAS classifications, and advisory Health Status and Performance Risk information.
- **Archive tools:** extract supported ZIP and Sims3Pack content while retaining originals; track original archives and review supported file movements.
- **Creator and Converter suggestions:** previously confirmed names can be suggested from matching filenames, subject to your approval. CAS classifications are based on supported package data rather than filenames.
- **Advanced mode:** technical identifier lookup, detailed resource information and merging tools.
- **Theme Colour Studio:** customise existing themes or start with a blank canvas.
- **More intuitive interface:** redesigned layouts, clearer controls, simplified navigation and improved theme consistency.
- **Built-in Guide:** searchable instructions for setup, scanning, organisation, Profiles, merging and recovery.

## Getting started

1. Install CAS Curator or extract the APP ZIP into a writable folder.
2. Check your Sims 3 folders and choose an Inactive CC Storage folder outside the game's loaded folders.
3. Open or create a Library DB.
4. Select a CC source folder on Scan and run the scan.
5. Review the results and use **Set Up Automatic CC Organisation…** if you want to organise the files.

See the built-in Guide for detailed instructions.

## Updating from v2.x

Back up your Libraries, custom themes and important files, and close CAS Curator before updating. Use the built-in automatic updater or download the latest Windows installer from the official release. Setup suggests the registered installation location. An in-place upgrade from v2.1.1 to v2.1.2 has been tested, with representative Library data and settings preserved. Clean installation, same-version reinstallation and uninstall/reinstall into the same folder were tested with v2.1.1. Direct upgrades from other older versions have not been retested for v2.1.2.

Folders left behind by older uninstallers may not be recognised by Setup. If this happens, preserve your personal files and choose a new installation folder after uninstalling the earlier version.

## Upgrading from v1.x

Back up your existing Libraries, CC files and themes first. Install v2.1.2 into a **separate folder** rather than over your v1.x installation. If Setup detects an earlier registered installation and prevents installation into a different folder, back up your data and uninstall that earlier version first.

To convert an older Excel (`.xlsx`) Master Database, choose **File → Open Library…**, select the workbook and accept **Convert to SQLite…** when offered. Choose a destination for the new database and verify the converted records. The original workbook is preserved. Keep it and your backups.

## Windows security

CAS Curator is currently unsigned, so Windows may display an unknown-publisher warning. Download only from official release locations. SHA-256 checksums are provided to verify download integrity.

## File safety

Scanning and saving Library information do not move CC. Organisation and Profile file movements require a separate reviewed action and confirmation. Merging creates a new package while retaining the originals. CAS Curator includes safety checks, database backups and recovery tools, but always keep independent backups.

## Source code and previous versions

The full matching v2.1.2 application and installer source is provided in the named **CAS_Curator_v2.1.2_SOURCE.zip** release asset, including build instructions. GitHub's automatically generated **Source code (zip)** and **Source code (tar.gz)** archives contain this repository's landing-page files, not the complete application source. The named source archive also includes the reference data needed for the build. The separate third-party source archive contains the corresponding bundled third-party sources and licences.

The previous source trees remain available on the [legacy-v1.1.0](https://github.com/Taemaly/CAS-Curator/tree/legacy-v1.1.0) and [legacy-v1.0.1](https://github.com/Taemaly/CAS-Curator/tree/legacy-v1.0.1) branches. Earlier commits and versioned release notes are preserved.

## Special thanks

- **S3PI / s3pe developers** — for the package-handling libraries and tools.
- **Inspiration:** Tools such as CC Magic helped inspire CAS Curator's approach to custom content management. CC Magic is not required to use CAS Curator.
- **PySide6 / Qt** — for the interface framework.
- **Simlicious** — for the custom content featured in application screenshots.
- **The Sims 3 modding community** — for its continued creativity, knowledge and support.

## Development disclosure

Generative AI was used during development and in preparing some promotional material. The application was tested using real Sims 3 package files. Application screenshots show the actual released program.

## Licence

CAS Curator is proprietary software with publicly available source code, not open-source software. See [LICENSE](LICENSE). Third-party components remain under their own licences; see the notices included with the application and source packages and the corresponding third-party source archive.

Copyright © 2026 Taemaly. All Rights Reserved.
