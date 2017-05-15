![BlackSand](http://fullphat.net/docs/blacksand/blacksand_main.png)

# BlackSand
BlackSand monitors selected processes on the local computer and notifies you when they start and stop.  

![Started](http://fullphat.net/docs/blacksand/blacksand-started2.png)
![Ended](http://fullphat.net/docs/blacksand/blacksand-ended.png)

# Running
Launch BlackSand from an administrative Command Prompt.  You can run it from a standard Command Prompt, however it will not be able to query information for processes not launched by the current user.

![Launch](http://fullphat.net/docs/blacksand/blacksand-launch.PNG)


# Configuration
BlackSand uses a local configuration filed called `config.rc`.  This is expected to be in the current working directory.  This file is loaded when BlackSand starts and rules are extracted from it.  You can update the file at any time, but you must stop (use `CTRL`+`C`) and restart BlackSand for the changes to take effect.

## Modes
BlackSand can work in two modes: _exclusive_ and _inclusive_.

**Exclusive mode** will notify for all process launches and exits _with the exception of_ any listed in the `[exclude]` section of the configuration file.

**Inclusive mode** will notify for all process launches and exits _only_ if the process is included in the `[include]` section of the configuration file.


## Example configuration file
The following doesn't define the mode to run in, so BlackSand will assume it's _exclusive_ (that is, notify for all processes, except those explicitly excluded).  The configuration file includes two excluded processes: `Dropbox` and `Regedit`:

> _Note that the entries in the `[include]` section are ignored as BlackSand will be running in exclusive mode._

    [general]

    [include]
    dropbox.exe=started
    calc.exe=started,stopped

    [exclude]
    dropbox.exe=started,stopped
    regedit.exe=started,stopped


.






