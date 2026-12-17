# Saint Seiya Omega: Ultimate Cosmo — PSP English Translation

> **Status: Public Release Candidate — corrected RC 1.00 R091 available.**

An independent English localization project for **Saint Seiya Omega: Ultimate Cosmo** on PlayStation Portable.

## Important Notice

The earlier RC 1.00 was withdrawn following a serious startup issue. Do not use or redistribute that superseded build. Revision R091 is now publicly available as a corrected pre-release. The earlier archive has been removed from the release. The uploaded R091 archive has been verified against its SHA-256 checksum.

**[Download the corrected RC 1.00 R091 patch](https://github.com/wakabayashy/Saint-Seiya-Omega-Ultimate-Cosmo-PSP-English/releases/download/v1.00-rc/Saint_Seiya_Omega_Ultimate_Cosmo_English_RC_1.00_R091.zip)** · [Release notes](https://github.com/wakabayashy/Saint-Seiya-Omega-Ultimate-Cosmo-PSP-English/releases/tag/v1.00-rc)

## R176 Video Update

The R176 video update is available separately. The archive includes two installers:

- **Clean Japanese ISO:** Run `INSTALLER_R176.cmd`. It applies the English R091 patch and then installs the five R176 videos with English subtitles.
- **Existing English R007/RC1 ISO with the four cinematics already patched:** Run `INSTALLER_UPDATE_R007_ENDING_R176.cmd`. It updates the ending video and adds English subtitles to all four cinematics.

[Download OMEGA_R176_PATCH_VIDEO.zip](https://github.com/wakabayashy/Saint-Seiya-Omega-Ultimate-Cosmo-PSP-English/releases/download/v1.00-rc/OMEGA_R176_PATCH_VIDEO.zip)

Use the installer that matches your current ISO. The Japanese source ISO is not included.

## Release Candidate 1.00 — Revision R091

- **Platform:** PlayStation Portable (PSP)
- **Japanese game ID:** NPJH50699
- **Patch format:** BPS
- **Translation:** All 1,795 Story Mode dialogue entries across seven routes, menus, character names, attacks, combos, opening/cutscene and credits localization, title screen, warnings, Story Select, gallery, save and PSP presentation graphics.

### Changes since the earlier release candidate

- **R089:** Restored native dimensions for all 24 character-name graphics in Characters; corrected overlapping CPU and PvP statistics in My Data.
- **R090:** English PSP game title in PARAM.SFO; original game ID and other metadata preserved.
- **R091:** Updated startup memory initialization to address an intermittent freeze. The project author confirmed the startup correction in local in-game testing.

## Installation

1. Obtain your own matching, unmodified Japanese ISO (NPJH50699).
2. Extract the R091 archive and apply the BPS patch using a compatible patcher.
3. Save the English output under a different name. Do not patch an earlier English ISO.
4. If using a CHD, first convert it back to the matching original ISO.

No additional installation steps or special configuration are required according to the supplied R091 release documentation. No game ISO, emulator or savedata is included.

## Validation and limitations

The replacement ZIP passed archive integrity checks. The BPS command structure (123 commands), source and target sizes, patch CRC32 and SHA-256 match the supplied checksums. The project author confirmed local startup testing of the corrected English build. Full application of this revision's BPS to the original ISO was not independently tested here. A full playthrough and real-hardware compatibility have not been certified. The target ISO SHA-256 is not available for R091.

## R091 checksums

- **Archive:** `Saint_Seiya_Omega_Ultimate_Cosmo_English_RC_1.00_R091.zip`
- **Archive size:** 15,415,502 bytes
- **Archive SHA-256:** `c80c15dfd77211892eb268b9ef5d9c74d5c56ee4f41fb35a1fd4c8368466cf95`
- **BPS SHA-256:** `0cd60c51e65f718c827e9f8d0d6e90dc6099ed988b80438646e7f1953c152c20`
- **BPS patch CRC32:** `812F9CCD`

| ISO | Size (bytes) | CRC32 |
| --- | ---: | --- |
| Matching original Japanese ISO | 941096960 | D9D36D50 |
| Expected English R091 output ISO | 1029113856 | 4465FA65 |

- **Original ISO SHA-256:** `d43597d7dd9b054b5316845cf6338a7be217c13be92e4d8179ce00dc273f82b2`

## Feedback

Player feedback and bug reports are welcome. Please include the affected route, scene or menu, screenshots if possible, steps to reproduce the issue and the hardware or emulator used.

## Community and Project Links

- [All my translation projects](https://github.com/wakabayashy/wakabayashy)
- [RetroGameTalk project overview](https://retrogametalk.com/threads/project-status-update-wakabayashy-all-my-projects-overview-november-2026.75310/)
- **Discord:** https://discord.gg/BF7cZzXt3U

## Credits

**Project, translation, editing and integration:** wakabayashy

## Disclaimer

This is an unofficial fan translation project. No original game files, UMD images or copyrighted assets are distributed. Please use your own legally obtained copy.

## Initial Title-Screen Preview — December 2026

<!-- december-2026-preview -->

![English title screen - work in progress](screenshots/03_Saint_Seiya_Omega.png)

*English title screen - work in progress*
