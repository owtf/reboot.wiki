Reboot uses a class-based hierarchy for defining a plugin.

# Overview

```
                  +----------------+
                  |                |
                  | ExternalPlugin |
                  |                |
                  +----------------+
                          ^
                          |
       +------------------+-------------------+
       |                  |                   |
+------+-------+ +--------+----------+ +------+--------+ +------------+
|              | |                   | |               | |            |
| ActivePlugin | | SemiPassivePlugin | | PassivePlugin | | GrepPlugin |
|              | |                   | |               | |            |
+--------------+ +-------------------+ +---------------+ +------------+
```

# ExternalPlugin

## Methods

+ ``execute(self, command)``
    + ``command`` (string) command to be executed.
    + return (string) result of the command (stdout & stderr)