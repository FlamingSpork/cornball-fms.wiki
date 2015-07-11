**Cornball has only been tested on Windows XP at the moment.**

Windows is a gigantic mess from ~~the realm of Satan~~ Microsoft, which is widely used (for some reason) on personal computers.

Cornball can run on Windows with the aid of [Cygwin](http://cygwin.com), a system that provides Linux-like features to Windows users.

Things to install:
* [Cygwin](http://cygwin.com)
* Cmake (select in in the Cygwin installer)
* GNU Make and G++ (select in the Cygwin installer)
* Python >=2.99 (select in the Cygwin installer)
* [Boost](http://boost.org)
* [PCRE](http://gnuwin32.sourceforge.net/packages/pcre.htm)
* [cURL](http://curl.haxx.se)

When I ran `cmake` for cppcms, I had to specify the location of PCRE, and also use the option `-DDISABLE_GZIP=ON` to remove the dependency on zlib.  I also used `-G "Unix Makefiles"` to generate makefiles which could be built with Cygwin's `make` command.

To build Cornball, I modified the Makefile with the `-I` option to specify the location of Boost, cppcms, and booster (part of cppcms) headers.  I also had to use the `-L` option to specify the location of the cppcms and booster DLL files.

The location of cURL must be added to the Cygwin path to allow the program to function correctly.
