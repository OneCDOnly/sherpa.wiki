  * Sometimes, installations of OpenWRT can become "difficult" to work with. So, Entware can also be reinstalled, but this should only be used as a last resort. Using `sherpa reinstall entware` will force **sherpa** to uninstall your existing Entware QPKG, then install a new one. **Note:** OpenWRT will be reverted back to default, and only the IPKs required to support your installed **sherpa** apps will be installed. All **sherpa** QPKGs that depend on Entware will be stopped first, then started again after the reinstallation is complete.

  * **sherpa** is incompatible with Optware-NG as it's missing a few required packages.

  * All the latest issues can be seen here: [https://github.com/OneCDOnly/sherpa/issues](https://github.com/OneCDOnly/sherpa/issues)

