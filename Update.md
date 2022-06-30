# Update

## Checking if an update is available

To check if there is an update available for `munin-pihole-plugins`, use the `-v`, `version`, `--version` command.

Example: `munin-pihole-plugins --version`

The `-v`, `version`, `--version` command will report the current version and latest versions of `munin-pihole-plugins`, using a DNS `TXT` record at specially crafted domains (`munin-pihole-plugins.sainternet.xyz` and `munin-pihole-plugins-dev.sainternet.xyz for `master` and `development` branches respectively) to ascertain the latest version.

This can be tested manually using `dig`.

Example: `dig txt +short munin-pihole-plugins.sainternet.xyz`

or,

`dig txt +short munin-pihole-plugins-dev.sainternet.xyz`

## Updating munin-pihole-plugins

To update `munin-pihole-plugins`, simply run the `-i`, `install`, `--install` command again. Any or all of the configuration parameters may be changed at this time.

The `munin-pihole-plugins` script will update itself automatically before installation if a newer version is available, this behaviour can be disabled by setting `UPDATE_SELF` to any value other than `true`.

Example: `munin-pihole-plugins --configure UPDATE_SELF false`

[next_page]: Uninstall
[previous_page]: Advanced_Install
* [Next Page: Uninstall][next_page]
* [Previous Page: Advanced_Install][previous_page]
