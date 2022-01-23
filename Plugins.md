For a working example checkout my personal [dotfiles](https://github.com/jcwillox/dotfiles) repo.

## Link

## Create

| Option | Type          | Description                                                        |
| ------ | ------------- | ------------------------------------------------------------------ |
| mode   | `int\|string` | Unix file mode to use for creating the directories (default: 0777) |

## Clean

| Option    | Type      | Description                                                                     |
| --------- | --------- | ------------------------------------------------------------------------------- |
| force     | `boolean` | Remove dead links even if they do not point to a file in the dotfiles directory |
| recursive | `boolean` | Recursively search for dead links                                               |

## Shell

| Option     | Type     | Description                                                                                                                        |
| ---------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `desc`       | `string` | A message describing the command                                                                                                   |
| `command`    | `string` | **Required**: the command to run                                                                                                                 |
| `shell`      | `bool`   | Run command in the user's shell, otherwise it will directly run the executable (default: true)                                     |
| `stdin`      | `bool`   | Enable reading from standard input (default: true)                                                                                 |
| `stdout`     | `bool`   | Enable writing to standard output (default: true)                                                                                  |
| `stderr`     | `bool`   | Enable writing to standard error (default: true)                                                                                   |
| `sudo`       | `bool`   | Run the command using sudo if necessary and allowed                                                                                |
| `try_sudo`  | `bool`   | Run the command using sudo if possible otherwise run as a normal user                                                              |
| `max_lines` | `int`    | Use a fixed number of output lines for a command, it will automatically scroll the output ensuring it never uses more than n lines |

## If

## Package

This plugin allows you to install packages using your systems package manager, it will check if the package is up-to-date before requesting `sudo` access to install it.
You can specify the package manager to use for each package, if that package manager is not available then nothing will happen.

```yaml
# will attempt to use whatever package manager is available on the system, when none is specified.
- package: bat

- package:
    # will install `progress` only if the `apt` package manager is available.
    - apt: progress

    # the pip package has a different name on alpine which uses `apk` only one of these will run
    # if both managers are present then the first match will be used.
    - apt: python3-pip
      apk: py3-pip

# you can specify multiple packages as a list
- package:
    - bat
    - exa
    # or limit them to a specific package manager
    - apt:
        - hyperfine
        - pastel
```

## Git

## Download

## Group

## SharkDP


