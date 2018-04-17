# TLS unit tests

These are part of `make test`, which is one of the CI rules.
- `Test.Handshake`: runs a TLS handshake through the Handshake API
- `Test.CommonDH`: share generation, serialization, parsing, DH agreement, through CommonDH API
- `Test.StAE`: Simple encryption/decryption test for the StAE API, testing both 1.2 AEAD and 1.3
- `Test.QUIC`: similar to the simple QUIC handshake of `quicMinusNet` but in F*, though QUIC API
- `Test.TLSConstants`: mostly testing base type parsers and serializers
- `Test.TLS`: test of the TLS API

# apps/quicMinusNet

Native C application built on the QUIC part of the `mitlsffi.h` API that does not use networking. Includes three different modes:
- basic client and server connection (`./quic.exe`)
- 1-RTT handshake followed by 0-RTT PSK handshake with QUIC secret derication (`./quic.exe 0rtt`)
- server stateless retry test that destroys the server state after the first hello (`./quic.exe hrr`)

# apps/cmitls

Simple native C command line client/server application built on `mitlsffi.h` API. Includes many modes including
- client and server
- QUIC or TLS API
- command line configuration
- tickets, PSK, stateless HRR

# Crypto test (hacl-star/secure_api)

- 21 AEAD tests from OpenSSL in LowCProvider (OCaml, but calling the Kremlin code through lowc FFI)
- QuicProvider tests: hashing, HMAC, HKDF (from RFC)