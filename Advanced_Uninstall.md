# Advanced Uninstall
* Usage: munin-pihole-plugins {--uninstall [PARAMETER]}

| Option | GNU long option | Function |
| --- | --- | --- |
| `-u`, `uninstall` | `--uninstall` | Uninstall munin-pihole-plugins |

Completely uninstall munin-pihole-plugins, you will be asked if you want to uninstall any dependencies that munin-pihole-plugins may have installed.

Takes an optional parameter to uninstall just that component.

| Optional Uninstall Parameter | GNU long option | Function |
| --- | --- | --- |
| `-p`, `plugins` | `--plugins` | Uninstall `munin-node`, `munin-pihole-plugins` plugins, and related configuration |
| `-P`, `plugins-only` | `--plugins-only` | As above, skipping dependency removal |
| `-s`, `script` | `--script` | Uninstall the munin-pihole-plugins script and related configuration |
| `-S`, `script-only` | `--script-only` | As above, skipping dependency removal |
| `-w`, `webserver` | `--webserver` | Uninstall `munin`, `lighttpd`, `lighttpd-external-munin-proxy`, and related configuration |
| `-W`, `webserver-only` | `--webserver-only` | As above, skipping dependency removal |

Example: `munin-pihole-plugins --uninstall --script`

[next_page]: Help
[previous_page]: Uninstall
* [Next Page: Help][next_page]
* [Previous Page: Uninstall][previous_page]
