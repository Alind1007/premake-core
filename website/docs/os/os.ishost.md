Returns `true` if the operating system running Premake matches the given identifier or [tag](os.getSystemTags.md), and `false` otherwise.
Unlike [os.istarget](os.istarget.md), this checks the host even when `--os` selects a different target.

### Examples ###

On a Linux host, the host check stays `true` even when generating for Windows:

```lua
print("Linux host: " .. tostring(os.ishost("linux")))
```

### See Also ###

* [os.host](os.host.md)
* [os.istarget](os.istarget.md)
