

# Disseration Exploration

## Develop a “stealthy” Encrypted Client Hello (ECH) scheme, Stephen Farrell
The task is to develop and implement a partial equivalent to the [ECH](https://datatracker.ietf.org/doc/draft-ietf-tls-esni/) scheme, that could be adopted by co-operating TLS clients and servers but that does not “stand out” and hence could be deployed (albeit at limited scale) if the standard approach to ECH fails to be widely deployed due to blocking of the ECH ClientHello extension. The implementation may use any widely used TLS library (e.g. OpenSSL, boringssl, NSS or other equivalents). Aside from not standing out, the main requirement is to be able to hide the SNI and APLN values to be used in the TLS session.
- Encrypted Client Hello [ECH](https://blog.cloudflare.com/encrypted-client-hello/)
- - extension to TLS
- - encrypts the full handshake between client and server
- - protects the SNI from leaking
- - not yet ready for internet deployment
- Server Name Indication [SNI](https://www.cloudflare.com/en-gb/learning/ssl/what-is-sni/)
- - problem: one server (one IP address) may host multiple websites
- - each website may have its own certificates
- - SNI allows clients to specify during the TLS handshake which website they are trying to access on the particular IP address