# Muse — Releases

This repository hosts the public release artifacts for **Muse**, a macOS voice changer for VTubers and streamers. The Muse source repository is private; this mirror exists so installed apps can fetch updates anonymously via [Sparkle](https://sparkle-project.org).

## What lives here

Each tagged release attaches:

- `Muse-<version>.dmg` — notarized Apple Disk Image (macOS)
- `appcast.xml` — Sparkle update feed (read by the installed app)

The DMG is signed with Apple Developer ID and notarized by Apple. The `appcast.xml` is EdDSA-signed; only updates signed by the matching private key are accepted by installed apps.

## Verifying a download

```sh
spctl --assess --type install --verbose=2 ~/Downloads/Muse-<version>.dmg
# → "accepted" means Apple has notarized this DMG.
```

## Reporting issues

Please open issues on the source repository, not here.
