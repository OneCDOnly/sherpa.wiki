An attempt to define the types of sherpa service-script required to support packaged applications:

- <b>type 0 (or unspecified)</b>

    Application is bundled within QPKG. Called as-required. No TCP ports. Is usually made available to QTS via syminks.<br><br>Example: inxi, sha3sum, SortMyQPKGs, Par2, Entware

- type 1

    Application is pulled/updated from an online repository before every start. Has a daemon that much be launched with a language interpreter. Has TCP ports that can be queried. Backup supported.<br><br>Example: HeadPhones, LazyLibrarian, Mylar3, Medusa, SickGear, Watcher3, SABnzbd

- type 2

    Application is pulled/updated from an online repository before every start. Called as-required. No TCP ports. Offers online scripts to be run locally via an interpreter. Backup supported.<br><br>Example: nzbToMedia

- type 3

    Application is pre-installed via Entware. Has a daemon. Has TCP ports that can be queried. Backup supported. Service-script provides enhancements to permit application to be stopped/started via QTS App Center.<br><br>Example: Deluge-server, Deluge-web, NZBGet, qBittorrent, Transmission

- type 4

    Application is pre-installed via Entware. Called as-required. No TCP ports. Backup unsupported. Service-script provides enhancements to permit application to be stopped/started via QTS App Center.<br><br>Example: ClamAV

- type 5

    Application is installed from an online repository. Has TCP ports that can be queried. Backup supported.<br><br>Example: NZBHydra2

- type 6

    Application is installed from PyPI. Has a daemon that much be launched with a language interpreter. Has TCP ports that can be queried. Backup supported.<br><br>Example: pyLoad
