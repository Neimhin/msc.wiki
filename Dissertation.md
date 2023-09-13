# Work Schedule
1. Monday 18 September 23
 - [ ] present project plan to Stephen Farrell (Friday 22nd September, 2pm, Stephen's office)

2. Monday 25 September 23
3: Monday 02 October 23
4: Monday 09 October 23
5: Monday 16 October 23
6: Monday 23 October 23
7: Monday 30 October 23
8: Monday 06 November 23
9: Monday 13 November 23
10: Monday 20 November 23
11: Monday 27 November 23
12: Monday 04 December 23
13: Monday 11 December 23
14: Monday 18 December 23
15: Monday 25 December 23
16: Monday 01 January 24
17: Monday 08 January 24
18: Monday 15 January 24
19: Monday 22 January 24
20: Monday 29 January 24
21: Monday 05 February 24
22: Monday 12 February 24
23: Monday 19 February 24
24: Monday 26 February 24
25: Monday 04 March 24
26: Monday 11 March 24
27: Monday 18 March 24
28: Monday 25 March 24
29: Monday 01 April 24
30: Monday 08 April 24
31: Monday 15 April 24
32: Monday 22 April 24
33: Monday 29 April 24
34: Monday 06 May 24
35: Monday 13 May 24
36: Monday 20 May 24
37: Monday 27 May 24
38: Monday 03 June 24
39: Monday 10 June 24
40: Monday 17 June 24
41: Monday 24 June 24
42: Monday 01 July 24
43: Monday 08 July 24
44: Monday 15 July 24
45: Monday 22 July 24
46: Monday 29 July 24
47: Monday 05 August 24
48: Monday 12 August 24


# Original Dissertation Proposal
## Develop a “stealthy” Encrypted Client Hello (ECH) scheme, Stephen Farrell
The task is to develop and implement a partial equivalent to the [ECH](https://datatracker.ietf.org/doc/draft-ietf-tls-esni/) scheme, that could be adopted by co-operating TLS clients and servers but that does not “stand out” and hence could be deployed (albeit at limited scale) if the standard approach to ECH fails to be widely deployed due to blocking of the ECH ClientHello extension. The implementation may use any widely used TLS library (e.g. OpenSSL, boringssl, NSS or other equivalents). Aside from not standing out, the main requirement is to be able to hide the SNI and APLN values to be used in the TLS session.

# ECH Background
- Client Hello
- -  The client initiates the handshake by sending a "hello" message to the server. The message will include which TLS version the client supports, the cipher suites supported, and a string of random bytes known as the "client random."
- Encrypted Client Hello [ECH](https://blog.cloudflare.com/encrypted-client-hello/)
- - extension to TLS
- - encrypts the full handshake between client and server
- - protects the SNI from leaking
- - not yet ready for internet deployment
- Server Name Indication [SNI](https://www.cloudflare.com/en-gb/learning/ssl/what-is-sni/)
- - problem: one server (one IP address) may host multiple websites
- - each website may have its own certificates
- - includes hostname in the Client Helhttps://en.wikipedia.org/wiki/Application-Layer_Protocol_Negotiationlo message
- - SNI allows clients to specify during the TLS handshake which website they are trying to access on the particular IP address
- Application-Layer Protocol Negotiation [ALPN](https://en.wikipedia.org/wiki/Application-Layer_Protocol_Negotiation)
- - allows clients and servers to choose a protocol (HTTP/1.1, HTTP/2, HTTPS) without additional round trips
- - included in the client hello message is a list of the client's supported protocols

## The Transport Layer Security (TLS) Protocol
2018 version: [RFC 8446](https://datatracker.ietf.org/doc/html/rfc8446)


# Disseration Exploration




## Compare censorship experienced in Ireland with another country, Stephen Farrell


- Open Observatory of Network Interference [OONI](https://ooni.org/)
- - researches censorship on the internet