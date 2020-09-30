## Q. "Multi-action"? What's that?

## A. Something that's not been done before.

**sherpa** is the first multi-action CLI package manager.

This means it's possible to run it once, and have it process several different packages, and perform completely separate operations on each or all of them. You can even perform several operations on the same application!

The basic syntax is:
```
sherpa [actions] [packages] [options]
```

So, process all `packages` with the specified `action` until a new `action` is reached.

Example: to install `SABnzbd` and `LazyLibrarian`, type:
```
sherpa --install SABnzbd LazyLibrarian
```
Easy!

Another example: to install `SABnzbd` and `LazyLibrarian` and also uninstall `NZBGet`, type:
```
sherpa --install SABnzbd LazyLibrarian --uninstall NZBGet
```

Say you wanted to backup and upgrade the `SABnzbd` app:
```
sherpa --backup SABnzbd --upgrade SABnzbd
```

Or something a little more involved:
```
sherpa --restart LazyLibrarian NZBGet --upgrade Transmission Mylar3 --install SickGear --restart nzbToMedia
```

Each of the `actions` shown above is preceded by `--`, but this is optional. The following is also acceptable syntax:
```
sherpa restart LazyLibrarian NZBGet upgrade Transmission Mylar3 install SickGear restart nzbToMedia
```

Package abbreviations can also be used. Let's shorten all those package names to:
```
sherpa restart ll nzbg upgrade trans my install sg restart nzb2
```


For a list of all actions, see: [Actions](Actions), or type:
```
sherpa actions
```

For a list of package abbreviations, see: [Package Abbreviations](Package-Abbreviations), or type:
```
sherpa abs
```

