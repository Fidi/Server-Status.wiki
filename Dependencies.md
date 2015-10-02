# Dependencies

### Build dependencies
 1. Any C++ compiler that supports C++11 (e.g. GCC 4.7 and above, clang 2.9 and above, ...).
 2. libconfig [(Link)](http://www.hyperrealm.com/libconfig/libconfig_manual.html)
 3. For optional data encryption: OpenSSL [(Link)](https://www.openssl.org)

### Runtime dependencies
 1. libconfig
 2. OpenSSL (optional encryption)
 3. Any other third-party application to monitor an aspect of your server (e.g. _smartmontools_ for HDD temperature)


Currently, ServerStatus does not yet support ARM architecture like the Raspberry Pi.
