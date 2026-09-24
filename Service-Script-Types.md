![Static Badge](https://img.shields.io/badge/page_status-live-green?style=for-the-badge)

An attempt to define the types of service-script required to support <b>sherpa</b> packaged applications:

- <h2>type 0 (or unspecified)</h2>
    <blockquote>Application is bundled within QPKG. Static release. Called on-demand. No TCP ports. Is usually made available to QTS via syminks.</blockquote><b>Examples:</b> duf, Entware, inxi, Par2, Par2turbo, puls, quichash, sha3sum, SortMyQPKGs, Unrar<br><br>

- <h2>type 1</h2>
    <blockquote>Application source is pulled/updated from an online repository before every start. Has a daemon that is launched with a language interpreter. Has TCP ports that can be queried. Backup supported.</blockquote><b>Examples:</b> HeadPhones, Kapowarr, LazyLibrarian, Medusa, Mylar, SABnzbd, SickGear, Tautulli<br><br>

- <h2>type 2</h2>
    <blockquote>Application source is pulled/updated from an online repository before every start. Called on-demand. No TCP ports. Offers online scripts to be run locally via an interpreter. Backup supported.</blockquote><b>Example:</b> nzbToMedia<br><br>

- <h2>type 3</h2>
    <blockquote>Application is installed from Entware. Has a daemon. Has TCP ports that can be queried. Backup supported. Service-script provides enhancements to permit application to be stopped/started via QTS App Center.</blockquote><b>Examples:</b> qBittorrent, Transmission<br><br>

- <h2>type 4</h2>
    <blockquote>Application is installed from Entware. Called on-demand. No TCP ports. Backup unsupported. Service-script provides enhancements to permit application to be stopped/started via QTS App Center.</blockquote><b>Example:</b> ClamAV<br><br>

- <h2>type 5</h2>
    <blockquote>Application release archive is pulled/updated from an online repository. Has a daemon. Has TCP ports that can be queried. Backup supported.</blockquote><b>Examples:</b> File Browser Quantum, OliveTin, Readarr, Sonarr, TorrServer, Whisparr<br><br>

- <h2>type 6</h2>
    <blockquote>Application is installed from PyPI. Has a daemon that is launched with a language interpreter. Has TCP ports that can be queried. Backup may be supported.</blockquote><b>Examples:</b> Glances, pyLoad, TrailBase, Unmanic, WebSSH, WeeWX<br><br>

- <h2>type 7</h2>
    <blockquote>Application is installed from PyPI. Called on-demand with a language interpreter. No TCP ports. Backup unsupported.</blockquote><b>Example:</b> none<br><br>

- <h2>type 8</h2>
    <blockquote>A mix of type 1 and type 5: application release archive is pulled/updated from an online repository. Has a daemon that is launched with a language interpreter. Has TCP ports that can be queried. Backup supported.</blockquote><b>Examples:</b> autobrr, Bazarr, File Browser, NZBHydra2<br><br>

- <h2>type 9</h2>
    <blockquote>Application is bundled within developer-maintained QPKG. Static release. Has a daemon. Has TCP ports that can be queried. Backup unsupported.</blockquote><b>Examples:</b> NZBGet<br><br>

- <h2>type 10</h2>
    <blockquote>Application is bundled within sherpa-maintained QPKG. Static release. Has a daemon. Has TCP ports that can be queried. Backup unsupported.</blockquote><b>Examples:</b> pxehost, TrguiNG<br><br>
