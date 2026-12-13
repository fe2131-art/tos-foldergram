# foldergram for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for foldergram 1.4.2,
packaged unmodified from the official upstream Docker image.
Official site: https://foldergram.app/
Help / documentation: https://github.com/foldergram/foldergram
Source repository: https://github.com/fe2131-art/tos-foldergram
Publisher: fe2131-art

## Package contents

The submitted package (`foldergram-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `foldergram-fe2131art.lang`, `foldergram-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-foldergram#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0-only licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-foldergram (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: local folders need no remote API and nothing is uploaded; the optional Immich integration is not configured in this package (no Immich URL or API key), so no Immich server is contacted unless you connect one yourself in Settings, in which case the NAS talks to that server with the API key you enter, read-only, and caches the metadata and media it fetches in the app data folder. Places labelling is offline, and no analytics, telemetry or version check is sent. Authentication: upstream defaults to no password, so a random admin password is generated on first start into admin-password.txt in the app data folder (mode 600, never printed to the log) and applied before the server listens, so there is no claim window and no default credential; viewer access stays off (admin-only) until you enable it in Settings, and folder share links you create are link-based. Plain HTTP: keep port 19021 on a trusted LAN or behind your own reverse proxy or VPN and do not expose it directly to the internet.

## Licence

Upstream licence: AGPL-3.0-only
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: local folders need no remote API and nothing is uploaded; the optional Immich integration is not configured in this package (no Immich URL or API key), so no Immich server is contacted unless you connect one yourself in Settings, in which case the NAS talks to that server with the API key you enter, read-only, and caches the metadata and media it fetches in the app data folder. Places labelling is offline, and no analytics, telemetry or version check is sent. Authentication: upstream defaults to no password, so a random admin password is generated on first start into admin-password.txt in the app data folder (mode 600, never printed to the log) and applied before the server listens, so there is no claim window and no default credential; viewer access stays off (admin-only) until you enable it in Settings, and folder share links you create are link-based. Plain HTTP: keep port 19021 on a trusted LAN or behind your own reverse proxy or VPN and do not expose it directly to the internet.
