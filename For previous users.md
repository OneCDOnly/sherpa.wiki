Things are a little different now that **sherpa** is a QPKG. It's much faster and easier to use, but will require you to do things a little differently.

  * No-need to change into `/share/Public` (or **any** directory in-fact) before running sherpa. It works no-matter which directory you're in.

  * Just login via SSH and type "sherpa". No file extension (".sh") needed anymore.

  * But you now need to specify an "action" before presenting a package name to **sherpa**. This is because multiple packages (each with different actions) can be installed at-once. [read more](Q.-Multiple-action❓-What's-that❓)

Example: to upgrade SickChill, type this:
```
sherpa upgrade sc
```
You also won't need the old `sherpa.sh` script file anymore, so delete that one.
