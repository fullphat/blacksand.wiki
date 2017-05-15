![BlackSand](http://fullphat.net/docs/blacksand/blacksand.png)

# BlackSand
BlackSand monitors processes on the local computer and notifies when they start and stop.

# Running
Launch BlackSand from an administrative Command Prompt.  You can run it from a standard Command Prompt, however it will not be able to query information for processes not launched by the current user.

# Configuration
BlackSand uses a local configuration filed called `config.rc`.  This is expected to be in the current working directory.

## Modes
BlackSand can work in two modes: _exclusive_ and _inclusive_.

**Exclusive mode** will notify for all process launches and exits excluding any listed in the `[exclude]` section of the configuration file.

**Inclusive mode** will notify for all process launches and exits only if the process is included in the `[include]` section of the configuration file.




.






