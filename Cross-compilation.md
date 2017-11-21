#### Ubuntu and MinGW-w64 toolchain

Ubuntu 12.04 mingw-w64 package is missing some definitions needed to build libuv, the following commands can be used to patch libuv sources and work around the problem:

```sh
# Create a header with some definitions missing mingw-w64 2.0.1
# which is the version shipped with ubuntu 12.04
# ref: http://sourceforge.net/p/mingw-w64/mailman/mingw-w64-public/thread/20120923143935.5105c12a7166e2afeff98385@gmail.com/
cat > "src/win/missing.h" << EOF
#include <ntddndis.h>
#include <naptypes.h>
typedef int MIB_TCP_STATE;
EOF

# patch src/win/util.c to include the generated header after winsock2.h include
sed -i '/#include <winsock2.h>/a#include ".\/missing.h"' src/win/util.c
```
NOTE: this is not a problem with recent versions of the MinGW-w64 toolchain.

Install the required mingw packages with `sudo apt-get install binutils-mingw-w64-x86-64 gcc-mingw-w64-x86-64`, then:

```
sh autogen.sh
./configure --disable-shared --enable-static --host=x86_64-w64-mingw32
make
make check
```

If you got ` fatal error: AclAPI.h: No such file or directory` etc.. change the header name to lowercase one because it's case sensitive on Linux

The `make check` command will fail to execute(unless wine is installed), but it will generate the test/run-tests.exe file which can be dropped into a windows machine(or virtual machine) to run the tests

You may need `LDFLAGS+= -luv -lws2_32 -lmswsock -ladvapi32 -liphlpapi -lpsapi -luserenv` to let the linkage of libuv to your program successful