# Configuration

## Plugin Configuration

### Default plugin configuration
* Default `/etc/munin/plugin-conf.d/pihole.conf` plugin configuration
```
[pihole_*]
    user root
    env.host 127.0.0.1
    env.port 80
    env.api /admin/api.php
    env.cachesuffix ?getCacheInfo&auth=
    #env.webpassword PIHOLE_SETUPVARS_WEBPASSWORD_HERE
```
Provided munin-node and Pi-hole® exist on the same host, the default configuration should Just Work™. If you have a non-standard configuration or Pi-hole® is running on a seperate host, you will need to edit the plugin configuration. The plugin attempts to obtain Pi-hole®'s web password value itself (Pi-hole®'s cache API requires authentication), if it can not do so the `env.webpassword` value can be located within the Pi-hole® host's `/etc/pihole/setupVars.conf` file.

## Script Configuration

### Usage

Initial installation, or without the `munin-pihole-plugins` script being locally installed: `export VARIABLE="VALUE"`

Example: `export VERBOSITY_LEVEL="4"`

Subsequent runs, with the `munin-pihole-plugins` script locally installed: `munin-pihole-plugins --configure VARIABLE VALUE`

Example: `munin-pihole-plugins --configure VERBOSITY_LEVEL 4`

Reset example: `munin-pihole-plugins --configure VERBOSITY_LEVEL RESET`

The configuration file, of which the default is `/etc/munin-pihole-plugins/munin-pihole-plugins.conf`, may be manually created or generated ahead of time if desired, useful for packaging or other automated deployment. This configuration file MUST be a plain text file and MUST consist of the format `VARIABLE=VALUE` (or `VARIABLE="VALUE"` for arrays, like `PLUGIN_LIST`), one variable per line, with no leading whitespace or indentation. Comments to assist usability may exist but MUST be preceeded with a hash (`#`) character.

### Default script configuration
* Default `munin-pihole-plugins` script environment variables

| Variable | Default Value |
| --- | --- |
| `BRANCH` | `master` |
| `DNS_PORT` | `53` |
| `DNS_SERVER` | `208.67.222.222` |
| `EXTERNAL_CONFIG_DIR` | `/etc/munin-pihole-plugins` |
| `EXTERNAL_CONFIG_FILE` | `munin-pihole-plugins.conf` |
| `IGNORE_PIHOLE_ON_HOST` | `false` |
| `INSTALL_PLUGINS` | `true` |
| `INSTALL_SCRIPT` | `true` |
| `INSTALL_WEBSERVER` | `true` |
| `LIGHTTPD_WEBROOT` | `/var/www/html` |
| `MUNIN_DIR` | `/etc/munin` |
| `MUNIN_CONFIG_DIR` | `/etc/munin/munin-conf.d` |
| `MUNIN_PLUGIN_DIR` | `/usr/share/munin/plugins` |
| `MUNIN_VERSION` | `stable` |
| `NODE_PLUGIN_DIR` | `/etc/munin/plugins` |
| `PLUGIN_CONFIG_DIR` | `/etc/munin/plugin-conf.d` |
| `PLUGIN_LIST` | `blocked cache cache_by_type clients percent queries replies_by_type status unique_domains` |
| `PROXY_CONFIG_DIR` | `/etc/lighttpd` |
| `SCRIPT_DIR` | `/usr/local/bin` |
| `SHOW_COLOR` | `true` |
| `SKIP_DEPENDENCY_CHECK` | `false` |
| `UPDATE_SELF` | `true` |
| `VERBOSITY_LEVEL` | `3` |

#### BRANCH
* `BRANCH`

The branch used when checking the `munin-pihole-plugins` script version or installing `munin-pihole-plugins`. Valid options are `development` and `master`, of which the default is `master`. Invalid options will be rejected.

#### DNS_PORT
* `DNS_PORT`

The port which the `munin-pihole-plugins` script will contact in order to contact `DNS_SERVER`.

#### DNS_SERVER
* `DNS_SERVER`

The DNS server which the `munin-pihole-plugins` script will contact in order to retrieve its version information (from a `TXT` record at `munin-pihole-plugins.sainternet.xyz`). This SHOULD be an IP address rather than a hostname or FQDN when configured manually, and it SHOULD be external. When configured via `-c`, -`configure`, `--configure` this value MUST be an IPv4 address.

When the `munin-pihole-plugins` script is installed locally, the `-c`, `configure`, `--configure` command can set the value of `DNS_SERVER` using user input, or one of the following optional presets:

| `DNS_SERVER` Preset | Value |
| --- | --- |
| `CLOUDFLARE` | `1.1.1.1` |
| `COMODO` | `8.26.56.26` |
| `GOOGLE` | `8.8.8.8` |
| `LOCALHOST` | `127.0.0.1` |
| `OPENDNS` | `208.67.222.222` (default) |
| `QUAD9` | `9.9.9.9` |

Example: `munin-pihole-plugins --configure DNS_SERVER LOCALHOST`

#### EXTERNAL_CONFIG_DIR
* `EXTERNAL_CONFIG_DIR`

The directory in which an external configuration file should be located, to be created if required.

Example: `export EXTERNAL_CONFIG_DIR="/etc/munin-pihole-plugins"`

#### EXTERNAL_CONFIG_FILE
* `EXTERNAL_CONFIG_FILE`

The name of external configuration file `munin-pihole-plugins` should use, to be created if required.

