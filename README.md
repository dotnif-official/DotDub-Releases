# DotDub Releases

Official release builds of **DotDub** — a local Windows app that automatically dubs videos into English while keeping the original background music and sound effects unchanged.

This repository contains **release builds only**. The DotDub source code is kept in a separate private repository.

## Download

Get the latest installer from the [Releases page](https://github.com/dotnif-official/DotDub-Releases/releases/latest).

1. Download `DotDub-Setup-<version>.exe` from the latest release.
2. Run the installer and choose your install folder.
3. Open DotDub and use **Install everything** on the Downloads screen to fetch the local AI stack (models download inside the app, into your chosen install folder).

## Updates

DotDub checks this repository for updates. Use **Check for updates** in the app sidebar — when a newer release is published here, the app downloads and installs it, keeping your models, projects and settings.

## Repository layout

```text
.
├── README.md                 # this file
├── releases/
│   └── v<version>/
│       ├── RELEASE_NOTES.md  # what changed in that build
│       └── SHA256SUMS.txt    # installer checksum for verification
└── (installer .exe files are attached to GitHub Releases, not committed)
```

## Requirements

- Windows 10/11 (64-bit)
- NVIDIA GPU recommended (8 GB VRAM tested; CPU fallback is much slower)
- ~15 GB free disk space for the app, models and projects
- Internet connection for the first-time stack download and update checks; dubbing itself runs fully locally

## Notes

- Dubbing runs locally on your PC — no cloud calls for your videos.
- Background music/SFX from the source video is preserved; only the voiceover language changes.
