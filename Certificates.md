The self signed certificate used by Everdo has to be imported into Thubderbird. That should be possible by using Thunderbird's Certificate Manager, as explained in the README.md file. But, I had a problem that Thunderbird refused to load a certificate. My assumption is that the problem is in the certificate itself, i.e. it doesn't contain correct data. In the end, I solved it by creating self-signed certificate using the following Web page:

https://www.baeldung.com/openssl-self-signed-cert

The procedure is simple. Close Everdo and go to Everdo configuration directory (in Linux it is ~/.config/everdo/). You should replace files cert.pem and key.key. The first one contains certificate, and the second one private key.

