# Changelog

One section per published version. Newest first. Keep each entry to the same
wording used in `latest.json` notes and in the GitHub release body.

## 1.0.3.2 - update-ready baseline

- Adds the update system: Midnight now finds new versions by itself.
- The update banner sits at the top of the window. It downloads in the
  background and installs when you press Restart.
- Keeps the previous version aside and reverts automatically if a new build does
  not start twice.
- Nothing else changed. Projects, packs and settings are untouched.

## 1.0.3 - first Midnight build

- Overnight 1.0.3 rebranded as Midnight, membership gate off.
- Portable layout: profile, workspace and tools inside the install folder.
- Zip-based updates with a verified payload and an undo copy.
