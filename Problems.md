![Static Badge](https://img.shields.io/badge/page_status-live-green?style=for-the-badge)

This will happen from time-to-time as the environment changes. If it's not shown in [Known issues](Known-issues) then you may have found something new, so please add to [this thread](https://community.qnap.com/t/qpkg-sherpa-a-mini-package-manager-cli/1081) with the details of the problem you encountered. Diagnose where you can and provide a solution if you're able. The functions in this script are a community effort. ;)

Sometimes, the debug log will be required. You can view this with:
```
sherpa log
```
Or run the installer in debug-mode to see it realtime. e.g.:
```
sherpa install SABnzbd debug
```
To view information about your NAS and environment:
```
sherpa about
```
And a little more can be seen with:
```
sherpa about-all
```
To upgrade your sherpa QPKGs to the latest versions available:
```
sherpa upgrade new
```
This option will install any additional QPKGs or IPKGs to support any sherpa-installed applications present on your NAS:
```
sherpa fix
```
