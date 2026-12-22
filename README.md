# speedketchup for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for speedketchup 0.10.0,
packaged unmodified from the official upstream Docker image.
Official site: https://speedketchup.com
Help / documentation: https://github.com/gatispei/speedketchup
Source repository: https://github.com/fe2131-art/tos-speedketchup
Publisher: fe2131-art

## Package contents

The submitted package (`speedketchup-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `speedketchup-fe2131art.lang`, `speedketchup-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-speedketchup#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-speedketchup (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and performs no update check. Its core function is a speed test: every 10 minutes it contacts a speedtest.net server (chosen by latency from speedtest.net's global server pool, so the server's region varies) and exchanges test data with it; the server sees only the NAS IP address and the User-Agent speedketchup/0.10.0, nothing else. It also acts as a speedtest server for other clients on the LAN on the same port. InfluxDB and MQTT forwarding stay off unless you configure them. It runs as a non-root user (1000:1000). There is no built-in authentication (upstream design): anyone who can reach port 19686 can view results and start tests, so keep it on a trusted LAN only and never expose it directly to the internet. The web UI is plain HTTP (no TLS). Healthcheck exemption: the scratch image ships no shell or probe tool and the binary has no probe mode; service start is verified by the live boot check instead.

## Licence

Upstream licence: GPL-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and performs no update check. Its core function is a speed test: every 10 minutes it contacts a speedtest.net server (chosen by latency from speedtest.net's global server pool, so the server's region varies) and exchanges test data with it; the server sees only the NAS IP address and the User-Agent speedketchup/0.10.0, nothing else. It also acts as a speedtest server for other clients on the LAN on the same port. InfluxDB and MQTT forwarding stay off unless you configure them. It runs as a non-root user (1000:1000). There is no built-in authentication (upstream design): anyone who can reach port 19686 can view results and start tests, so keep it on a trusted LAN only and never expose it directly to the internet. The web UI is plain HTTP (no TLS).
