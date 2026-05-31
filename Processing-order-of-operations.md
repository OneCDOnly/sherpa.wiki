![Static Badge](https://img.shields.io/badge/page_status-live-green?style=for-the-badge)

Actions may be specified in any order and any number of times, but the order they will be processed by **sherpa** is shown below:

|action|package class|processing order
| :-- |:--:|:--:
`status`|all|first
`rebuild`|all|
`reassign`|all|
`stop`/`deactivate`|dependents|
`disable-auto-upgrade`|dependents|
`backup`|dependents|
`disable`|dependents|
`uninstall`|dependents|
`stop`/`deactivate`|independents|
`disable-auto-upgrade`|independents|
`backup`|independents|
`disable`|independents|
`uninstall`|independents|
`sign`|independents|
`upgrade`|independents|
`reinstall`|independents|
`install`|independents|
`restore`|independents|
`enable-auto-upgrade`|independents|
`clean`|independents|
`update`|independents|
`enable`|independents|
`restart`/`reactivate`|independents|
`start`/`activate`|independents|
`sign`|dependents|
`upgrade`|dependents|
`reinstall`|dependents|
`install`|dependents|
`restore`|dependents|
`enable-auto-upgrade`|dependents|
`clean`|dependents|
`update`|dependents|
`enable`|dependents|
`restart`/`reactivate`|dependents|
`start`/`activate`|dependents|last
