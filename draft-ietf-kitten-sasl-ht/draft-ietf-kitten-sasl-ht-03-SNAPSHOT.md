---
title: "The Hashed Token SASL Mechanism"
docName: "draft-ietf-kitten-sasl-ht-03-SNAPSHOT"
date: 2026-12-22

ipr: trust200902
area: Security
wg: Common Authentication Technology Next Generation (kitten)
cat: std
venue:
  github: flowdalic/xeps/tree/master/draft-ietf-kitten-sasl-ht

author:
 -
   name: Florian Schmaus
   organization: Friedrich-Alexander-Universität Erlangen-Nürnberg
   country: Germany
   email: flow@cs.fau.de
 -
   name: Thilo Molitor
   organization: Monal Instant Messenger
   country: Germany
   email: thilo+ietf@eightysoft.de
 -
   name: Christoph Egger
   organization: Chalmers University of Technology
   country: Sweden
   email: christoph.egger@chalmers.se

normative:
  RFC2104:
  RFC3629:
  RFC4422:
  RFC5056:
  RFC5234:
  RFC5929:
  RFC6920:
  RFC9846:
  RFC9266:
  iana-hash-alg:
    title: "IANA Named Information Hash Algorithm Registry"
    author:
      name: "Nicolas Williams"
      org: IANA
    date: 2010
    target: https://www.iana.org/assignments/named-information/named-information.xhtml#hash-alg
  iana-cbt:
    title: "IANA Channel-Binding Types"
    author:
      name: "Nicolas Williams"
      org: IANA
    date: 2010
    target: https://www.iana.org/assignments/channel-binding-types/channel-binding-types.xhtml

informative:
  RFC4086:
  RFC4648:
  RFC7627:
  RFC5802:
  RFC8126:
  XEP-0397:
    title: "XEP-0397: Instant Stream Resumption"
    author:
      name: "Florian Schmaus"
    date: 2018-11-03
    target: https://xmpp.org/extensions/xep-0397.html
  XEP-0474:
    title: "XEP-0474: SASL SCRAM Downgrade Protection"
    author:
      name: "Thilo Molitor"
    date: 2025-10-25
    target: https://xmpp.org/extensions/xep-0474.html
  XEP-0484:
    title: "XEP-0484: Fast Authentication Streamlining Tokens"
    author:
      name: "Matthew Wild"
    date: 2024-06-30
    target: https://xmpp.org/extensions/xep-0484.html

--- abstract

This document specifies the family of Hashed Token SASL mechanisms, which enable a proof-of-possession-based authentication scheme and are meant to quickly re-authenticate a previous session.
The Hashed Token SASL mechanism's authentication sequence consists of only one round-trip.
The usage of short-lived, exclusively ephemeral hashed tokens is achieving the single round-trip property.
The SASL mechanism specified herein further provides hash agility, mutual authentication, support for channel binding, and the capability to exchange authenticated, authentication-related key/value pairs.

--- middle

# Introduction

This specification describes the family of Hashed Token (HT) Simple Authentication and Security Layer (SASL) {{RFC4422}} mechanisms, which enable a proof-of-possession-based authentication scheme.
The HT mechanism is designed to be used with short-lived, exclusively ephemeral tokens, called SASL-HT tokens, and allow for quick, one round-trip re-authentication of a previous session.

Further properties of the HT mechanism are 1) hash agility, 2) mutual authentication, 3) support for channel binding, and 4) optional Authentication Security Extensions.

Authentication Security Extensions are key/value pairs, exchanged between initiator and responder, that relate to the security of the authentication exchange itself and are protected by the HMAC against tampering (see [Section 5](#authentication-security-extensions)).
They are not meant to carry application-level data.
An example use case is transmitting a downgrade protection hash of the initially offered SASL mechanisms and channel-binding types (see {{XEP-0474}}).

Clients should request SASL-HT tokens from the server after being authenticated using a "strong" SASL mechanism like SCRAM {{RFC5802}}.
Hence a typical sequence of actions using HT may look like the following:

~~~
A) Client authenticates using a strong mechanism (e.g., SCRAM)
B) Client requests secret SASL-HT token
C) Service returns SASL-HT token
   <normal client-server interaction here>
D) Connection between client and server gets interrupted,
   for example because of a WiFi ↔ GSM switch
E) Client resumes the previous session using HT and token from C)
F) Service revokes the successfully used SASL-HT token
   [goto B]
