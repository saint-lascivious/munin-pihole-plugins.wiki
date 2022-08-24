# Help

## Help! Something went wrong during installation!
* Add more verbosity

As a first step, try changing the [VERBOSITY_LEVEL](https://github.com/saint-lascivious/munin-pihole-plugins/wiki/Configuration#verbosity_level) to the maximum value of `4`, and then running the installation again. This may give you more indication as to exactly what is going wrong.

If if the issue remains a mystery, and/or you are unable to resolve it yourself, see below.

Example: `export VERBOSITY_LEVEL="4"`

## Help! Something went wrong during uninstallation!
* See above or below

## Help! My graphs aren't showing up!
[contact]: Contact
* Be patient

Graphs should be generated at five minute intervals. If you still do not see graphs after this time, try restarting the machine and waiting a further five minutes.

* Try to run a plugin manually using `munin-run`

Example: `sudo munin-run pihole_replies_by_type`

Sample output:
```
saint@sainternet:~$ sudo munin-run pihole_replies_by_type 
reply_CNAME.value 63404
reply_IP.value 142758
reply_NODATA.value 9503
reply_NXDOMAIN.value 919
```

* Check the output of the munin-pihole-plugins debug plugin

Example: `munin-pihole-plugins --debug`

Sample output:
```
pihole_debug

plugin environment:
api="/admin/api.php"
cachesuffix="?getCacheInfo&auth="
ftl_portfile="/run/pihole-FTL.port"
"/run/pihole-FTL.port" exists
ftlport="4711"
host="127.0.0.1"
port="80"
setupvars="/etc/pihole/setupVars.conf"
"/etc/pihole/setupVars.conf" exists
webpassword="012345678910ABCDEF019876543210"

plugin commands:
"nc" exists
"curl" exists

contact:
munin-pihole-plugins@sainternet.xyz
```

This may help illuminate any problems that may exist in the plugin environment.

* If all else fails

If you still can not get any graphs to display, open an issue in `munin-pihole-plugins`' [issue tracker](https://github.com/saint-lascivious/munin-pihole-plugins/issues) or [contact me][contact] for further support.

[next_page]: Contact
[previous_page]: Advanced_Uninstall
* [Next Page: Contact][next_page]
* [Previous Page: Advanced Uninstall][previous_page]
