Actions may be specified in any order and any number of times, but the order they will be processed by **sherpa** is shown below:

|action|package class|processing order|but, this action may be removed by
| :-- |:--:|:--:|:--
`backup`|all|first|none
`stop`|dependants||none
`stop`|independents||none
`uninstall`|all||none
`force-upgrade`|independents||none
`upgrade`|independents||`force-upgrade`
`reinstall`|independents||`force-upgrade`,`upgrade`
`install`|independents||`force-upgrade`,`upgrade`,`reinstall`
~~`restore`~~|~~independents~~|skipped|none: action unavailable
`start`|independents||`force-upgrade`, `upgrade`,`install`,`reinstall`
~~`restart`~~|~~independents~~|skipped|none: action unavailable
`force-upgrade`|dependants||none
`upgrade`|dependants||`force-upgrade`
`reinstall`|dependants||`force-upgrade`,`upgrade`
`install`|dependants||`force-upgrade`,`upgrade`,`reinstall`
`restore`|dependants||none
`start`|dependants||`force-upgrade`, `upgrade`,`install`,`reinstall`
`restart`|dependants|last|`force-upgrade`, `upgrade`,`install`,`reinstall`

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
