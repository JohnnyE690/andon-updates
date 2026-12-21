# Andon updates

This repository holds the update files for the Andon desktop app. Installed copies of Andon check here for new versions.

Each release has three files:

- the installer (`...-setup.exe`)
- its `.blockmap`
- `latest.yml`, which names the version and the installer's checksum

`latest.yml` is signed with the publisher's update key. Andon installs an update only when that signature checks out
against the key built into the app, and the installer's checksum matches. A file changed or swapped here is refused.

Downloading an installer from here does not give you a licence. Andon runs a 14-day trial, then needs a licence key.
