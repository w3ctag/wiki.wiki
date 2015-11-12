### DRAFT ###

In this document, the TAG considers the HTML [```<keygen>```](http://www.w3.org/TR/html5/forms.html#the-keygen-element) element and client certificates, their present and future suitability in relation to applicable use cases, and posits requirements for a replacement to ```<keygen>```. This document represents the rough consensus of the TAG.

## ```<keygen>``` and use cases ##

The [HTMLKeygenElement](http://www.w3.org/TR/html5/forms.html#the-keygen-element) enables web sites to generate a public/private key pair during form submission (see also [Public Key Cryptography](https://en.wikipedia.org/wiki/Public-key_cryptography)). ```<keygen>``` is a browser feature grandfathered into the [HTML5 specification](http://www.w3.org/TR/html5). This element is a form-associated element with UI, but does not expose its generated private key to JavaScript. (Note: a [Service Worker](http://www.w3.org/TR/service-workers/) may be able to retrieve the public key from a form submission request.) The private key is stored in a secured browser-managed or OS-managed key store on behalf of the user.

The primary use case for ```<keygen>``` is to establish a trusted identity for an individual; the identity can later be used to authenticate to a web site or set of web sites. Because it uses an identity tied to a private key, authentication is fundamentally more secure than systems which use shared passwords. 
 
Extending the above use case, ```<keygen>``` is commonly the first stage in provisioning a user's device to receive a client certificate. For example, ```<keygen>``` is used to generate the key material for later inclusion in an X509 certificate. The certificate is intended to be long-lived and may serve to authenticate wireless accounts, educational portals, internal business intranets, etc. In these cases, use of ```<keygen>``` is expected to be small because the provisioned certificates may not expire for years at a time.

![Sequence diagram showing how keygen provisions a client certificate.](https://raw.githubusercontent.com/w3ctag/wiki/master/sequence_diagram.png)

The diagram above describes a typical scenario in which the ```<keygen>``` element is used for provisioning a client certificate.

1. The user agent navigates to a provisioning site (at a specific origin). The HTML resource containing the keygen element with optional challenge attribute is received by the user agent. The keygen element is included in a form intended to be submitted back to the server.
2. The user may select from among two options in the keygen element's UI to choose a "weak" or "strong" key length.
3. The user submits the form. Alternately, JavaScript code in the user agent can submit the form. When submitted the keygen element causes an asymmetric key pair to be generated: a public and private key. These keys are not exposed via a DOM API (although the public key may be retrieved from the form in an installed Service Worker). 
4. The private key is used to optionally sign a challenge and then it is placed into a secure key store (either browser or OS-provided).
5. The public key is encoded (ASN.1 DER) and submitted in the form to the server.
6. In the POST response, the server may have packaged the public key and other related information into a client certificate which is sent with an ```application/x-x509-*-cert``` mimetype to the user agent. The user agent relays this certificate into the user's certificate store for later use.

## Client certificates and user agents ##

Keygen is one way to generate the crypto material needed for a client certificate in the browser (the [Web Crypto API](http://www.w3.org/TR/WebCryptoAPI/) provides another--though it has drawbacks described later). Once a client certificate has been issued and registered with the user agent (either via a browser or OS-supplied certificate store), the certificate may be used for authentication. This is relatively uncommon; when it does happen, user agents do not provide a good experience.

In response to a resource request, a server may ask for a client certificate as part of its authentication scheme. The server may also include a challenge to be signed by the client as proof that the user has possession of the private key associated with the public key in the client certificate. Starting with the server's response to the protected resource request, the experience typically follows this pattern:

1. The user agent asks the user to select a client certificate to use in the negotiation (there may be more than one). One or more client certificates are presented to the user. Little effort is made to differentiate or extract meaningful information from each certificate in order to help the user select the right one. The user choses a certificate.
2. [Typically] a second prompt (issuing from the secure keystore) is presented to confirm and approve use of a private key in order to perform a signature (for the challenge). Unfortunately, little context is actually provided in the message presented to the user, making it unclear why and for what purpose the private key is being accessed.
3. The signed challenge and client certificate are sent to the server for verification to release the resource.

**Note:** The ability to use client certificates for authentication is currently not allowed in the HTTP2 protocol (it requires an older TLS re-negotiation protocol). The IETF is investigating how to improve support for client certificate authentication without re-negotiation in HTTP2.

## Threat Model ##

User agents are now considering removing support for the ```<keygen>``` element due (in part) to security issues present in its design and implementation. The following threat model frames these issues.

The trust boundaries in the thread model separate the user agent and server, as well as the user agent and secure keystore.

##### User agent/server boundary #####

This trust boundary may be either protected via an HTTPS connection, or open using an untrusted link. The keygen element is not currently considered a "powerful feature" and thus it works in both secure and insecure contexts [secure contexts](https://w3c.github.io/webappsec/specs/powerfulfeatures/). (Keygen would certainly be considered a powerful feature by today's standards.) When using an insecure connection, the content provided by the server cannot be trusted, including the behavior of script from that resource.

##### User agent/secure keystore boundary #####

Some user agents defer to their host OS to manage and secure crypto key material (an alternative, e.g., in Mozilla Firefox, is to have a browser-provided keystore). For host OS-managed cases, a trust boundary exists between the user agent and the OS (this boundary is usually implicitly trusted). The risk to user agents relying on an OS-provided key storage is that changes to the keystore have a global impact on the user's device. This is particularly dangerous if keystore changes happen without user-consent and automatically by script. Since the host OS's keystore is a shared resource, all apps are put at risk. Of course, when the browser implements its own keystore, the risk to the OS and other applications is mitigated.

#### Known Threats ####

1. Untrusted script can launch denial-of-service attacks against the user's keystore, since form submission (including keygen) does not require user action.
2. Keygen form submission has unmitigated access to the keystore; script can affect either 1) global OS state changes without user permission, or 2) origin-agnostic certificate installation (in user agents that implement their own key storage). At a minimum, this violates the same origin policy.
3. While not specifically impacting keygen, user agents may automatically install client certificates via a special mime-type. As noted, this can affect state outside the boundary of the browser sandbox without user permission.

## Principles ##

* Web pages must not be allowed to change shared state outside the browser sandbox without user permission; such permission may be indirectly granted by a related explicit user action. The user must be in control. This principle is correctly applied to resources such as cameras and microphones in WebRTC and Geolocation, which all ask for permission from the user before enabling access (which may simultaneously cause implicit revocation of the resource by another entity).

* Users must be able to create identity on the web which can be shared with others. For example, people identify themselves using their Facebook or Twitter names: a site can then log them in using a form of redirected authentication involving facebook.com or twitter.com, and then can give them access to things, allow them to participate, etc, as a function of that identity. Public key based systems are generally superior to these in that they use private and public keys instead of passwords, and their strength is not tied to the user's ability to generate a good password. 

## Replacing ```<keygen>``` ##

It is the rough consensus of the TAG that keygen should be replaced by a new API better suited for modern day application requirements. In our view, the significant changes required to update keygen itself, would result in something that was more dissimilar to keygen than similar. In order to better understand the requirements for an API intended to replace keygen, we first consider where it is weak and what improvements should be made to meet modern requirements.

* The MD5 hashing algorithm, as currently defined in HTML5 and interoperably implemented in several user agents is quite dated. Security researchers now **recommend more secure hashing algorithms** such as SHA-2.
* Keygen is a powerful feature. Its use **should be restricted to a secure context**.
* Keygen must **avoid changing keystores without user permission**. User permission must be granted prior to writing new private keys into any keystore (whether OS-provided or not).
* Keygen's operations are potentially compute-intensive and **should be async** in order to not block user interaction (as can happen in form submission currently). Async operation is also necessary for obtaining user permission.
* Keygen's container structure for uploading public key material to the server is dated. Alternative, or **author-defined container structures should be available**.
* **The user interface for keygen should be reconsidered**. Users are not in the best position to evaluate which type of key strength is needed. This is usually a requirement of the server. Perhaps no user interface is required.
* **Add basic extensibility to keygen**, such as the capability to add additional meta-data requests for client certificate extensions, certificate expiration requests, etc.

Additionally, any installation of a client certificate (e.g., the ```application/x-x509-*-cert``` mimetype) must also require user consent.

In seeking for a replacement to keygen, we also consider what capabilities are already provided by the Web Crypto API:

* The ```CryptoKey``` interface is designed as a general read-only abstraction over key material. The object itself can be used as a proxy for the key material without disclosing the actual key material.
* APIs needed to generate public/private ```CryptoKey``` objects are already defined (```generateKey```/```deriveKey```).
* A flag is available to protect the key material from extraction (the `'extractable'` flag in the generation APIs).

Unfortunately, the current capabilities in the Web Crypto API are unsuitable as a direct-replacement for keygen because:

* Protection of the private key material in the ```CryptoKey``` is opt-in.
* There is no mechanism to write to the device's secure keystore (if available)

However, the objects and abstractions defined in the Web Crypto API are a good foundation on which to design a replacement for keygen. We note that provisioning of keys is currently [declared out-of-scope](http://www.w3.org/TR/WebCryptoAPI/#scope-out-of-scope) in the current Web Crypto API spec. New work on a keygen replacement would have this in scope.

## Requirements ##

If provisioning were to be provided by a Web Crypto API, we would expect to see at least the following requirements met:

* Must be considered a powerful feature and only available under secure contexts (already the case for Web Crypto API?)
* Must not release the provisioned private key as a transferrable object (it's not appropriate to persist, postMessage, or in any way store-for-later the key material). (Perhaps a new KeyUsage value of "non-transferrable"?)
* A new provisioning API which:
  * Must require user permission to install the private key into any non-origin-tied persistent storage
  * Must require user permission to sign/use the private key after provisioning (this may be inevitable in OS-managed key storage systems)
  * Must require user permission to load/retrieve a private key from any non-origin-tied persistent storage (this would seem obvious as the user need identify which key to load, perhaps with hints from the web application)
* Must allow the provisioned private key to be installed into a non-origin-tied persistent storage (either directly, or by alternative means, such as make the private key downloadable for the user to handle)
* Should allow the user to delegate the key storage and generation to separate secure hardware.

The creation of a public-private key pair should be similar in workflow and user experience as creating an account with a password. It would omit the steps of checking the user has picked a good enough password, and getting them to type it twice.  It would include the step of giving a nickname (color, etc) to the key so that it can be readily selected in the future.


* Key provisioning via keygen, as implemented in some user agents, is vulnerable to several threats. We encourage mitigation of these threats in a timely manner. Furthermore, we encourage:
  * improvements to keygen as previously described, and/or
  * a replacement API be developed as noted in the [Web Crypto WG](http://www.w3.org/2012/webcrypto/) in order to secure and modernize the public key provisioning capabilities provided by the web platform.
* We recognize that an improved polyfill of keygen could be implemented using a new Web Crypto Provisioning API. This may be a preferable route for compatibility with legacy web applications. (For legacy browsers, the JS environment does not provide a way to hide the new key from the javascript system, surely - timbl)
* We also recognize the sad state of browser UI for client-certificate use in authentication:
  * Cert selection UI in browsers is hard (doesn't answer why and for what)?
  * Separate access to private key for signing is a challenge

We call on implementations to improve the UI for this experience in order to make client-certificate use in authentication more accessible to general users (where client certificates offer a stronger security authentication scheme than passwords with the additional benefit of being decentralized).