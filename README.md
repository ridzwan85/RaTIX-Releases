# RaTIX – Radio and Technical Information Exchange

**Official Android release and download page**

RaTIX is an integrated technical reference and support application for radio communications, equipment readiness, engineering calculations, geospatial reference and technical information.

## Download

[**Download the latest RaTIX APK**](https://github.com/ridzwan85/RaTIX-Releases/releases/latest)

- Platform: Android
- Package: `RaTIX.apk`
- Updates: RaTIX checks the official release metadata (`latest.json`) for available updates.
- Integrity: the app verifies the APK SHA-256 digest before opening Android's package installer.
- Each versioned release publishes the signed APK and its update metadata.

## What's included

The current RaTIX application brings these modules together:

1. **Dashboard** – access to the application's main tools and status.
2. **Readiness Management** – equipment readiness and reporting support.
3. **Technical Reference** – searchable technical information and reference material.
4. **Performance & Conformance Test** – technical test and conformance support.
5. **Technical Test Calculator** – engineering and radio technical calculations.
6. **Fresnel Zone & RF Link Planner** – RF link planning and Fresnel zone calculations.
7. **Satellite Monitoring & Tracking** – satellite tracking and pass information.
8. **Tactical Navigation** – GPS-based mapping, position formats, saved locations and navigation tools.
9. **Kamus Data** – technical data and terminology reference.
10. **QR Scanner** – scan supported QR codes.
11. **Update Center** – check and install available application updates.
12. **About** – application information and disclaimer.

Module availability and details may vary by release. Refer to the release notes for the exact changes in each version.

## Installation and updates

1. Download `RaTIX.apk` from the latest release page.
2. Open the downloaded APK and follow Android's installation prompts. Android may ask you to allow installation from that source.
3. For subsequent versions, use RaTIX Update Center when an update is available, or download the latest APK from this page.

Only install RaTIX packages published through this official repository.

## Important use notice

RaTIX is a technical reference and support tool. Information, calculations, coordinate outputs and results are provided for reference and must be checked against authoritative documentation, applicable procedures and suitable equipment before being relied on. RaTIX does not replace official technical publications, approved procedures, professional judgement or independent navigation safety practices.

For outdoor navigation, users should prepare offline maps, verify their position and datum settings, carry suitable backup navigation equipment and follow local safety guidance. Do not rely on a single app or device as the sole means of navigation.

## Security and source code

This repository contains public release binaries and update metadata only. Application source code and development materials are maintained separately in the private RaTIX repository.

Do not upload signing keys, passwords, access tokens, private obfuscation symbols or confidential source materials to this release repository.

## Release assets

Every versioned GitHub Release should include:

- `RaTIX.apk` — signed Android application package
- `latest.json` — version, version code, APK URL, SHA-256 digest, release notes and release page URL
