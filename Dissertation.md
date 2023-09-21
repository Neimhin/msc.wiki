[[Dissertation Schedule]]

[[Dissertation Reading]]



# Original Dissertation Proposal
[[link|Dissertation#develop-a-stealthy-encrypted-client-hello-ech-scheme-stephen-farrell]]
## Develop a “stealthy” Encrypted Client Hello (ECH) scheme, Stephen Farrell
The task is to develop and implement a partial equivalent to the [ECH](https://datatracker.ietf.org/doc/draft-ietf-tls-esni/) scheme, that could be adopted by co-operating TLS clients and servers but that does not “stand out” and hence could be deployed (albeit at limited scale) if the standard approach to ECH fails to be widely deployed due to blocking of the ECH ClientHello extension. The implementation may use any widely used TLS library (e.g. OpenSSL, boringssl, NSS or other equivalents). Aside from not standing out, the main requirement is to be able to hide the SNI and APLN values to be used in the TLS session.
### Questions
- [x] Is the "stealthy ECH scheme" supposed to look like a normal ClientHello to prying eyes? If so, is it supposed to include faked SNI or ALPN data?
- - Answer: yes and yes. The requirement of a stealthy ECH scheme is that it "doesn't stand out". The client sends a fake plaintext SNI and also an encrypted SNI.
- [ ] Are there ways in which implementing a stealthy ECH could comprise the TLS handshake?

# ECH Background
- Client Hello
- -  The client initiates the handshake by sending a "hello" message to the server. The message will include which TLS version the client supports, the cipher suites supported, and a string of random bytes known as the "client random."
- Encrypted Client Hello [ECH](https://blog.cloudflare.com/encrypted-client-hello/)
- - extension to TLS
- - encrypts the full handshake between client and server
- - protects the SNI from leaking
- - not yet ready for internet deployment
- - the client sends a ClientHelloOuter message which contains data encrypted with the server's public ECH key
- - "The ClientHelloOuter contains innocuous values for sensitive extensions", i.e. it contains falsified SNI and ALPN.
- - the ClientHelloOuter is encrypted with Hybrid Public Key Encryption [HPKE](https://datatracker.ietf.org/doc/html/draft-irtf-cfrg-hpke-12).
- - decrypting the ClientHelloOuter on the server is not trivial because it is not known which HPKE config the client used; the recommended approach involves "rejection sampling" which seems interesting.
- Server Name Indication [SNI](https://www.cloudflare.com/en-gb/learning/ssl/what-is-sni/)
- - problem: one server (one IP address) may host multiple websites
- - each website may have its own certificates
- - includes hostname in the Client Helhttps://en.wikipedia.org/wiki/Application-Layer_Protocol_Negotiationlo message
- - SNI allows clients to specify during the TLS handshake which website they are trying to access on the particular IP address
- - there's an [RFC for SNI encryption](https://www.rfc-editor.org/rfc/rfc8744)
- Application-Layer Protocol Negotiation [ALPN](https://en.wikipedia.org/wiki/Application-Layer_Protocol_Negotiation)
- - allows clients and servers to choose a protocol (HTTP/1.1, HTTP/2, HTTPS) without additional round trips
- - included in the client hello message is a list of the client's supported protocols

## The Transport Layer Security (TLS) Protocol
2018 version: [RFC 8446](https://datatracker.ietf.org/doc/html/rfc8446)


# Disseration Exploration




## Compare censorship experienced in Ireland with another country, Stephen Farrell


- Open Observatory of Network Interference [OONI](https://ooni.org/)
- - researches censorship on the internet