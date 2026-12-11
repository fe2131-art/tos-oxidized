# oxidized for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for oxidized 0.38.1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/ytti/oxidized
Help / documentation: https://github.com/ytti/oxidized
Publisher: fe2131-art

## Package contents

The submitted package (`oxidized-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `oxidized-fe2131art.lang`, `oxidized-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: Oxidized connects out over SSH and Telnet to the network devices the administrator lists in router.db, using device credentials stored in plain text in the app data folder, and resolves device hostnames via DNS. Until the seeded sample device 192.0.2.1 and placeholder credentials are replaced it periodically tries to reach that TEST-NET address. Optional Slack, email and remote-Git hooks are not configured. No analytics or telemetry. Note: Oxidized has no built-in authentication, so anyone who can reach the port can read the device list and every backed-up device configuration and trigger fetches; keep it on a trusted LAN only. Root-start exemption: the container starts as root as in the upstream image design (dumb-init and runit); the wrapper seeds the sample config and chowns the TOS data folder to the image user oxidized (30000:30000), and the upstream runit service then drops to that user with gosu before execing Oxidized, so Oxidized itself never runs as root. Root only affects file ownership inside the mounted data folder

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: Oxidized connects out over SSH and Telnet to the network devices the administrator lists in router.db, using device credentials stored in plain text in the app data folder, and resolves device hostnames via DNS. Until the seeded sample device 192.0.2.1 and placeholder credentials are replaced it periodically tries to reach that TEST-NET address. Optional Slack, email and remote-Git hooks are not configured. No analytics or telemetry. Note: Oxidized has no built-in authentication, so anyone who can reach the port can read the device list and every backed-up device configuration and trigger fetches; keep it on a trusted LAN only.
