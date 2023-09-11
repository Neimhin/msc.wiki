

# Disseration Exploration

## Develop a “stealthy” Encrypted Client Hello (ECH) scheme, Stephen Farrell
The task is to develop and implement a partial equivalent to the [ECH](https://datatracker.ietf.org/doc/draft-ietf-tls-esni/) scheme, that could be adopted by co-operating TLS clients and servers but that does not “stand out” and hence could be deployed (albeit at limited scale) if the standard approach to ECH fails to be widely deployed due to blocking of the ECH ClientHello extension. The implementation may use any widely used TLS library (e.g. OpenSSL, boringssl, NSS or other equivalents). Aside from not standing out, the main requirement is to be able to hide the SNI and APLN values to be used in the TLS session.
- Encrypted Client Hello
- - 
- Server Name Indication
- - 