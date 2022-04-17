Actions may be specified in any order and any number of times, but the order they will be processed by **sherpa** is shown below:

|action|package class|processing order|but, this action may be removed by
| :-- |:--:|:--:|:--
`backup`|all|first|none
`stop`|dependents||none
`stop`|standalones||none
`uninstall`|all||none
`force-upgrade`|standalones||none
`upgrade`|standalones||`force-upgrade`
`reinstall`|standalones||`force-upgrade`,`upgrade`
`install`|standalones||`force-upgrade`,`upgrade`,`reinstall`
~~`restore`~~|~~standalones~~|skipped|none: action unavailable
~~`clean`~~|~~standalones~~|skipped|none: action unavailable
`start`|standalones||`force-upgrade`, `upgrade`,`install`,`reinstall`
~~`restart`~~|~~standalones~~|skipped|none: action unavailable
`force-upgrade`|dependents||none
`upgrade`|dependents||`force-upgrade`
`reinstall`|dependents||`force-upgrade`,`upgrade`
`install`|dependents||`force-upgrade`,`upgrade`,`reinstall`
`restore`|dependents||none
`clean`|dependents||none
`start`|dependents||`force-upgrade`, `upgrade`,`install`,`reinstall`
`restart`|dependents|last|`force-upgrade`, `upgrade`,`install`,`reinstall`

Example:

```
sherpa uninstall sab start sab restore sab backup sab
```
Translates to:

`SABnzbd` will be backed-up, then uninstalled, then fail to restore and fail to start.

Example:

```
sherpa restart sab restore sab reinstall sab
```
Translates to:

`SABnzbd` will be reinstalled, its previously saved configuration restored (if one existed), and the restart will be ignored (as SABnzbd was already restarted during both the reinstall and the restore actions).
