# Notices for curl 7.88.1 for Tru64 UNIX V5.1B / Alpha

This repository contains compatibility work, documentation, build records,
and validation material for a Tru64 UNIX V5.1B / Alpha port of curl 7.88.1.

## curl and libcurl

curl and libcurl are copyright Daniel Stenberg and the curl contributors.

curl and libcurl are distributed under the curl license.

The upstream copyright and permission notice from the curl 7.88.1 source
distribution is preserved in:

    licenses/curl-COPYING.txt

Redistributions of curl or libcurl should retain the applicable upstream
copyright and permission notice.

## Tru64 compatibility patch

The Tru64-specific compatibility patch in this repository modifies the
IPv4 remote-address handling path in curl 7.88.1.

The patch is provided as compatibility work for the upstream curl source
and remains subject to the applicable curl licensing terms when used with
curl.

Patch:

    patches/curl-7.88.1-tru64-errno47.patch

## OpenSSL

The validated curl build uses OpenSSL 3.5.10.

OpenSSL 3.5.10 was built separately for Tru64 UNIX V5.1B / Alpha using a
no-shared configuration. The validated curl/libcurl build therefore uses
OpenSSL code without a runtime dependency on libssl.so or libcrypto.so.

OpenSSL is a separate upstream project and retains its own copyright and
license terms.

When redistributing a binary package containing OpenSSL code, preserve the
applicable OpenSSL license and notice material.

## GCC runtime library

The portable runtime package may contain:

    libgcc_s.so.1

The validated copy is from GCC 4.9.4.

GCC and its runtime libraries are separate upstream software. Any
redistribution must comply with the applicable GNU licensing terms,
including the terms applicable to the GCC Runtime Library Exception.

Do not treat the curl license as applying to libgcc_s.so.1.

## zlib

The portable runtime package may contain:

    libz.so.1.2.8

This library is from zlib 1.2.8.

zlib is a separate upstream project and retains its own copyright and
license terms.

Do not treat the curl license as applying to zlib.

## CA certificate bundle

The portable runtime package may contain:

    cacert.pem

The CA certificate bundle is third-party data and is not covered by the
curl license merely because it is distributed with this port.

Before public redistribution, preserve the provenance, copyright notices,
and redistribution terms applicable to the specific CA bundle included in
the release archive.

## Tru64 UNIX

Tru64 UNIX is not distributed by this repository.

This repository contains build instructions, compatibility material,
validation records, and optionally redistributable third-party components
for use on an existing Tru64 UNIX installation.

No ownership of Tru64 UNIX, Alpha firmware, operating-system libraries, or
other proprietary system components is claimed.

## Binary release archives

Binary and portable release archives may combine components under multiple
licenses.

Before redistributing a release archive, review the complete archive and
preserve all applicable license and notice files for:

- curl and libcurl
- OpenSSL
- GCC runtime libraries
- zlib
- the CA certificate bundle
- any additional third-party component added to the package

Large binary archives should normally be distributed as release assets
rather than committed directly to the source repository.

## No warranty

This compatibility work is provided for preservation, interoperability,
research, and experimental use on Tru64 UNIX systems.

Use of the patches, binaries, build instructions, or portable packages is
at the user's own risk. Upstream projects should not be assumed to support
this Tru64-specific build unless they explicitly state otherwise.
