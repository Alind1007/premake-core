Checks the target operating system against a particular identifier or tag.
See [os.getSystemTags](os.getSystemTags.md) for documentation about OS tags.

### Examples ###
```lua
print("iOS: " .. tostring(os.istarget("ios")))
print("Mobile: " .. tostring(os.istarget("mobile")))
print("Desktop: " .. tostring(os.istarget("desktop")))
```

### See Also ###
[os.ishost](os.ishost.md)
[os.target](os.target.md)
[os.getSystemTags](os.getSystemTags.md)

### Availability ###

Premake 5.0.0 alpha 12 or later.

