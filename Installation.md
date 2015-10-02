# Installation

**Note:** If you do not wish to use OpenSSL or OpenSSL is not installed on your system, make sure to disable the according macro in `communication.h`.

**Note2:** OS X 10.11 no longer provides OpenSSL with the system. However, the installation will still work if you have OpenSSL installed using [Homebrew](http://brew.sh).

---

If either GCC or clang is installed on your system all you need to do is to run:

     gmake install clean     # FreeBSD
      - or - 
     make install clean      # Debian / Ubuntu / OS X    

If you want to use a different C++ compiler you have to manually edit the `Makefile` and set `CC = your_g++_compiler`.

---

By default ServerStatus will be installed into a directory that allows to run it as a service:

     /usr/local/etc/rc.d/      # FreeBSD
      - or -
     /etc/init.d/              # Ubuntu / Debian
      - or - 
     /usr/local/bin/		   # OS X
