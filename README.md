![](https://i.imgur.com/kK2dWjM.gif)

Go to a path and run this

It will open [rofi](https://github.com/davatorium/rofi) with directories and files

Both sorted by modification date

Directories first then files

Since it's rofi you can filter

There's a ".." to go to the parent path

Selecting a file outputs the path to stdout

You can use it like this:

```
function o
  # Run openfile.py and get a path
  set p (python ~/code/openfile/openfile.py)

  # Check if path exists
  if test -n "$p"
    # Resolve symlinks
    set resolved (readlink -f "$p")

    # Check if directory or file
    if test -d "$resolved"
      cd "$resolved"
    else
      code "$resolved"
    end
  end
end
```

That is a fish alias to open something with vscode.

---

It accepts an optional argument which sets the DEPTH.

The depth determines how deep into subdirectories it checks for files.

Its default is 2.
---

## Flow

It works with [flow](https://github.com/neurocyte/flow) too.

When run from inside flow (it detects the `FLOW_SOCKET` env var that flow sets),
selecting a file runs `flow --no-wait <file>` instead of printing the path,
so the file opens in the flow instance that launched it.

Force it on or off with `--flow` / `--no-flow`.

Ways to launch it from flow:

- Open a terminal panel (``ctrl+` ``) and run `openfile` there.
- Or bind a key (run "Edit keybindings", which writes `~/.config/flow/keys/flow.json`):

```
{
    "settings": { "inherit": "<<builtin>>", },
    "project": {
        "press": [
            [["ctrl+o", "Open file with rofi"], ["shell_execute_log", "openfile", "--dir={{project}}"]]
        ]
    }
}
```

Use `shell_execute_log`, not `shell_execute_detached`: detached commands don't get `FLOW_SOCKET`,
so the script wouldn't know which flow to send the file to.

Other options:

- `-d, --dir DIR` start directory (default: current directory)
- `depth` positional, as before
