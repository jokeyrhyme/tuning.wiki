## configuration file

For the example "Alice" user, `tuning` automatically reads (depending on the platform):

- Linux: /home/alice/.config/tuning/tuning.toml
- macOS: /Users/Alice/Library/Preferences/tuning/tuning.toml
- Windows: C:\Users\Alice\AppData\Roaming\tuning\tuning.toml

## jobs

### file

```toml
[[job]]
type = "file"
src = ""
path = ""
state = "link"
```

### git

```toml
[[job]]
type = "git"
dest = ""
repo = ""
version = "master"
```