# Command List

## List of `munin-pihole-plugins` commands

Usage: `munin-pihole-plugins {OPTION [PARAMETER]}`

| Option | GNU long option | Meaning |
| --- | --- | --- |
| `-c`, `configure` | `--configure` | Display or set environment variables |
| `-h`, `help` | `--help` | Display help dialogue |
| `-i`, `install` | `--install` | Install munin-pihole-plugins |
| `-u`, `uninstall` | `--uninstall` | Uninstall munin-pihole-plugins |
| `-v`, `version` | `--version` | Display current and latest versions |

Type `--help [OPTION]` for more detailed explanations of each command

Example: `munin-pihole-plugins --help install`

## List of optional parameters for the `-i`, `install`, `--install` and `-u`, `uninstall`, `--uninstall` commands

Basic installation or uninstallation tasks can be governed by passing an optional parameter to the `--install` or `--uninstall` commands.

| Optional Install Parameter | GNU long option | Function |
| --- | --- | --- |
| `-p`, `plugins` | `--plugins` | Install and configure `munin-node`, and `munin-pihole-plugins` plugins |
| `-P`, `plugins-only` | `--plugins-only` | As above, skipping dependency satisfaction |
| `-s`, `script` | `--script` | Install the munin-pihole-plugins script |
| `-S`, `script-only` | `--script-only` | As above, skipping dependency satisfaction |
| `-w`, `webserver` | `--webserver` | Install and configure `munin`, `lighttpd` and `lighttpd-external-munin-proxy` |
| `-W`, `webserver-only` | `--webserver-only` | As above, skipping dependency satisfaction |

Example: `munin-pihole-plugins --install --plugins`

| Optional Uninstall Parameter | GNU long option | Function |
| --- | --- | --- |
| `-p`, `plugins` | `--plugins` | Uninstall `munin-node`, `munin-pihole-plugins` plugins, and related configuration |
| `-P`, `plugins-only` | `--plugins-only` | As above, skipping dependency removal |
| `-s`, `script` | `--script` | Uninstall the munin-pihole-plugins script and related configuration |
| `-S`, `script-only` | `--script-only` | As above, skipping dependency removal |
| `-w`, `webserver` | `--webserver` | Uninstall `munin`, `lighttpd`, `lighttpd-external-munin-proxy`, and related configuration |
| `-W`, `webserver-only` | `--webserver-only` | As above, skipping dependency removal |

Example: `munin-pihole-plugins --uninstall --script-only`
