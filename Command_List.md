# Command List
* List of `munin-pihole-plugins` commands

## Basic Command List
* Usage: `munin-pihole-plugins {OPTION [PARAMETER]}`

| Option | GNU long option | Function |
| --- | --- | --- |
| `-c`, `checkout` | `--checkout` | [Change munin-pihole-plugins branch](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Command_List#-c-checkout---checkout) |
| `-C`, `configure` | `--configure` | [Display or set environment variables](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Command_List#-C-configure---configure) |
| `-d`, `debug` | `--debug` | [Install and run the debug plugin](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Command_List#-d-debug---debug) |
| `-h`, `help` | `--help` | [Display help dialogue](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Command_List#-h-help---help) |
| `-i`, `install` | `--install` | [Install munin-pihole-plugins](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Command_List#-i-install---install) |
| `-r`, `restart` | `--restart` | [Restart munin-pihole-plugins services](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Command_List#-r-restart---restart) |
| `-s`, `show` | `--show` | [Display GNU GPLv3 license information](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Command_List#-s-show---show) |
| `-u`, `uninstall` | `--uninstall` | [Uninstall munin-pihole-plugins](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Command_List#-u-uninstall---uninstall) |
| `-v`, `version` | `--version` | [Display current and latest versions](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Command_List#-v-version---version) |

Type `munin-pihole-plugins --help [OPTION]` for more detailed explanations of each command

Example: `munin-pihole-plugins --help --install`

## Expanded Command List
### `-c`, `checkout`, `--checkout`
* Usage: `munin-pihole-plugins {--checkout [BRANCH]}`

| Option | GNU long option | Function |
| --- | --- | --- |
| `-c`, `checkout` | `--checkout` | Change munin-pihole-plugins branch |

Shortcut command to (re)install `munin-pihole-plugins` using the selected branch. Branches available for selection are `development` and `master`.

Example: `./munin-pihole-plugins --checkout development`

### `-C`, `configure`, `--configure`
* Usage: `munin-pihole-plugins {--configure [RESET_ALL]|[VARIABLE [VALUE]]}`

| Option | GNU long option | Function |
| --- | --- | --- |
| `-C`, `configure` | `--configure` | Display or set environment variables |

Display a full list of environment variables used by the munin-pihole-plugins script, and their current values. These variables and this command can be used to customise various aspects of the munin-pihole-plugins script's operation.

Takes an optional parameter in the form of a munin-pihole-plugins environment variable to list the value of that variable alone.

Example: `munin-pihole-plugins --configure INSTALL_PLUGINS`

Takes an optional value for a munin-pihole-plugins environment variable to set the value of that variable. If the optional value passed is `RESET`, the corresponding environment variable will be reset to its default value. This functionality is only available if the munin-pihole-plugins script is found to exist within [SCRIPT_DIR](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Configuration#script_dir).

Examples: `munin-pihole-plugins --configure DNS_SERVER 127.0.0.1`

          `munin-pihole-plugins --configure DNS_SERVER RESET`

Takes an optional parameter in the form of `RESET_ALL` to restore all munin-pihole-plugins environment variables to their default values. Again, this functionality is only available if the munin-pihole-plugins script is found to exist within [SCRIPT_DIR](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Configuration#script_dir), whereby it's considered "installed".

Example: `munin-pihole-plugins --configure RESET_ALL`

### `-d`, `debug`, `--debug`
* Usage: `munin-pihole-plugins {--debug}`

| Option | GNU long option | Function |
| --- | --- | --- |
| `-d`, `debug` | `--debug` |  -d, debug | Install and run the debug plugin |

Install and run the debug plugin to examine the current plugin environment. The plugin is executed once using `munin-run` and then removed afterwards.

Note: This plugin does not configure or produce any graph.

Example: `munin-pihole-plugins --debug`

### `-h`, `help`, `--help`
* Usage: `munin-pihole-plugins --help {OPTION[PARAMETER]}`

| Option | GNU long option | Function |
| --- | --- | --- |
| `-h`, `help` | `--help` | Display help dialogue |

Display simple or detailed munin-pihole-plugins help information.

Type `munin-pihole-plugins --help {OPTION [PARAMETER]}` for more detailed explanations of each command.

Example: `munin-pihole-plugins --help --install --plugins`

### `-i`, `install`, `--install`
* Usage: `munin-pihole-plugins {--install [PARAMETER]}`

| Option | GNU long option | Function |
| --- | --- | --- |
| `-i`, `install` | `--install` | Install munin-pihole-plugins |

Install and configure Munin monitoring server software (default: true), client software (default: true), selected munin-pihole-plugins plugins (default: all) and install a copy of the munin-pihole-plugins script (default: true) to a selected directory (default: /usr/local/bin).

The munin-pihole-plugins script will self update (default: true) before install if a newer version of the munin-pihole-plugins script is available.

You can run the installation again at any time afterwards to update the munin-pihole-plugins script and plugins, optionally selecting which plugins to install using the [PLUGIN_LIST](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Configuration#plugin_list) variable.

Example: `munin-pihole-plugins --install`

For more options, see: [Advanced Install](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Advanced_Install#advanced-install).

### `-r`, `restart`, `--restart`
* Usage: `munin-pihole-plugins {--restart [PARAMETER]}`

| Option | GNU long option | Function |
| --- | --- | --- |
| `-r`, `restart` | `--restart` | Restart munin-pihole-plugins services |

Restart any/all services relevant to munin-pihole-plugins.

The list of services to restart is governed by the states of the [INSTALL_*](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Configuration#install_plugins) environment/external configuration variables, all of which default "true".

Takes an optional parameter to restart only those services involved with that munin-pihole-plugins component.

| Optional Parameter | GNU long parameter | Function |
| --- | --- | --- |
| `-p`, `plugins` | `--plugins` | Restart the munin-node service |
| `-w`, `webserver` | `--webserver` | Restart both the munin and lighttpd services |

Example: `munin-pihole-plugins --restart`


### `-s`, `show`, `--show`
* Usage: `munin-pihole-plugins {--show OPTION}`

| Option | GNU long option | Function |
| --- | --- | --- |
| `-s`, `show` | `--show` | Display GNU GPLv3 license information |

| Option | GNU long option | Function |
| --- | --- | --- |
| -c, conditions | `--conditions` | Show [GNU GPLv3 licensing conditions](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/License#terms-and-conditions) |
| -g, gnu-gpl | `--gnu-gpl` | Show [full GNU GPL v3 license text](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/License#gnu-general-public-license) (less/more terminal paginator required) |
| -l, liability | `--liability` | Show [liability definition](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/License#16-limitation-of-liability) |
| -w, warranty | `--warranty` | Show [warranty information](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/License#15-disclaimer-of-warranty) |

Example: `munin-pihole-plugins --show --warranty`

### `-u`, `uninstall`, `--uninstall`
* Usage: munin-pihole-plugins {--uninstall [PARAMETER]}

| Option | GNU long option | Function |
| --- | --- | --- |
| `-u`, `uninstall` | `--uninstall` | Uninstall munin-pihole-plugins |

Completely uninstall munin-pihole-plugins, you will be asked if you want to uninstall any dependencies that munin-pihole-plugins may have installed.

Example: `munin-pihole-plugins --uninstall`

For more options, see: [Advanced Uninstall](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Advanced_Uninstall#advanced-uninstall).

### `-v`, `version`, `--version`
* Usage: `munin-pihole-plugins {--version}`

| Option | GNU long option | Function |
| --- | --- | --- |
| `-v`, `version` | `--version` | Display current and latest versions |

Display the current munin-pihole-plugins script version, and compare it to the latest munin-pihole-plugins script version.

An additional notification will be displayed if an update is available.

Example: `munin-pihole-plugins --version`

[next_page]: Configuration
[previous_page]: Example_Graph_Gallery
* [Next Page: Configuration][next_page]
* [Previous Page: Example_Graph_Gallery][previous_page]
