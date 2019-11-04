# Location

There are personal and team configuration. Team configuration path and team assignment is set in personal config.

Personal config can be found in conf/broadexec.conf. Template with all the actual default values can be found in templates/conf/broadexec.conf.template. 

# Defaults

You don't need to configure anything. Installation should configure the most basic values for you. The rest have sensible default values. Only BRDEXEC_USER value is crucial to run broadexec (should be set during installation but can be overriden by -u parameter).

# Special configs

* **conf/broadexec_error_blacklist.conf** - list of strings to be ignored, for example messages from your /etc/motd file or other unmutable messages. Put each string you want to be ignored on one line of this config and line in output will be stripped out (via grep --invert-match). Any other output will be displayed as normal.
* **conf/selftest.conf** - config needed only in case you are developing broadexec or if you want to run default test cases against real hosts. It contains list of hosts to be tested. For more details see testing library.