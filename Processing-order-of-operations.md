Actions may be specified in any order and any number of times, but the order they will be processed by **sherpa** is shown below:

|action|package class|processing order
| :-- |:--:|:--:
`rebuild`|all|first
`reassign`|all|
`backup`|all|
`stop`|dependents|
`stop`|independents|
`uninstall`|all|
`upgrade`|independents|
`reinstall`|independents|
`install`|independents|
`restore`|independents|
~~`clean`~~|~~independents~~|skipped
`start`|independents|
`restart`|independents|
`upgrade`|dependents|
`reinstall`|dependents|
`install`|dependents|
`restore`|dependents|
`clean`|dependents|
`start`|dependents|
`restart`|dependents|
`"sign"`|all|last
