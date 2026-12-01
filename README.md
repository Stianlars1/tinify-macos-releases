# Tinify for Mac releases

Tinify for Mac has moved to Smally. Existing Apple Silicon users can [install Smally and follow the migration guide](https://smally.app/downloads#switch-from-tinify). Smally starts with its own queue. Keep Tinify installed if you need to consult its job history.

Current releases and checksums are available in the [Smally releases repository](https://github.com/Stianlars1/smally-macos-releases).

## Historical releases

This repository contains
release metadata, checksums, release notes and downloadable release assets. The
application source code is maintained separately and is not published here.

Versioned Markdown under [`release-notes`](./release-notes) is the canonical
user-facing release-note source. The same exact file is used for the GitHub
Release body and rendered on `https://tinify.dev/changelog/<version>`.

No release is considered public until it appears in both:

- [`releases.json`](./releases.json); and
- [GitHub Releases](https://github.com/Stianlars1/tinify-macos-releases/releases).

The release index is fail-closed: versions must be unique and listed in
strictly descending semantic-version order. Its first entry must match
`latest`, preventing an older build from being labeled as the current release.

Previously installed Tinify clients use the separately signed architecture feed at
`https://updates.tinify.dev/stable/<architecture>/appcast.xml`.

## Verify a download

Every published architecture entry records the exact byte length and SHA-256
of its notarized and stapled DMG. Stable assets use the exact name
`Tinify-<version>-<architecture>.dmg` under the matching `v<version>` tag. On
macOS:

```sh
shasum -a 256 /path/to/Tinify.dmg
xcrun stapler validate /path/to/Tinify.dmg
spctl --assess --type open \
  --context context:primary-signature \
  --verbose=4 \
  /path/to/Tinify.dmg
```

## Support

- Product questions: `support@larsenutvikling.no`
- Bugs and feature requests: [open a Smally issue](https://github.com/Stianlars1/smally-macos-releases/issues)
- Security reports: follow [`SECURITY.md`](./SECURITY.md); do not file a public
  issue for a vulnerability.
