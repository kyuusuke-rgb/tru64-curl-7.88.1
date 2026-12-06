# curl 7.88.1 for Tru64 UNIX V5.1B / Alpha

Native build, Tru64 compatibility patch, TLS validation, and portable package
of curl 7.88.1 for Tru64 UNIX V5.1B on Alpha.

This port was built and validated natively on a physical Alpha600-class
EV56 system using GCC 4.9.4, OpenSSL 3.5.10, and zlib 1.4.

The purpose of this port is to provide a modern HTTPS-capable curl/libcurl
environment for Tru64 while preserving the existing operating system and
older software installations.

## Status

- Native curl 7.88.1 build: successful
- Native libcurl 7.88.1 build: successful
- Compiler: GCC 4.9.4
- CPU target: Alpha EV56
- OpenSSL 3.5.10 backend: enabled
- zlib 1.4: enabled
- TLS 1.3: verified
- Public CA certificate verification: verified
- GitHub HTTPS: verified
- Microsoft identity platform HTTPS: verified
- Microsoft Graph HTTPS connectivity: verified
- Portable runtime tree: rebuilt with zlib 1.4
- Portable archive: created

## Validated environment

- Physical Alpha600-class system
- Alpha EV56-class processor
- Tru64 UNIX V5.1B
- GCC 4.9.4
- curl 7.88.1
- libcurl 7.88.1
- OpenSSL 3.5.10
- zlib 1.4

Compiler target:

    alphaev56-dec-osf5.1b

Compiler flags:

    -O2 -mcpu=ev56

## Installed version

The validated installation is located under:

    /usr/local/curl7881-ssl35-zlib14

Version output:

    curl 7.88.1 (alphaev56-dec-osf5.1b) libcurl/7.88.1 OpenSSL/3.5.10 zlib/1.4

The default /usr/local/bin/curl symlink was updated to point to this
installation after validation.

## Build configuration

The successful configuration uses:

    --prefix=/usr/local/curl7881-ssl35-zlib14
    --with-openssl=/usr/local/ssl35
    --with-zlib=/usr/local/zlib14
    --disable-threaded-resolver
    --disable-ipv6
    --disable-ldap
    --disable-manual

Environment:

    CC=/usr/local/gcc494/bin/gcc
    CFLAGS="-O2 -mcpu=ev56"
    CPPFLAGS="-D_POSIX_PII_SOCKET -I/usr/local/ssl35/include -I/usr/local/zlib14/include"
    LDFLAGS="-L/usr/local/ssl35/lib -L/usr/local/zlib14/lib -Wl,-rpath,/usr/local/zlib14/lib"
    LIBS="-lpthread -lrt -lm"

Configure cache overrides:

    ac_cv_func_inet_ntop=no
    ac_cv_func_getaddrinfo=no

The complete configuration record is preserved in:

    notes/build-configuration.txt

## Tru64 compatibility change

One Tru64-specific IPv4 networking compatibility change was required.

During an IPv4 connection attempt, curl 7.88.1 calls Curl_addr2string()
to obtain a printable representation of the remote socket address.

On the validated Tru64 system this operation can fail with:

    sa_addr inet_ntop() failed with errno 47:
    Address family not supported by protocol family

curl normally treats this address-to-string conversion failure as a
connection initialization failure. This prevents the otherwise valid
socket address from being used and results in a failed connection.

The Tru64 compatibility patch changes this failure path so that:

- the valid socket address remains in use;
- the printable remote address falls back to "remote-host";
- the remote port is recovered directly from sockaddr_in.sin_port with
  ntohs();
- normal connection processing continues.

Before the patch:

    sa_addr inet_ntop() failed with errno 47
    connect to port 0 failed
    Failed initialization

After the patch:

    Trying remote-host:443...
    Connected to github.com (...) port 443

The compatibility change is preserved in:

    patches/curl-7.88.1-tru64-errno47.patch

## TLS validation

### GitHub

The zlib 1.4 build completed a live HTTPS connection with:

    TLSv1.3
    TLS_AES_128_GCM_SHA256
    SSL certificate verify ok.
    HTTP/1.1 200 OK

### Microsoft identity platform

A live HTTPS connection to login.microsoftonline.com completed with:

    TLSv1.3
    TLS_AES_256_GCM_SHA384
    SSL certificate verify ok.
    HTTP/1.1 200 OK

### Microsoft Graph

A live HTTPS connection to graph.microsoft.com completed with:

    TLSv1.3
    TLS_AES_256_GCM_SHA384
    SSL certificate verify ok.

A HEAD request to the Graph root endpoint returned:

    HTTP/1.1 405 Method Not Allowed

This is an application-level response to the HEAD request rather than a
TLS or network failure. Microsoft Graph returned normal diagnostic headers
from the Japan East service.

## CA trust

The validated system uses:

    /usr/local/share/cacert.pem

Public CA verification was enabled during HTTPS validation.

## Runtime dependencies

The installed curl executable uses:

- libcurl.so.4
- libz.so.1.4
- Tru64 libpthread.so
- Tru64 librt.so
- Tru64 libm.so
- Tru64 libc.so

libcurl additionally requires:

- libgcc_s.so.1

OpenSSL 3.5.10 was built with no-shared. The OpenSSL code used by this
build therefore does not introduce runtime libssl.so or libcrypto.so
dependencies.

## Portable runtime

The portable runtime tree contains:

- curl 7.88.1
- libcurl 7.88.1
- libgcc_s.so.1 from GCC 4.9.4
- zlib 1.4 runtime
- CA certificate bundle
- required license material

The rebuilt portable archive is:

    curl-7.88.1-tru64-alphaev56-portable.tar.gz

SHA256:

    b6724531a2760613f689691644787fe7422b2f84eb639b3413592b15fe099927

The portable runtime tree and archive were rebuilt with zlib 1.4.
Direct connectivity testing of the rebuilt portable tree has not yet
been recorded.

## Repository contents

    patches/     Tru64 compatibility patches
    logs/        Raw build and validation logs
    notes/       Build configuration and validation notes
    reports/     Detailed technical reports
    checksums/   Release checksums
    licenses/    Upstream and third-party license material

Large binary archives are intended to be distributed as release assets
rather than committed directly to this repository.

## License

curl and libcurl are distributed under the curl license.

The upstream copyright and permission notice is preserved in:

    licenses/curl-COPYING.txt

Third-party runtime components retain their respective upstream licenses.
See NOTICE.md and the files under licenses/ before redistributing portable
binary packages.

## Purpose

This port is part of an effort to preserve and extend the native
development environment available to Tru64 UNIX users on Alpha.

The intent is not to replace the historical Tru64 environment, but to add
modern interoperability where useful while allowing older software and
toolchains to remain available independently.
