Actions may be specified in any order and any number of times, but the order they will be processed by **sherpa** is shown below:

|action|package class|processing order
| :-- |:--:|:--:
`reassign`|all|first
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
`restart`|dependents|last

Example:

```
sherpa uninstall sab start sab restore sab backup sab
```
Translates to:

`SABnzbd` will be backed-up, then uninstalled, then fail to restore and fail to start, because it's no-longer installed.

Example:

```
sherpa restart sab restore sab reinstall sab
```
Translates to:

`SABnzbd` will be reinstalled, its previously saved configuration restored (if one existed), and the restart will be ignored (as SABnzbd was already restarted during both the reinstall and the restore actions).
