Some mods may implement a custom updating program and don't want ModManager to check for updates.

This can be done by setting a value in `fabric.mod.json`:
```
"custom": {
    "modmanager": {
        "disable-checking": true
    }
}
```