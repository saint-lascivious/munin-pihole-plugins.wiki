# Advanced Install

## Optional installation parameters
* List of optional parameters for the `-i`, `install`, `--install` command

Basic installation or uninstallation tasks can be governed by passing an optional parameter to the `--install` command.

Usage: `munin-pihole-plugins --install [OPTION]`

| Optional Install Parameter | GNU long option | Function |
| --- | --- | --- |
| `-p`, `plugins` | `--plugins` | Install and configure `munin-node`, and `munin-pihole-plugins` plugins |
| `-P`, `plugins-only` | `--plugins-only` | As above, skipping dependency satisfaction |
| `-s`, `script` | `--script` | Install the munin-pihole-plugins script |
| `-S`, `script-only` | `--script-only` | As above, skipping dependency satisfaction |
| `-w`, `webserver` | `--webserver` | Install and configure `munin`, `lighttpd` and `lighttpd-external-munin-proxy` |
| `-W`, `webserver-only` | `--webserver-only` | As above, skipping dependency satisfaction |

Example: `munin-pihole-plugins --install --plugins`

[next_page]: Uninstall
[previous_page]: Install
* [Next Page: Uninstall][next_page]
* [Previous Page: Install][previous_page]
