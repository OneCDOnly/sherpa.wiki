![Static Badge](https://img.shields.io/badge/status-under%20unconstruction%2C%20please%20ignore-orange?style=for-the-badge)

Good news! There's a new developer-created QPKG for the [current NZBGet fork](https://github.com/nzbgetcom/nzbget), and sherpa will offer this one instead of the native sherpa QPKG. This means we'll have access to the latest NZBGet version and all the new features and bugfixes contained-within.

The downside is the new QPKG service-script contains only the standard init functions. So, the `backup`, `restore`, `clean`, `status`, etc... functions are no-longer available. Not a big deal. :)

To upgrade from the sherpa NZBGet QPKG requires some manual work. Suggest waiting until your download queue is empty before upgrading.

When you're ready, follow the commands below.

First, the original sherpa NZBGet QPKG must be backed-up and uninstalled:

```
/etc/init.d/nzbget.sh backup;
/etc/init.d/nzbget.sh stop;
$(getcfg NZBGet Install_Path -f /etc/config/qpkg.conf)/.uninstall.sh;
rmcfg NZBGet -f /etc/config/qpkg.conf;
```
Now, install the new NZBGet QPKG, then deactivate it:
```
sherpa install nzbget
sherpa stop nzbget
```
Then, restore the configuration file:
```
cd $(getcfg NZBGet Install_path -f /etc/config/qpkg.conf)/nzbget
tar -zvxf $(getcfg SHARE_DEF defVolMP -f /etc/config/def_share.info)/.qpkg_config_backup/NZBGet.config.tar.gz './config.ini'
mv nzbget.conf nzbget.conf.orig && mv config.ini nzbget.conf
```
Finally, start NZBGet:
```
sherpa start nzbget
```
