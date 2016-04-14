In order to make it possible to fix issues, debug logs are of great importance. 

There are two different scenarios that requires two different ways to extract logs:

1. The first one is when Pidgin crashes completely (What is called a **segfault**). 

2. The second one is when Pidgin does not crash, but a certain feature that _should_ work simply does not. That could be screen sharing, voice, conferencing, ...

## How to debug a crash (Segfault)

First you need to install special packages that include our software plus the extra "debug-symbols".

> sudo apt-get install pidgin-dbg pidgin-sipe-dbg remmina-dbg -y

You also need the gdb debugger

> sudo apt-get install gdb -y

Now you are able to run Pidgin from gdb. Start gdb with:

    $ gdb
    GNU gdb (Ubuntu 7.10-1ubuntu2) 7.10
    Copyright (C) 2015 Free Software Foundation, Inc.
    License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
    This is free software: you are free to change and redistribute it.
    There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
    and "show warranty" for details.
    This GDB was configured as "x86_64-linux-gnu".
    Type "show configuration" for configuration details.
    For bug reporting instructions, please see:
    <http://www.gnu.org/software/gdb/bugs/>.
    Find the GDB manual and other documentation resources online at:
    <http://www.gnu.org/software/gdb/documentation/>.
    For help, type "help".
    Type "apropos word" to search for commands related to "word".
    (gdb)

You start Pidgin with:

    (gdb) file pidgin.orig
    (gdb) run

Now Pidgin will start as normal, and you try to reproduce the crash. After the crash you return to the gdb prompt and write "bt" as in "Back Trace".

    (gdb) bt

GDB will print out the code block where the crash occurred. Make a copy of this output, create an issue in the tracker and attach the log. It is also helpful if you describe what steps you did to reproduce the crash.