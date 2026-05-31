![Static Badge](https://img.shields.io/badge/page_status-live-green?style=for-the-badge)

* When packages are available for upgrade, you'll see a notification like this:

![screenshot of upgrade notification](images/packages-upgradable-screenshot.png)

  * To upgrade one-or-more packages, use the `upgrade` action followed by the package names. Example: to upgrade Medusa and NZBGet:
```
sherpa upgrade medusa nzbget
```

  * To upgrade all upgradable packages, use the `upgrade` action followed by the `upgradable` package group. Example:
```
sherpa upgrade upgradable
```
... or, use the even shorter:
```
sherpa upgrade new
```
... it does the same thing.

If your Python and/or Perl installation and modules require upgrading, this will occur automatically the next time you run a `fix` operation:
```
sherpa fix
```

  * Updating a packaged application is easy - just restart it via its App Center icon. Clicking 'stop' then 'start' will force an application update. But, if you've disable auto-upgrades, a manual can be performed like this:
```
sherpa update medusa sabnzbd
```
