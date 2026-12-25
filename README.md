# legejo for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for legejo 1.53.1,
packaged unmodified from the official upstream Docker image.
Official site: https://legejo.se
Help / documentation: https://github.com/jularboolean/legejo
Source repository: https://github.com/fe2131-art/tos-legejo
Publisher: fe2131-art

## Package contents

The submitted package (`legejo-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `legejo-fe2131art.lang`, `legejo-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-legejo#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-legejo (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and performs no update check, and in its default configuration it makes no outbound calls at startup. Outbound calls are all triggered by an admin or user action: book metadata and cover lookup (Open Library, Libris) on upload, and language packs from legejo.se only when an admin installs one. Federation, MCP, LibrAIrian AI, mail, OIDC and the public instance list are all off by default and unset here, so they make no calls. It runs as a non-root user (1000:1000). There are no fixed default credentials: the first visitor creates the admin account in the browser right after starting. The web UI is plain HTTP (no TLS), so keep it on a trusted LAN only and never expose it directly to the internet.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and performs no update check, and in its default configuration it makes no outbound calls at startup. Outbound calls are all triggered by an admin or user action: book metadata and cover lookup (Open Library, Libris) on upload, and language packs from legejo.se only when an admin installs one. Federation, MCP, LibrAIrian AI, mail, OIDC and the public instance list are all off by default and unset here, so they make no calls. It runs as a non-root user (1000:1000). There are no fixed default credentials: the first visitor creates the admin account in the browser right after starting. The web UI is plain HTTP (no TLS), so keep it on a trusted LAN only and never expose it directly to the internet.
