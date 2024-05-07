![Static Badge](https://img.shields.io/badge/page_status-live-green?style=for-the-badge)

Actions may be specified in any order and any number of times, but the order they will be processed by **sherpa** is shown below:

|action|package class|processing order
| :-- |:--:|:--:
`status`|all|first
`rebuild`|all|
`reassign`|all|
`stop`|dependents|
`backup`|dependents|
`disable`|dependents|
`uninstall`|dependents|
`stop`|independents|
`backup`|independents|
`disable`|independents|
`uninstall`|independents|
`upgrade`|independents|
`reinstall`|independents|
`install`|independents|
`enable-auto-upgrade`|independents|
`disable-auto-upgrade`|independents|
`restore`|independents|
`clean`|independents|
`enable`|independents|
`restart`|independents|
`start`|independents|
`sign`|independents|
`upgrade`|dependents|
`reinstall`|dependents|
`install`|dependents|
`enable-auto-upgrade`|dependents|
`disable-auto-upgrade`|dependents|
`restore`|dependents|
`clean`|dependents|
`sign`|dependents|
`enable`|dependents|
`restart`|dependents|
`start`|dependents|last
