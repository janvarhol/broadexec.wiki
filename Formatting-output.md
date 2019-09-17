## Basic formatting
Default view of broadexec output may depend on settings in scripts or of your teamconfigs folder, but you can alter it to your needs.
* -e (enhanced, human readable) parameter stops default display of all output from host in one line.
* -g behaves like grep, only displays hostnames with phrase in script output; -i behaves like grep -i with case insensitivity 
## Error blacklist file
In case there are some unwanted lines or annoying messages in output, they can be blacklisted via blacklist file. Check templates/conf/broadexec.conf.template for more info about BRDEXEC_ERROR_BLACKLIST_FILE variable.
## Other
### Silence output errors
If BRDEXEC_REPORT_DISPLAY_ERRORS variable in config file is set to anything else than "yes" error output is silenced. However error report is still created and can be reviewed later.
### Hostname delimiter
By default BRDEXEC_OUTPUT_HOSTNAME_DELIMITER is set to "[space]" but you can change it if you need to generate report delimited by other character(s).