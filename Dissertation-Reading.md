[[Dissertation]]

# Blogs
[Russia May Have Found a New Way to Censor the Internet](https://www.wired.com/story/russia-may-have-found-new-way-to-censor-internet/)
> One countermeasure for circumventing the throttling is the use of ECH, or Encrypted ClientHello.

[Understanding the Practices of Global Censorship through Accurate, End-to-End Measurements](https://dl.acm.org/doi/10.1145/3491055)
> It is challenging to conduct a large scale Internet censorship measurement, as it involves triggering censors through artificial requests and identifying abnormalities from corresponding responses. Due to the lack of ground truth on the expected responses from legitimate services, previous studies typically require a heavy, unscalable manual inspection to identify false positives while still leaving false negatives undetected. In this paper, we propose Disguiser, a novel framework that enables end-to-end measurement to accurately detect the censorship activities and reveal the censor deployment without manual efforts. The core of Disguiser is a control server that replies with a static payload to provide the ground truth of server responses. As such, we send requests from various types of vantage points across the world to our control server, and the censorship activities can be recognized if a vantage point receives a different response. In particular, we design and conduct a cache test to pre-exclude the vantage points that could be interfered by cache proxies along the network path. Then we perform application traceroute towards our control server to explore censors’
behaviors and their deployment. With Disguiser, we conduct 58 million measurements from vantage points in 177 countries. We observe 292 thousand censorship activities that block DNS, HTTP, or HTTPS requests inside 122 countries, achieving a 10−6
false positive rate and zero false negative rate. Furthermore, Disguiser reveals the censor deployment in 13 countries.

[DNS Censorship (DNS Lies) As Seen By RIPE Atlas](https://labs.ripe.net/author/stephane_bortzmeyer/dns-censorship-dns-lies-as-seen-by-ripe-atlas/)

[Is It Possible for Encryption to Harm Cybersecurity?](https://labs.ripe.net/author/andrew_campling/is-it-possible-for-encryption-to-harm-cybersecurity/)

[A Survey of Steganography Tools at Layers 2-4 and HTTP](https://dl.acm.org/doi/10.1145/3600160.3605058)
>"Network Steganography was introduced in 2003" (p. 1)
The "Information Hiding Project".
*Backdoor.Win32.Denis* "conceals data inside a DNS tunnel for C&C communications"
*NanoLocker*... "data is hidden in ICMP packets".

> Regarding ICMP and DNS, 
> even though they are the most used protocols in practice, 
> we decided to leave
> them out of this paper. 
> This is because their widespread use
> has led to a proliferation of easy-to-implement and very efficient monitoring measures,
> thanks to artificial intelligence, precisely against ICMP and DNS.
i.e. proliferation of a steganography technique weakens it.

**Steganography**: hide the fact that you are communicating
**Cryptography**: hide the content of the communication

There are two main purposes for steganography:
1. protecting against the detection of secret data (data hiding)
- 1. injective synthesizing
- 2. generative synthesizing
2. protecting against the removal of information (document marking)
- 1. watermarking
- 2. fingerprinting
<cite>Section 2.1</cite>
