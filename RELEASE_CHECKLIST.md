# Public release checklist

The tested private APK is version 0.1.0 (build 31). Do not publish it unchanged: it contains privately supplied proprietary PS2 firmware.

- [x] Project homepage and GPLv3 license
- [x] Features, installation overview, test results and known issues documented
- [ ] Prepare a public build without proprietary BIOS or game files
- [ ] Implement and test user-supplied firmware setup
- [ ] Audit bundled artwork, audio, patch assets and third-party components for redistribution permissions
- [ ] Publish exact corresponding modified source, upstream revision, dependency information, build scripts and applicable license notices
- [ ] Exclude signing keys, credentials, private firmware, ISOs, personal saves, private logs and mod archives from Git history
- [ ] Verify signed public APK and SHA-256; test fresh install and normal gameplay
- [ ] Add genuine app screenshots (only material permitted for publication)
- [ ] Create tag v0.1.0 and GitHub pre-release with APK, checksum, source and release notes

## Planned release title

Persona 3 FES — Native Android Port Project v0.1.0 (Early Access)

Native Android refers to the dedicated frontend and ARM64 execution core; the original PS2 game remains emulated.

Use the [changelog](CHANGELOG.md) as the basis for release notes, updating it to reflect the actual public build before publishing.
