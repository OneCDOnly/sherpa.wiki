Things are a little different now that **sherpa** is a QPKG. It's much faster and easier to use, but will require you to do things a little differently.

  * No-need to change into `/share/Public` (or **any** directory in-fact) before running **sherpa**. It works no-matter which directory you're in.

  * Just login via SSH and type "sherpa". No file extension (".sh") needed anymore.

  * But you now need to specify an "action" before presenting a package name to **sherpa**. This is because multiple packages (each with different actions) can be installed at-once. [Read more](Q.-Multiple-action❓-What's-that❓)

Example: to upgrade Medusa, type this:
```
sherpa upgrade medusa
```

  * The **sherpa** QPKG is fully compatible with all QPKGs installed via the **sherpa** script. No-need to reinstall everything.

  * The management script is auto-updating! Forget all that cloning and manually downloading new script versions with `curl`.

  * You also won't need the `sherpa.sh` file anymore, so it's OK to delete it.
