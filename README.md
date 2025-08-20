# HTB CTF - Try Out - 2024 - Misc: Locked away challenge

> A test! Getting onto the team is one thing, but you must prove your skills to be chosen to represent the best of the best. They have given you the classic - a restricted environment, devoid of functionality, and it is up to you to see what you can do. Can you break open the chest? Do you have what it takes to bring humanity from the brink?

## Overview
Upon spinning up the docker container, you retrieve a `nc` (netcat) command to the ip and port. Firing that command in the terminal presents the following message:

```
.____                  __              .___    _____
|    |    ____   ____ |  | __ ____   __| _/   /  _  \__  _  _______  ___.__.
|    |   /  _ \_/ ___\|  |/ // __ \ / __ |   /  /_\  \ \/ \/ /\__  \<   |  |
|    |__(  <_> )  \___|    <\  ___// /_/ |  /    |    \     /  / __ \\___  |
|_______ \____/ \___  >__|_ \\___  >____ |  \____|__  /\/\_/  (____  / ____|
        \/          \/     \/    \/     \/          \/             \/\/

The chest lies waiting...
```

Reviewing the source code, we can see that we're checking input against a blacklist of words:

```py
blacklist = [
    'import', 'os', 'sys', 'breakpoint',
    'flag', 'txt', 'read', 'eval', 'exec',
    'dir', 'print', 'subprocess', '[', ']',
    'echo', 'cat', '>', '<', '"', '\'', 'open'
]
```

The entered command will actually be passed into an `exec()` call, so we could try commands that are not in the blacklist.

```py
exec(command)
```

Enter anything like `hi` and you get:

```
You have been locked away...
```

and the connection terminates. Yet if you enter anything from the blacklist, you get:

```
Invalid command!
The chest lies waiting...
```

There is also the `open_chest` function that the author probably wants us to use:

```py
def open_chest():
    with open('flag.txt', 'r') as f:
        print(f.read())
```

We cannot call it directly, because `open` is part of the blacklist, so we first need to clear the blacklist.

Let's script this in order to retrieve the entire flag. We can do so by using the `socket` python module.

## How to run
Run via `HOST=1.1.1.1 PORT=11111 uv run python main.py` and provide `HOST` and `PORT`:

```
HOST=1.1.1.1 PORT=11111 uv run python main.py
```

You can probably skip `uv` alltogether if you want and run with `python` directly.

## Dependencies

None 🎉
