Reboot uses a class-based hierarchy for defining a plugin.

# Overview

Plugins are expected to return a list of dicts. A sample list might look like this

```
[{
    "type": "suggested_command_box",
    "args": {
        "command": "python3 sqlmap.py -u some_url.com --data 'some_parameters'",
        "header": "Command to run sqlmap"
    }
}, {
    "type": "vulnerability_search_box",
    "args": {
        "search_str": "ASPX"
    }
}]
```

This list is stored in the database as plugin output in the JSON form. When the interface wants to render this plugin output, a method of reporter is searched using the `type` parameter and the `args` are passed to it. A call something like

```
output_html = ''
for item in plugin_output:
    output_html += getattr(reporter, item["type"])(**item["args"])
return(output_html)
```

The final html of this output is a combination of a command box and vulnerability search box in the same order.

# Hierarchy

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