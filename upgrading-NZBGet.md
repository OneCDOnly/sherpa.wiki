![Static Badge](https://img.shields.io/badge/page_status-live-green?style=for-the-badge)

There's a new developer-created QPKG for the [current NZBGet fork](https://github.com/nzbgetcom/nzbget), and sherpa will now manage this one instead of the native sherpa QPKG. This means we'll have access to the latest NZBGet version, and all the new features and bugfixes contained-within.

The notes shown below are only required if you're upgrading from the sherpa NZBGet QPKG to the new developer QPKG. If you didn't have NZBGet installed before, it's safe to ignore all this and install NZBGet in the usual way.

> [!NOTE]
> The final sherpa QPKG version is `240426` and the new developer's QPKG version is `24.0`.

> [!WARNING]
> The downside is the new QPKG service-script contains only the standard init functions. So, the `backup`, `restore`, `clean`, `status`, etc... functions are no-longer available. Not a big deal. :)

> [!CAUTION]
> A bigger deal is the `config.ini` from the original NZBGet has several settings incompatible with the new QPKG, so you'll need to setup the new NZBGet application from-scratch.
>
> We'll backup (and restore) the original settings file `config.ini` anyway so it can be used as a reference. The new QPKG settings file is called `nzbget.conf` and has the same structure as `config.ini`.

> [!IMPORTANT]
> Due-to differences between the old and new QPKGs, upgrading to the new QPKG requires some manual work. Removal of the existing NZBGet QPKG **cannot** be done with sherpa.
>
> Suggest waiting until your NZBGet download queue is empty before upgrading.

When you're ready, follow the commands below:

1. First, backup the original settings file, then uninstall the existing NZBGet QPKG:
```
/etc/init.d/nzbget.sh backup;
/etc/init.d/nzbget.sh stop;
$(getcfg NZBGet Install_Path -f /etc/config/qpkg.conf)/.uninstall.sh;
rmcfg NZBGet -f /etc/config/qpkg.conf;
```
2. Now, install the new NZBGet QPKG:
```
sherpa install nzbget;
```
3. Then, restore the original settings file:
```
cd $(getcfg NZBGet Install_path -f /etc/config/qpkg.conf)/nzbget;
tar -zvxf $(getcfg SHARE_DEF defVolMP -f /etc/config/def_share.info)/.qpkg_config_backup/NZBGet.config.tar.gz './config.ini';
```
4. That's all!

From here, you'll need to configure the new QPKG via the web UI. It should be available on port 6789.

> [!TIP]
> Use the restored `config.ini` file if you need to refer to your previous settings.

If you have any issues transferring to the new QPKG, I'm here to help. [Create a new issue](https://github.com/OneCDOnly/sherpa/issues/new), and we'll fix it together. 🤓
