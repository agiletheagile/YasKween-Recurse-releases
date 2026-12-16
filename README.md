# YasKween Recurse

A lightweight Windows File Explorer right-click menu that saves folder trees,
detailed folder inventories, media and file inventories, and SHA-256 checksum
reports, as plain text you can read yourself or give to an AI.

## Download and install

1. Open the [latest release](https://github.com/agiletheagile/YasKween-Recurse-releases/releases/latest) and download **Install or Update.exe**.
2. Double-click it, normally, **not** as Administrator. A small window shows progress
   and offers to install ffprobe if you want video/audio details.
3. In File Explorer, right-click a folder (or the empty space inside one, or a drive),
   choose **Show more options → Save folder inventory**, and pick a report.

To remove it, download and run **Uninstall.exe**. Your reports are never deleted.

## The four reports

Each one is offered for the **current folder only** or the **folder and all subfolders**:

- **Simple folder tree**: names only.
- **Folder inventory**: sizes, counts and attributes.
- **Media and file inventory**: the folder inventory plus video/audio stream details
  (needs ffprobe) and subtitle cue counts and encoding checks.
- **SHA-256 checksums**: a fingerprint of every file, to check copies and backups.

## Requirements and notes

- Windows 10/11 with built-in PowerShell 5.1 and .NET Framework. No Administrator rights.
- ffprobe (part of FFmpeg) is optional, for video/audio details; the installer can set it up.
- OneDrive files that are only in the cloud are listed but never downloaded.
- Reports stay on your PC; nothing is uploaded.
- The programs are not code-signed, so SmartScreen may warn. Check downloads with SHA256SUMS.txt.
- Provided as is, under the MIT licence. No guaranteed support.
