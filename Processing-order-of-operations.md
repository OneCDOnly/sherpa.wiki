Actions may be specified in any order and any number of times, but the order they will be processed by **sherpa** is shown below:

|action|package class|processing order
| :-- |:--:|:--:
`rebuild`|all|first
`reassign`|all|
`download`|all|
`backup`|all|
`stop`|dependents|
`stop`|standalones|
`uninstall`|all|
`upgrade`|standalones|
`reinstall`|standalones|
`install`|standalones|
`restore`|standalones|
~~`clean`~~|~~standalones~~|skipped
`start`|standalones|
`restart`|standalones|
`upgrade`|dependents|
`reinstall`|dependents|
`install`|dependents|
`restore`|dependents|
`clean`|dependents|
`start`|dependents|
`restart`|dependents|
`"sign"`|all|last
