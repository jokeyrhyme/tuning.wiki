## configuration file

For the example "Alice" user, `tuning` automatically reads (depending on the platform):

- Linux: /home/alice/.config/tuning/tuning.toml
- macOS: /Users/Alice/Library/Preferences/tuning/tuning.toml
- Windows: C:\Users\Alice\AppData\Roaming\tuning\tuning.toml

## jobs

### command

inspired by: https://docs.ansible.com/ansible/latest/modules/command_module.html#command-module

```toml
[[job]]
type = "command"
argv = [""]
chdir = ""
command = ""
creates = ""
removes = ""
```

### file

inspired by: https://docs.ansible.com/ansible/latest/modules/file_module.html#file-module

```toml
[[job]]
type = "file"
src = ""
path = ""
state = "link"
```

### git

inspired by: https://docs.ansible.com/ansible/latest/modules/git_module.html#git-module

```toml
[[job]]
type = "git"
dest = ""
repo = ""
version = "master"
```