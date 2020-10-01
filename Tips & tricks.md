Something a little more involved:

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