~~~
{: figure name="Example sequence using the Hashed Token (HT) SASL mechanism" }

The HT mechanism requires an accompanying, application-protocol-specific extension, which allows clients to request a new SASL-HT token (see [Section 6](#requirements-for-the-applicationprotocol-extension)).
Examples of such an application-protocol-specific extension based on HT are {{XEP-0397}} and {{XEP-0484}}.

Since the SASL-HT token is not salted, and only one hash iteration is used, the HT mechanism is not suitable to protect long-lived shared secrets (e.g., "passwords").
You may want to look at {{RFC5802}} for that.

## Conventions and Terminology

{::boilerplate bcp14+}

## Applicability

Because this mechanism transports information that an attacker should not control, the HT mechanism **MUST** only be used over channels protected by Transport Layer Security (TLS, see {{RFC9846}}) or over similar integrity-protected and authenticated channels. The initiator **MUST** verify the channel authentication of the responder, the responder **MAY** verify the channel authentication of the initiator.

Also, the application-protocol-specific extension that requests a new SASL-HT token **SHOULD** only be used over similarly protected channels.

The family of HT mechanisms is applicable for proxy authentication by carrying an authorization identity string (authzid, see {{RFC4422}}).

# The HT Family of Mechanisms

Each mechanism in this family differs by choice of the hash algorithm and the selection of the channel binding {{RFC5929}} type.

An HT mechanism name is a string beginning with "HT2-" followed by the capitalized name of the used hash, followed by "-", and suffixed by one of 'ENDP', 'UNIQ', 'EXPR' or 'NONE'.

Hence, each HT mechanism has a name of the following form:

~~~
HT2-<hash-alg>-<cb-type>
~~~

Where \<hash-alg\> is the capitalized "Hash Name String" of the IANA "Named Information Hash Algorithm Registry" {{iana-hash-alg}} as specified in {{RFC6920}}, and \<cb-type\> is one of 'ENDP', 'UNIQ', 'EXPR' or 'NONE' denoting the channel binding type.
In the case of 'ENDP', the tls-server-end-point channel binding type is used.
In the case of 'UNIQ', the tls-unique channel binding type is used.
In the case of 'EXPR', the tls-exporter {{RFC9266}} channel binding type is used.
Valid channel binding types are defined in the IANA "Channel-Binding Types" registry {{iana-cbt}} as specified in {{RFC5056}}.

In the special case of 'NONE' no channel binding will be used.
In this case, cb-data is to be an empty string.

cb-type | Channel Binding Type
--------|-----------------------
ENDP    | tls-server-end-point
UNIQ    | tls-unique
EXPR    | tls-exporter
NONE    | *No* Channel Binding
{: title="Mapping of cb-type to Channel Binding Types" }

The following table lists some examples of HT SASL mechanisms registered by this document.

Mechanism Name       | HT Hash Algorithm   | Channel-binding unique prefix
---------------------|---------------------|------------------------------
HT2-SHA-512-ENDP     | SHA-512             | tls-server-end-point
HT2-SHA-512-EXPR     | SHA-512             | tls-exporter
HT2-SHA3-512-ENDP    | SHA3-512            | tls-server-end-point
HT2-SHA3-512-EXPR    | SHA3-512            | tls-exporter
HT2-SHA-256-UNIQ     | SHA-256             | tls-unique
HT2-SHA-256-NONE     | SHA-256             | N/A
{: title="Examples of HT SASL mechanisms" }

## Channel Binding Considerations {#channel-binding-considerations}

Not every channel binding type is applicable to every TLS version.
The following table summarizes the applicability of the cb-types defined by this document.

cb-type | TLS 1.2 and earlier                               | TLS 1.3
--------|---------------------------------------------------|---------------------
ENDP    | Applicable, not on resumed connections            | Applicable, not on resumed connections
UNIQ    | Applicable                                        | **MUST NOT** be used
EXPR    | Applicable if Extended Main Secret was negotiated | Applicable, **RECOMMENDED**
NONE    | No channel binding                                | No channel binding
{: title="Applicability of cb-types to TLS versions" }

The tls-unique channel binding type is not defined for TLS 1.3 {{RFC9266}}.
Hence, mechanisms with the cb-type 'UNIQ' **MUST NOT** be used over TLS 1.3 connections.

The tls-server-end-point channel binding type is computed over the server's certificate as it appears in the server's Certificate message ({{Section 4.1 of RFC5929}}).
On a connection established by session resumption, the server does not send a Certificate message.
Examples are a TLS 1.3 handshake that uses a pre-shared key from an earlier connection ({{Section 2.2 of RFC9846}}) and a TLS 1.2 abbreviated handshake.
Mechanisms with the cb-type 'ENDP' **MUST NOT** be used on connections on which the server did not send a Certificate message.
As TLS 1.3 0-RTT early data requires a pre-shared key, this includes every connection that carries early data.

When the initiator-msg is sent as TLS 1.3 0-RTT early data (see [Section 3.1](#initiator-first-message)), the TLS handshake has not been completed yet.
The tls-exporter channel binding type {{RFC9266}} uses the exporter_secret, which is only derived after the server's Finished message ({{Sections 7.1 and 7.5 of RFC9846}}).
Therefore, cb-type 'EXPR' cannot be used in this case.

The channel binding of an HT authentication exchange binds the exchange to the TLS connection over which it is performed.
It is independent of whether, and which, channel binding was used in the authentication exchange during which the SASL-HT token was obtained.
For example, a SASL-HT token obtained after a SCRAM authentication without channel binding can be used with a channel-binding HT mechanism, like HT2-SHA-256-EXPR, and vice versa.
The security of the connection over which a SASL-HT token is requested is evaluated by the responder when it issues the token.
To prevent an attacker from downgrading a later HT authentication exchange to a weaker cb-type, or to no channel binding at all, the token can be pinned to a specific HT mechanism (see [Section 6](#requirements-for-the-applicationprotocol-extension)).

The cb-type is part of the HT mechanism name, instead of using a generic "-PLUS" suffix as, e.g., SCRAM {{RFC5802}} does.
This allows the SASL-HT token to be pinned to a precise mechanism, including the channel binding type, and avoids the need for a separate negotiation of the channel binding type.
Support for a channel binding type not listed above can be added by a document that defines a new cb-type suffix and registers the corresponding HT2-* mechanisms following the procedure in the IANA considerations.

# The HT Authentication Exchange

The mechanism consists of a simple exchange of precisely two messages between the initiator and responder.
Both messages allow the inclusion of Authentication Security Extensions (see [Section 5](#authentication-security-extensions)).

The following syntax specifications use the Augmented Backus-Naur form (ABNF) notation as specified in {{RFC5234}}.

## Initiator First Message {#initiator-first-message}

The HT mechanism starts with the initiator-msg, which is sent by the initiator to the responder.
The following lists the ABNF grammar for SASL-HT in general and initiator-msg in particular:

~~~
initiator-msg          = initiator-msg-bare initiator-hashed-token
initiator-msg-bare     = authcid
                         NUL [ authzid ]
                         NUL initiator-ase
                         NUL
authcid                = 1*255SAFE ;; MUST accept up to 255 octets
authzid                = 1*255SAFE ;; MUST accept up to 255 octets
initiator-ase          = key-value-pairs
initiator-hashed-token = 1*OCTET ;; HT hash output length

key-value-pairs = [ key-value-pair *( "," key-value-pair ) ]
key-value-pair  = 1*key-value-char "=" 1*key-value-char
key-value-char  = ALPHA / DIGIT / "/" / "+" / "-" / "_"

NUL    = %x00 ;; The null octet
SAFE   = UTF1 / UTF2 / UTF3 / UTF4
         ;; any UTF-8 encoded Unicode character except NUL

UTF1   = %x01-7F ;; except NUL
UTF2   = %xC2-DF UTF0
UTF3   = %xE0 %xA0-BF UTF0 / %xE1-EC 2(UTF0) /
         %xED %x80-9F UTF0 / %xEE-EF 2(UTF0)
UTF4   = %xF0 %x90-BF 2(UTF0) / %xF1-F3 3(UTF0) /
         %xF4 %x80-8F 2(UTF0)
UTF0   = %x80-BF
~~~

The initiator's first message starts with the authentication identity (authcid, see {{RFC4422}}) as UTF-8 {{RFC3629}} encoded string and its terminating null octet followed by an optional authorization identity string (authzid, see {{RFC4422}}) terminated by a null octet.
This, in turn, is followed by an optional set of Initiator Authentication Security Extensions (see [Section 5](#authentication-security-extensions)) encoded as comma-separated key/value pairs (initiator-ase) followed by another null octet and the initiator-hashed-token.
If no authzid is used, the authzid field remains empty, resulting in two consecutive null octets between the authcid and the initiator-ase.

The Initiator Authentication Security Extensions allow the initiator to pass key/value pairs relevant to the authentication to the responder during the initial exchange. This **MUST NOT** be used for application level data.
Because the complete initiator-msg-bare, i.e., the authcid, the authzid and the Initiator Authentication Security Extensions, is part of the initiator-hmac-message, their integrity and authenticity are guaranteed by the resulting initiator-hashed-token.
If no Initiator Authentication Security Extensions are being sent, the initiator-ase field remains empty, resulting in two consecutive null octets between the authzid and the initiator-hashed-token. If also no authzid is used, this results in three null octets between the authcid and the initiator-hashed-token.

The value of the initiator-hashed-token is defined as follows:

~~~
initiator-hashed-token := HMAC(token, initiator-hmac-message)
initiator-hmac-message := "Initiator"
                          || cb-data
                          || initiator-msg-bare
~~~

HMAC() is the function defined in {{RFC2104}} with H being the selected HT hash algorithm, 'cb-data' represents the data provided by the selected channel binding type, 'initiator-msg-bare' the full initiator message without the hashed token as defined above, and 'token' are the UTF-8 encoded octets of the SASL-HT token string, which acts as a shared secret between initiator and responder.

Since neither the authcid, the authzid, nor the initiator-ase can contain a null octet, the initiator-msg-bare ends with the third null octet of the initiator-msg.
The initiator-hashed-token consists of all remaining octets of the initiator-msg.
As it is the output of the HMAC function, it may itself contain null octets.
The initiator-hashed-token is exactly as long as the output of the selected HT hash algorithm.
If the received initiator-hashed-token has a different length, the authentication **MUST** fail.

The initiator-msg **MAY** be included in TLS 1.3 0-RTT early data, as specified in {{RFC9846}}.
If this is the case, then the initiating entity **MUST NOT** contain any further application protocol payload in the early data besides the HT initiator-msg and potentially required framing of the SASL profile.
The responder **MUST** abort the SASL authentication if the early data contains an additional application-protocol payload.

> SASL-HT allows exploiting TLS 1.3 early data for "0.5 Round Trip Time (RTT)" re-authentication of the application protocol's session.
> Using TLS early data requires extra care when implementing: The early data should only contain the SASL-HT payload, i.e., the initiator-msg, and not an application-protocol-specific payload.
> The reason for this is that another entity could replay the early data.
> Therefore, the early data needs must represent an idempotent operation.
> On the other hand, if the responding entity can verify the early data, it can send an additional application-protocol-specific payload together with the "re-authentication successful" response to the initiating entity.

## Initiator Authentication

Upon receiving the initiator-msg the responder calculates the value of initiator-hashed-token and compares it with the received value found in the initiator-msg. If both values are not equal, then authentication **MUST** fail immediately.

If both values are equal, the responder then checks the authzid.
If an authzid is provided, the responder **MUST** verify that the authcid is authorized to act as this authzid and that the SASL-HT token is permitted to be used for this authzid.
If either check fails, the authentication **MUST** fail.
If no authzid is provided, the authorization identity is derived from the authcid as described in {{RFC4422}}, independently of the authorization identity that was in effect during the authentication in which the SASL-HT token was obtained.

> Supporting an authzid allows, for example, an entity that previously performed a strong authentication, potentially including a second factor, to quickly re-authenticate and act as a different authorization identity without repeating the second factor.

Finally, the responder processes the Initiator Authentication Security Extensions as described in [Section 5](#authentication-security-extensions).
If they contain a mandatory Authentication Security Extension that the responder does not support, the responder **MUST** fail the authentication with the failure-description "unknown-mandatory-ase".

If all checks succeed, the initiator has been successfully authenticated.

## Final Responder Message

After the responder authenticated the initiator, the responder continues the SASL authentication by sending the responder-msg to the initiator.

The ABNF for responder-msg is:

~~~
responder-msg          = success-response / failure-response
success-response       = success-response-bare responder-hashed-token
success-response-bare  = NUL responder-ase NUL
failure-response       = %x01 failure-description
responder-ase          = key-value-pairs
responder-hashed-token = 1*OCTET ;; HT hash output length
~~~

### Success Response

A success response starts with an octet whose value is set to zero (null), followed by an optional set of Responder Authentication Security Extensions encoded as comma-separated key/value pairs (responder-ase).
This is followed by another null octet and the octet string of the result of the HMAC function (responder-hashed-token).
Since the responder-ase cannot contain a null octet, the success-response-bare ends with the second null octet of the success-response, and the responder-hashed-token consists of all remaining octets.
As it is the output of the HMAC function, it may itself contain null octets.
The responder-hashed-token is exactly as long as the output of the selected HT hash algorithm.
If the received responder-hashed-token has a different length, the initiator **MUST** consider the authentication as failed.

~~~
responder-hashed-token := HMAC(token, responder-hmac-message)
responder-hmac-message := "Responder"
                          || cb-data
                          || initiator-msg-bare
                          || success-response-bare
~~~

Similar to the initiator's message, the responder can use responder-ase to add Authentication Security Extensions (see [Section 5](#authentication-security-extensions)).
Because these values are incorporated into the responder-hmac-message prior to calculating the HMAC, the initiating entity can mutually authenticate the responder while simultaneously verifying the integrity of the provided Authentication Security Extensions.
Incorporating the initiator-msg-bare and success-response-bare into the HMAC allows the initiator to validate the whole session transcript as seen by the responder.

The initiating entity **MUST** verify the responder-msg using the responder-hashed-token to achieve mutual authentication.
If this verification fails, the initiator **MUST** consider the authentication as failed.
If the verification succeeds, but the Responder Authentication Security Extensions contain a mandatory Authentication Security Extension that the initiator does not support, the initiator **MUST** abort the authentication exchange (see [Section 5](#authentication-security-extensions)).

### Failure Response

A failure response starts with an octet whose value is set to one (0x01), followed by an octet string describing the reason for the failure (failure-description).

~~~
failure-description     = "unknown-user" /
                          "invalid-token" /
                          "unknown-mandatory-ase" /
                          "other-error" /
                          failure-description-ext
failure-description-ext = 1*SAFE ;; additional custom failure reasons
~~~

Unrecognized failure descriptions should be treated as "other-error".
The responder may substitute the actual failure cause with "other-error" to prevent information disclosure.

# Compliance with SASL Mechanism Requirements

This section describes compliance with SASL mechanism requirements specified in Section 5 of {{RFC4422}}.

1.   "HT2-SHA-256-ENDP", "HT2-SHA-256-EXPR", "HT2-SHA3-512-ENDP", "HT2-SHA3-512-EXPR", ….
2.   Definition of server-challenges and client-responses:
     a)  HT is a client-first mechanism.
     b)  HT does send additional data with success (the responder-msg).
3.   HT is capable of transferring authorization identities from the client to the server.
4.   HT does not offer any security layers (HT offers channel binding instead).
5.   HT does protect the authorization identity.

# Authentication Security Extensions {#authentication-security-extensions}

Authentication Security Extensions (ASEs) sent by the initiator or responder allow them to pass key/value pairs relevant to the authentication during the authentication exchange. This provides for future extensibility and **MUST NOT** be used for application level data.
Note that the order of these key/value pairs isn't fixed.
Keys are compared as case-sensitive US-ASCII strings.
Neither keys nor values can contain the "=" character, which only separates the key from the value.
Hence, padded base64 is not supported.
Authentication Security Extensions that carry base64-encoded data have to use base64 without padding ({{Section 3.2 of RFC4648}}).
A key **MUST NOT** appear more than once in a message.
If a recipient receives a message with a repeated key, it **MUST** fail the authentication.

Keys that begin with the US-ASCII string "mandatory-" refer to mandatory Authentication Security Extensions and the recipient **MUST** immediately abort the authentication if it doesn't support one of these extensions. All other keys refer to optional Authentication Security Extensions and the recipient **MUST** simply ignore any optional Authentication Security Extensions it doesn't support.

# Requirements for the Application-Protocol Extension {#requirements-for-the-applicationprotocol-extension}

It is **REQUIRED** that the application-protocol-specific extension provides a mechanism to request a SASL-HT token in the form of a Unicode string.
The returned token **MUST** have been newly generated by a cryptographically secure random number generator, and it MUST contain at least 128 bits of entropy.

It is **RECOMMENDED** that the protocol allows the requestor to signal the name of the SASL mechanism that the requestor intends to use with the token.
If a token is used with a mechanism different from the one signaled upon requesting the token, then the authentication **MUST** fail.
This requirement allows pinning the token to a SASL mechanism, which increases the security because it makes it impossible for an attacker to downgrade the SASL mechanism.

It is **RECOMMENDED** that the protocol defines a way for a client to request rotation or revocation of a token.

The application-protocol-specific extension **MUST** specify which HT mechanisms, including their cb-type, are mandatory to implement for that application protocol.
This document does not mandate a specific HT mechanism, because the deployment constraints differ between application protocols, for example, when TLS is terminated by a separate entity, which makes some channel binding types unavailable.
The application-protocol-specific extension **SHOULD** make an HT mechanism with channel binding mandatory to implement, preferably one with the cb-type 'EXPR' (see [Section 2.1](#channel-binding-considerations)).

A responder **SHOULD** only advertise HT mechanisms whose channel binding type is available on the current connection.
For example, mechanisms with the cb-type 'UNIQ' are not advertised on TLS 1.3 connections, mechanisms with the cb-type 'ENDP' are not advertised on resumed connections, and mechanisms with the cb-type 'EXPR' are not advertised if the responder cannot obtain the tls-exporter channel binding data.
Since the number of HT mechanisms can be large, application protocols with limits on the length of the mechanism list **MAY** define that only a subset of the supported HT mechanisms is advertised.
If the SASL-HT token was pinned to a mechanism, then the initiator already knows which mechanism it needs to use.

# Security Considerations {#security-considerations}

On TLS 1.2 or earlier the HT mechanism **MUST** be used over a TLS channel that has the Extended Main Secret extension negotiated, which was originally specified as the "Extended Master Secret" extension in {{RFC7627}} and renamed in {{Appendix D of RFC9846}}.

It is **RECOMMENDED** that implementations periodically require a full authentication using a strong SASL mechanism that does not use the SASL-HT token.

A cryptographically secure random generator **MUST** generate the SASL-HT token.
See, for example, {{RFC4086}}.
In addition, a comparison of the initiator's HMAC with the responder's calculated HMAC **SHOULD** be performed via constant-time comparison functions to protect against timing attacks.

The tokens used with HT mechanisms **SHOULD** have a limited lifetime, e.g., based on usage count or time elapsed since issuance.

Due to the additional security properties afforded by channel binding, it is **RECOMMENDED** that clients use HT mechanisms with channel binding whenever possible.

The channel binding types provide different security properties.
The tls-exporter channel binding type (cb-type 'EXPR') binds the authentication exchange to the specific TLS connection and **SHOULD** be preferred whenever it is available.
The tls-server-end-point channel binding type (cb-type 'ENDP') only binds the authentication exchange to the server's certificate.
It therefore does not protect against an attacker that is in possession of the server certificate's private key.
However, it remains useful in deployments where the tls-exporter channel binding type is unavailable, for example, because TLS is terminated by a separate entity.

# IANA Considerations

IANA is requested to add the following family of SASL mechanisms to the SASL Mechanism registry established by {{RFC4422}}:

> To: iana@iana.org
>
> Subject: Registration of a new SASL family HT
>
> SASL mechanism name (or prefix for the family): HT2-*
>
> Security considerations:
>   [](#security-considerations) of draft-ietf-kitten-sasl-ht
>
> Published specification (optional, recommended):
>   draft-ietf-kitten-sasl-ht-XX (TODO)
>
> Person & email address to contact for further information:
> IETF SASL WG <kitten@ietf.org>
>
> Intended usage: COMMON
>
> Owner/Change controller: IESG <iesg@ietf.org>
>
> Note: Members of this family MUST be explicitly registered
> using the "IETF Review" {{RFC8126}} registration procedure.
> Reviews MUST be requested on the Kitten WG mailing list
> <kitten@ietf.org> (or a successor designated by the responsible
> Security AD).


--- back

# Acknowledgments
{:numbered="false"}

This document benefited from discussions on the KITTEN WG mailing list.
The authors especially thank Thijs Alkemade, Sam Whited, Simon Josefsson, and Alexey Melnikov for their comments.
Furthermore, we would like to thank Alexander Würstlein, who devised the idea to pin the token to a SASL mechanism for increased security.
And last but not least, thanks to Matthew Wild for working on the -NONE variant of SASL-HT.
