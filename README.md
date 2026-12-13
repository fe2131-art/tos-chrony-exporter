# chrony-exporter for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for chrony-exporter v0.16.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/SuperQ/chrony_exporter
Help / documentation: https://github.com/SuperQ/chrony_exporter
Source repository: https://github.com/fe2131-art/tos-chrony-exporter
Publisher: fe2131-art

## Package contents

The submitted package (`chrony-exporter-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `chrony-exporter-fe2131art.lang`, `chrony-exporter-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-chrony-exporter#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-chrony-exporter (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: on each Prometheus scrape this exporter sends read-only chrony monitoring requests by UDP to the chronyd command-port address you configured in chrony-exporter.conf (tracking, sources and sourcestats only) and reads the replies; if you configured a hostname instead of an IP address, that name is resolved through your configured DNS resolver. It contacts no other service, sends no analytics or telemetry, and makes no version checks; reverse DNS lookups are disabled. The exporter itself has no login in this package: anyone who can reach http://<NAS>:19006/metrics can read the exported NTP sources and clock offsets over plain HTTP, so keep the port on a trusted LAN only and never expose it to the internet.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: on each Prometheus scrape this exporter sends read-only chrony monitoring requests by UDP to the chronyd command-port address you configured in chrony-exporter.conf (tracking, sources and sourcestats only) and reads the replies; if you configured a hostname instead of an IP address, that name is resolved through your configured DNS resolver. It contacts no other service, sends no analytics or telemetry, and makes no version checks; reverse DNS lookups are disabled. The exporter itself has no login in this package: anyone who can reach http://<NAS>:19006/metrics can read the exported NTP sources and clock offsets over plain HTTP, so keep the port on a trusted LAN only and never expose it to the internet.
