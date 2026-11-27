# libSceLibreSsl3

## add Functional

- [MD4 and SM3 digests](../../../core/libs/prx/libSceLibreSsl3/src/ExtraDigests.cpp) (libSceLibreSsl3) - nothing is checked on the console, and neither is a known PS5 export. They are written from [RFC 1320](https://www.rfc-editor.org/rfc/rfc1320) and [GB/T 32905-2016](https://datatracker.ietf.org/doc/html/draft-sca-cfrg-sm3-02), and keep the 92-byte `MD4_CTX` and 108-byte `SM3_CTX` word layouts of [LibreSSL 4.0.0](https://github.com/libressl/openbsd/tree/ce488b78e0bd994780569df718596b9776ff681a/src/lib/libcrypto) `md4/md4.h` and `sm3/sm3.h`, with the type, signature type, size, flags, block and context sizes of `evp/m_md4.c` and `evp/m_sm3.c`. Updating with a null buffer and a non-zero length, and a context whose buffered byte count is 64 or more, throw where LibreSSL reads or writes out of bounds.
