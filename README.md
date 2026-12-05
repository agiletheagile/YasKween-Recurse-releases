# YasKween Recurse 🦩

A lightweight Windows File Explorer utility for generating detailed folder inventories, media metadata reports and SHA-256 checksums directly from the right-click context menu.

## Download

[Download the latest release](https://github.com/agiletheagile/YasKween-Recurse-Releases/releases/latest)

Run **Install or Update.exe** normally, without Administrator privileges. To remove Recurse, run **Uninstall.exe**.

## Features

- Lightweight, recursive folder trees
- Detailed folder inventories in TXT, JSON and CSV
- Comprehensive media metadata reports using ffprobe
- Combined media and file inventories
- External subtitle cue counts and encoding compatibility warnings
- SHA-256 reports for individual folders or entire directory trees
- Timestamped reports saved directly in the selected folder

## How to use

Right-click a folder, or an empty area inside a folder, in Windows File Explorer.

On Windows 11, select **Show more options**, then **Save folder inventory** and choose the desired report type.

## Requirements

- Windows 10 or Windows 11
- Windows PowerShell 5.1 and .NET Framework
- ffprobe from FFmpeg, required only for media reports

No Administrator privileges are required.

## Privacy and safety

Recurse operates locally and does not upload your reports. It is a diagnostic and reporting utility, not a repair tool. It does not convert or modify your source media and subtitle files.

Reports may contain sensitive filenames, directory paths and media metadata. Review them before sharing.

The executables are currently unsigned, so Windows SmartScreen may display a warning. SHA-256 checksums are supplied with each release.

## Feedback

Bug reports and suggestions are welcome through the Issues section of this repository.
