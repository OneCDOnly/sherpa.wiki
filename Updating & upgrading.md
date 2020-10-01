When packages are available for upgrade, you'll see a notification like this when you run **sherpa**:

![screenshot of upgrade notification](images/packages-upgradable-screenshot.png)

  * To upgrade one or more packages, use the `--upgrade` action followed by the package names. Example: to upgrade Transmission and Mylar3:
```
sherpa --upgrade transmission mylar3
```
  * To upgrade all installed packages (and the packaged applications), use the `--upgrade-all` action instead. No-need to specify any packages with this one:
```
sherpa --upgrade-all
```
