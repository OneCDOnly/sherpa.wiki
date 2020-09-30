## Q. After NAS bootup, why are my **sherpa** apps not starting in App Center?

## A. Oh, but they are. ;)

### The cause:

The App Center UI doesn't automatically refresh itself if an icon has its state changed externally.

### The solution:

Either close the App Center and reopen it, or else click the refresh button near the top-right of the App Center window, shown here in the red box:

![app center refresh button](images/app_center_refresh_button.png)

It can take several minutes for all your QPKGs to load and apps are only started one-at-a-time. If you're using a slow NAS, you'll need to be patient. Keep refreshing that page. Each app will gradually show as started and enabled.

### Details:

A disabled and stopped app appears with a greyed-out icon in your local App Center UI, like this:

![SABnzbd greyed out](images/SABnzbd_icon_gray.gif)

Each **sherpa** QPKG reverts to a disabled state when the NAS powers-off or reboots.

If you've just started your NAS, logged into QTS and checked the icons for your sherpa-installed QPKGs and they show as disabled, it means they haven't been started ... *yet*.

When the NAS boots, each of your sherpa packages are started automatically. The last thing that happens after a package starts successfully is the icon is enabled again - which means it changes back to the colourful version:

![SABnzbd](images/SABnzbd_icon.gif)

But, there's no way I can trigger the App Center to refresh its display from within each QPKG service script, so you must refresh the display yourself.
