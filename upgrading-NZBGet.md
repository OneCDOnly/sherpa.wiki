![Static Badge](https://img.shields.io/badge/status-under%20unconstruction%2C%20please%20ignore-orange?style=for-the-badge)

Good news! There's a new developer-created QPKG for the [current NZBGet fork](https://github.com/nzbgetcom/nzbget). To upgrade from the sherpa NZBGet QPKG requires some manual work. Suggest waiting until your download queue is empty before upgrading.

When you're ready, follow the commands below.

First, the original sherpa NZBGet QPKG must be backed-up and uninstalled:

```
/etc/init.d/nzbget.sh backup;
/etc/init.d/nzbget.sh stop;
$(getcfg NZBGet Install_Path -f /etc/config/qpkg.conf)/.uninstall.sh;
rmcfg NZBGet -f /etc/config/qpkg.conf;
```
Now, let's install the new NZBGet QPKG:
```
sherpa install nzbget
```