Example: `export EXTERNAL_CONFIG_FILE="munin-pihole-plugins.conf"`

#### IGNORE_PIHOLE_ON_HOST
* `IGNORE_PIHOLE_ON_HOST`

Ignore the existance of any potentially incompatible (≥ v6.*) `pihole` binary on the host server.

#### INSTALL_PLUGINS
* `INSTALL_PLUGINS`

Disables installation of `munin-node` and `munin-pihole-plugins` plugins if set to any value other than `true`.

#### INSTALL_SCRIPT
* `INSTALL_SCRIPT`

Disables installation of the `munin-pihole-plugins` script if set to any value other than `true`.

#### INSTALL_WEBSERVER
* `INSTALL_WEBSERVER`

Disables installation of the `munin` webserver and `lighttpd` proxy if set to any value other than `true`. Useful for additional Munin nodes in a multi-node, single-server environment.

#### LIGHTTPD_WEBROOT
* `LIGHTTPD_WEBROOT`

The directory in which, if installed, the Pi-hole® AdminLTE web interface should be found. The presence or absence of a `pihole` directory here is used to determine whether or not `munin-pihole-plugins` should offer to remove `lighttpd` during `munin-pihole-plugins` uninstallation. The `admin` directory is not used for this purpose due to the ambiguity of its name.

#### MUNIN_DIR
* `MUNIN_DIR`

The directory in which the `munin` munin.conf file should be located.

#### MUNIN_CONFIG_DIR
* `MUNIN_CONFIG_DIR`

The directory in which additional `munin` configuration files may be placed, the `munin-pihole-plugins` script will attempt to use this in favour of editing munin.conf directly.

#### MUNIN_PLUGIN_DIR
* `MUNIN_PLUGIN_DIR`

The directory in which `munin` plugins should be located.

#### MUNIN_VERSION
* `MUNIN_VERSION`

The Munin version to target when configuring the `lighttpd` proxy. Available options are `latest` and `stable`, with `stable` being the default value. The `latest` version should be selected for Munin versions 2.99 or higher.

| Tag | Munin Version Target |
| --- | --- |
| `latest` | munin 2.99+ |
| `stable` | munin 2.* |

#### NODE_PLUGIN_DIR
* `NODE_PLUGIN_DIR`

The directory in which `munin-node` plugin symbolic links should be created.

#### PLUGIN_CONFIG_DIR
* `PLUGIN_CONFIG_DIR`

The directory in which individual `munin-node` plugin configurations should be located.

#### PLUGIN_LIST
* `PLUGIN_LIST`

A space separated list of `munin-pihole-plugins` plugin IDs used to determine which plugins will be installed.

| Plugin ID | Description |
| --- | --- |
| `blocked` | [This plugin shows the number of domains blocked by Pi-hole®.](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Example_Graph_Gallery#pihole_blocked) |
| `cache` | [This plugin shows Pi-hole®'s cache.](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Example_Graph_Gallery#pihole_cache) |
| `cache_by_type` | [This plugin shows Pi-hole®'s cache by type.](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Example_Graph_Gallery#pihole_cache_by_type) |
| `clients` | [This plugin shows clients seen by Pi-hole®.](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Example_Graph_Gallery#pihole_clients) |
| `percent` | [This plugin shows Pi-hole®'s blocked query percentage.](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Example_Graph_Gallery#pihole_percent) |
| `queries` | [This plugin shows queries seen by Pi-hole®.](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Example_Graph_Gallery#pihole_queries) |
| `replies_by_type` | [This plugin shows Pi-hole®'s replies by type.](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Example_Graph_Gallery#pihole_replies_by_type) |
| `status` | [This plugin shows Pi-hole®'s blocking status.](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Example_Graph_Gallery#pihole_status) |
| `unique_domains` | [This plugin shows unique domains seen by Pi-hole®.](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Example_Graph_Gallery#pihole_unique_domains) |

Example: `export PLUGIN_LIST="blocked percent unique_domains"`

#### PROXY_CONFIG_DIR
* `PROXY_CONFIG_DIR`

The directory in which `lighttpd`'s external.conf should be located.

#### SCRIPT_DIR
* `SCRIPT_DIR`

The directory in which the `munin-pihole-plugins` script should be located when installed, the `munin-pihole-plugins` script will warn if this directory is not located in the host's $PATH variable and suggest how to correct this.

#### SHOW_COLOR
* `SHOW_COLOR`

Disables color output if set to any value other than `true`.

#### SKIP_DEPENDENCY_CHECK
* `SKIP_DEPENDENCY_CHECK`

Disables `apt` and `dpkg-query` based dependency management if set to any value other than `false`.

#### UPDATE_SELF
* `UPDATE_SELF`

Disables self update of the `munin-pihole-plugins` script if set to any value other than `true`.

#### VERBOSITY_LEVEL
* `VERBOSITY_LEVEL`

Sets the munin-pihole-plugins script verbosity level on a scale from `0` to `4`, with `0` being total silence and `4` being the highest level of verbosity.

| Verbosity Level | Output |
| --- | --- |
| `0` | Silent |
| `1` | + Errors |
| `2` | ++ Questions and Warnings |
| `3` | +++ Information |
| `4` | ++++ Additional Information |

[next_page]: Example_Graph_Gallery
[previous_page]: Command_List
* [Next Page: Example Graph Gallery][next_page]
* [Previous Page: Command List][previous_page]
