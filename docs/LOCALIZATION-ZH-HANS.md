# Simplified Chinese localization （简体中文汉化）

This fork adds Simplified Chinese (`zh-Hans`) localization to Porthole. English
remains the development language; the app follows the system language.

## What was added

- `app/Sources/Localizable.xcstrings` — String Catalog with the zh-Hans
  translations for the app UI (home, library, stores, game settings, JIT,
  Memory+, downloads, dialogs, errors and settings).
- `app/InfoPlist.xcstrings` — localized permission descriptions (local
  network, microphone).
- `app/Activity/Localizable.xcstrings` — download Live Activity strings.
- UI components that receive copy as `String` now display it through
  `LocalizedStringKey`, so catalog entries apply to them as well.
- `app/project.yml` declares `en` as the development region and
  `en`/`zh-Hans` as the bundle localizations.

No runtime, Wine/FEX/DXMT, JIT pairing, Memory+, store sign-in/download,
VPN/Network Extension, controls, or signing/entitlements logic was changed.

## Known limitations

- Strings built by interpolation or concatenation at runtime (for example
  counts embedded in a sentence) may still show in English.
- The advanced engine option descriptions in
  `EngineLineCatalog.generated.swift` are not translated yet.
- Release notes and licence texts remain in English.

## Building

The existing GitHub Actions workflow (`.github/workflows/build.yml`,
`runs-on: xcode-27`) builds an unsigned IPA. It must be signed with your own
certificate/profile before installing, as with upstream builds.


Builds are unsigned; signing is done by the user, as upstream.
