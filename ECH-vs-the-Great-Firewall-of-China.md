Have there been attempts to deploy ECH in China?

## Case study: `meek-azure`
People in China trying to use the Tor network may be blocked by the Great Firewall. One option to circumvent the Great Firewall is to connect to a bridge. The `meek-azure` bridge makes the communication between client and bridge look like regular browsing of a Microsoft website, obfuscating the fact that you are using Tor.
### Domain Fronting
Domain Fronting is a technique where an SNI for one domain is sent (for the sake of using that domain's certificates) but then the connection continues over HTTP on a different domain. Since the HTTP traffic is encrypted, from the outside (e.g. to a firewall) the traffic appears to continuing on the first domain. In the past it was possible to configure a Microsoft Azure server for Domain Fronting, which enabled circumvention of the Great Firewall for users in China. However, Microsoft has since [changed its policy](https://www.microsoft.com/en-us/security/blog/2021/03/26/securing-our-approach-to-domain-fronting-within-azure/) and is no longer allowing Domain Fronting on Azure.
...