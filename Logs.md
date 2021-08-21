Keeping track of logs is a must if you are to provide anything of value to Scott for analysis.  Preserving color is a desirable goal.  Naming the file so it identifies itself readily is best achieved using `date` to formulate the file name.

## `buffer` 
`buffer` will preserve the ANSI color coding of what follows it.  moonfire-nvr color codes its error output, so piping the output into a file can cause the ANSI codes to be stripped.  Using `buffer` preserves the codes so the ANSI codes get piped, too.  Let's all use `buffer`!

This command is not installed by default in the basic image of Raspberry Pi4.  To install `buffer`, you need to install expect-dev:

     sudo apt-get install expect-dev 

So, an example command [deprecated] could be:

     buffer nvr run >/tmp/nvr_run.log

To see the log file with its color splendor:

     cat /tmp/nvr_run.log

Or, while nvr is running, just following along:

     tail -f /tmp/nvr_run.log

Gentoo users: buffer does not seem to be available; use "script".

## `tee`
`tee` is a splitter which allows output to go to your screen *AND* be piped into a file.  Otuput to a file through tee will have its ANSI color codes stripped, so see `buffer` herein to preserve the ANSI codes.

## STDERR
moonfire-nvr sends most of its output to the standard error ("STDERR").  If you try to capture STDOUT and place in a log, you won't have much in your log file, the goal is to capture and preserve the output directed to STDERR.  In a console, "1" is the STDOUT handle, and "2" is the STDERR handle.  On a command line, you can specify that output directed to STDERR be _redirected_ to STDOUT with this:

     2>&1

## date
Incorporating a `date` command within your file name specification will cause the file to have a unique date-time stamp.  We don't like spaces in file names (avoid characters such as colons, too), so create a stamp that consists only of numbers and underscores.  Use:

     $(date '%Y%m%d_%H%M%S')

Example command [deprecated]:

     nvr run >/tmp/nvr_run_$(date '%Y%m%d_%H%M%S').log

## User
Imagine having a directory filled will log files from various people. Although Scott most likely isolate log files specific to incidents, if he ever mixed the log files into the same directory, having your name on the file will help him identify the file.  You can distinguish your file my inserting your USER into its name:
      
     ${USER}

Example: command [deprecated]:

     nvr run >/tmp/${USER}_nvr_run_$(date '%Y%m%d_%H%M%S').log


## ansi2html
This converts the ANSI codes in a file to color formatting in HTML.  Not installed in Raspberry Pi's system.

https://pypi.org/project/ansi2html/

Note: Gentoo users: pip install command has extra paramter (all by itself, no value following it) "--user" to limit installation to the user and not alter the system's Python:

    pip install--user ansi2html
