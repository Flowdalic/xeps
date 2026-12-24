---
title: "The Hashed Token SASL Mechanism"
docName: "draft-ietf-kitten-sasl-ht-04-SNAPSHOT"
date: 2026-12-24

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
    title: "Named Information Hash Algorithm Registry"
    author:
      org: IANA
    date: false
    target: https://www.iana.org/assignments/named-information
  iana-cbt:
    title: "Channel-Binding Types"
    author:
      org: IANA
    date: false
    target: https://www.iana.org/assignments/channel-binding-types

informative:
  RFC4086:
  RFC4648:
  RFC7627:
  RFC8470:
  RFC5802:
  RFC8126:
  RFC9001:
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

This document specifies the Hashed Token (HT) family of Simple Authentication and Security Layer (SASL) mechanisms.
An HT mechanism allows a client that has authenticated before to quickly authenticate again.
The client and the server prove to each other that they possess a short-lived secret token, which the client obtained from the server earlier.
The authentication exchange takes a single round trip, because the client does not have to wait for a challenge from the server.
HT mechanisms provide hash agility, mutual authentication, support for channel binding, and the exchange of authenticated key/value pairs that relate to the authentication.

--- middle

# Introduction

This document specifies the Hashed Token (HT) family of Simple Authentication and Security Layer (SASL) {{RFC4422}} mechanisms.
An HT mechanism allows a client that has authenticated before to quickly authenticate again, in a single round trip.
For this, the client uses a short-lived secret that it obtained from the server earlier, the SASL-HT token.
Neither side sends the SASL-HT token during the authentication exchange.
Instead, each side sends an HMAC {{RFC2104}} that is keyed with the SASL-HT token, which proves that it possesses the token.

Further properties of the HT mechanism are hash agility, mutual authentication, support for channel binding, and optional Authentication Security Extensions (ASEs).

ASEs are key/value pairs that the client and the server exchange.
They relate to the security of the authentication exchange itself, and the HMAC protects them against tampering (see [](#authentication-security-extensions)).
They are not meant to carry application-level data.
For example, an ASE can carry a hash of the initially offered SASL mechanisms and channel-binding types to protect against downgrade attacks, similar to the SCRAM attribute that {{XEP-0474}} defines.

A client typically requests a SASL-HT token after it has authenticated with a "strong" SASL mechanism, such as SCRAM {{RFC5802}}.
A typical sequence of actions is the following:

~~~
A) Client authenticates using a strong mechanism (e.g., SCRAM)
B) Client requests a SASL-HT token
C) Server returns a SASL-HT token
   <normal client-server interaction here>
D) Connection between client and server gets interrupted,
   for example, because of a switch from Wi-Fi to a mobile network
E) Client authenticates using an HT mechanism and the token from C)
F) Server revokes the used SASL-HT token
   [goto B]
~~~
{: title="Example sequence using the Hashed Token (HT) SASL mechanism" }

The HT mechanism requires an accompanying, application-protocol-specific extension, which allows clients to request a new SASL-HT token (see [](#requirements-for-the-applicationprotocol-extension)).
Examples of such extensions are {{XEP-0397}} and {{XEP-0484}}.
Both were written for earlier versions of this specification, whose mechanism names begin with "HT-".
The "HT-" mechanisms use a different message format and do not interoperate with the "HT2-" mechanisms specified in this document.

The HT mechanism neither salts the SASL-HT token nor iterates the hash function.
It is therefore not suitable for long-lived or low-entropy shared secrets, such as passwords.
SCRAM {{RFC5802}} is designed for passwords.

## Conventions and Terminology

{::boilerplate bcp14+}

In this document, the initiator is the SASL client and the responder is the SASL server {{RFC4422}}.
The SASL-HT token is the secret that both share, and it is the key of the HMAC.
A hashed token is the output of the HMAC, i.e., the initiator-hashed-token or the responder-hashed-token.

## Applicability

The HT mechanism **MUST** only be used over channels that provide confidentiality, integrity protection, and authentication, such as channels protected by Transport Layer Security (TLS, see {{RFC9846}}).
An attacker who can read an initiator-msg may be able to use it to authenticate as the initiator.
The initiator **MUST** verify the channel authentication of the responder.
The responder **MAY** verify the channel authentication of the initiator.
If the initiator-msg is sent as early data (TLS 1.3 0-RTT data or QUIC 0-RTT data), the responder is authenticated by its knowledge of the TLS pre-shared key instead of by a certificate (see [](#use-of-tls-13-early-data)).

The SASL-HT token is a secret.
The application-protocol-specific extension **MUST** only request and deliver SASL-HT tokens over channels with the same protection.

HT mechanisms support proxy authorization: the initiator can send an authorization identity string (authzid, see {{RFC4422}}) to act as a different identity.

# The HT Family of Mechanisms

The mechanisms of this family differ in the hash algorithm and in the channel binding type {{RFC5056}}.
Each HT mechanism has a name of the following form:

~~~
HT2-<hash-alg>-<cb-type>
~~~

\<hash-alg\> is the "Hash Name String" of the hash algorithm, converted to uppercase.
Hash Name Strings are registered in the IANA "Named Information Hash Algorithm Registry" {{iana-hash-alg}}, which was established by {{RFC6920}}.

\<cb-type\> is one of the values in the following table and selects the channel binding type.
Channel binding types are registered in the IANA "Channel-Binding Types" registry {{iana-cbt}}, which was established by {{RFC5056}}.
If the cb-type is 'NONE', no channel binding is used and cb-data (see [](#initiator-first-message)) is the empty string.

cb-type | Channel Binding Type | Specified in
--------|----------------------|--------------
ENDP    | tls-server-end-point | {{RFC5929}}
UNIQ    | tls-unique           | {{RFC5929}}
EXPR    | tls-exporter         | {{RFC9266}}
NONE    | No channel binding   | This document
{: title="Mapping of cb-type to Channel Binding Types" }

SASL mechanism names are limited to 20 characters ({{Section 3.1 of RFC4422}}).
With the cb-types defined in this document, the name of the hash algorithm can therefore have at most 11 characters.

The following table shows examples of HT mechanism names.

Mechanism Name       | HT Hash Algorithm   | Channel Binding Type
---------------------|---------------------|---------------------
HT2-SHA-512-ENDP     | SHA-512             | tls-server-end-point
HT2-SHA-512-EXPR     | SHA-512             | tls-exporter
HT2-SHA3-512-ENDP    | SHA3-512            | tls-server-end-point
HT2-SHA3-512-EXPR    | SHA3-512            | tls-exporter
HT2-SHA-256-UNIQ     | SHA-256             | tls-unique
HT2-SHA-256-NONE     | SHA-256             | No channel binding
{: title="Examples of HT SASL mechanisms" }

The registry of hash algorithms {{iana-hash-alg}} also contains truncated hash algorithms with a very short output, for example, sha-256-32.
Such hash algorithms are not suitable for HT mechanisms, because an attacker could guess a hashed token that is so short.

## Channel Binding Considerations {#channel-binding-considerations}

Not every channel binding type is applicable to every TLS version.
The following table summarizes the applicability of the cb-types defined by this document.

cb-type | TLS 1.2                                   | TLS 1.3
--------|-------------------------------------------|---------------------
ENDP    | Applicable, except on resumed connections | Applicable, except on resumed connections
UNIQ    | Applicable                                | **MUST NOT** be used
EXPR    | Applicable if renegotiation is disabled   | Applicable, **RECOMMENDED**
NONE    | No channel binding                        | No channel binding
{: title="Applicability of cb-types to TLS versions" }

On TLS 1.2, all HT mechanisms, independently of their cb-type, require that the Extended Main Secret extension was negotiated (see [](#security-considerations)).
The tls-exporter channel binding type is not defined for connections on which TLS renegotiation is enabled ({{Section 4.2 of RFC9266}}).

The tls-unique channel binding type is not defined for TLS 1.3 {{RFC9266}}.
Hence, mechanisms with the cb-type 'UNIQ' **MUST NOT** be used over TLS 1.3 connections.

The tls-server-end-point channel binding type is computed over the server's certificate as it appears in the server's Certificate message ({{Section 4.1 of RFC5929}}).
On a connection established by session resumption, the server does not send a Certificate message.
Examples are a TLS 1.3 handshake that uses a pre-shared key from an earlier connection ({{Section 2.2 of RFC9846}}) and a TLS 1.2 abbreviated handshake.
Mechanisms with the cb-type 'ENDP' **MUST NOT** be used on connections on which the server did not send a Certificate message.
This includes every connection on which the responder accepts early data, because it can only do so if it also accepts the pre-shared key ({{Section 4.3.10 of RFC9846}}).
The tls-server-end-point channel binding is also undefined if the signature algorithm of the server's certificate uses no hash function or more than one ({{Section 4.1 of RFC5929}}).
Mechanisms with the cb-type 'ENDP' cannot be used with such a certificate.

The tls-exporter channel binding type {{RFC9266}} uses the exporter_secret, which is only derived after the server's Finished message ({{Sections 7.1 and 7.5 of RFC9846}}).
This secret does not exist yet when the initiator sends the initiator-msg as early data (see [](#use-of-tls-13-early-data)).

Hence, only mechanisms with the cb-type 'NONE' can be used for an initiator-msg that is sent as early data.
TLS 1.3 defines an early exporter for use with early data ({{Section 7.5 of RFC9846}}).
A future document could define a cb-type based on it.
Such a document would have to take into account that every replay of a ClientHello yields the same early exporter value ({{Appendix F.5.1 of RFC9846}}).

The channel binding data is always taken from the TLS connection over which the HT authentication exchange is performed.
It does not depend on the channel binding, if any, of the authentication exchange during which the SASL-HT token was obtained.
For example, a SASL-HT token obtained after a SCRAM authentication without channel binding can be used with an HT mechanism with channel binding, like HT2-SHA-256-EXPR.
Conversely, a SASL-HT token obtained after an authentication with channel binding can be used with an HT mechanism without channel binding, like HT2-SHA-256-NONE.
When the responder issues a SASL-HT token, it evaluates the security of the connection over which the token was requested.
To prevent an attacker from downgrading a later HT authentication exchange to a weaker cb-type, or to no channel binding at all, the token can be pinned to a specific HT mechanism (see [](#requirements-for-the-applicationprotocol-extension)).

{{Section 4.1 of RFC9266}} permits the use of the tls-exporter channel binding for only one authentication mechanism instance per TLS connection.
If an HT authentication with the cb-type 'EXPR' fails, the initiator therefore needs a new TLS connection before it uses tls-exporter again, for example, with SCRAM.

The cb-type is part of the HT mechanism name, instead of using a generic "-PLUS" suffix as, e.g., SCRAM {{RFC5802}} does.
This allows the SASL-HT token to be pinned to a precise mechanism, including the channel binding type, and avoids the need for a separate negotiation of the channel binding type.
A future document can add support for another channel binding type.
Such a document defines a new cb-type and registers the corresponding HT2-* mechanisms as described in [](#iana-considerations).

# The HT Authentication Exchange

The authentication exchange consists of two messages: the initiator-msg and the responder-msg.
It takes one round trip if the application protocol can carry the initiator-msg in the authentication request and the success-response in the outcome message ({{Section 3 of RFC4422}}).
Each of these two features that the application protocol lacks costs an additional round trip.
Both messages allow the inclusion of Authentication Security Extensions (see [](#authentication-security-extensions)).

The following syntax specifications use the Augmented Backus-Naur Form (ABNF) notation as specified in {{RFC5234}}.

## Initiator Message {#initiator-first-message}

The authentication exchange starts with the initiator-msg, which the initiator sends to the responder.
The following ABNF defines the initiator-msg and the rules that it shares with the responder-msg:

~~~
initiator-msg          = initiator-msg-bare initiator-hashed-token
initiator-msg-bare     = authcid
                         NUL [ authzid ]
                         NUL initiator-ase
                         NUL
authcid                = 1*255SAFE ;; MUST accept up to 255 octets
authzid                = 1*SAFE    ;; MUST accept up to 255 octets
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

The initiator-msg consists of the following fields, in this order:

1. authcid: the authentication identity (see {{RFC4422}}), encoded as UTF-8 {{RFC3629}}.
2. authzid: the authorization identity (see {{RFC4422}}), encoded as UTF-8. This field is empty if the initiator does not send an authorization identity.
3. initiator-ase: the Initiator Authentication Security Extensions (see [](#authentication-security-extensions)), encoded as comma-separated key/value pairs. This field is empty if the initiator does not send any extensions.
4. initiator-hashed-token: the output of the HMAC function, as defined below.

Each of the first three fields is terminated by a null octet, even if the field is empty.
If only the authzid is empty, there are two consecutive null octets between the authcid and the initiator-ase.
If both the authzid and the initiator-ase are empty, there are three consecutive null octets between the authcid and the initiator-hashed-token.

The initiator-hashed-token is calculated over the complete initiator-msg-bare.
It therefore protects the integrity and authenticity of the authcid, the authzid and the Initiator Authentication Security Extensions.

The value of the initiator-hashed-token is defined as follows:

~~~
initiator-hashed-token := HMAC(token, initiator-hmac-message)
initiator-hmac-message := "Initiator"
                          || cb-data
                          || initiator-msg-bare
~~~

The definitions of the initiator-hashed-token and of the responder-hashed-token (see [](#success-response)) use the following notation:

* `||` denotes the concatenation of octet strings.
* HMAC(key, message) is the function defined in {{RFC2104}}, with H being the selected HT hash algorithm.
* token is the SASL-HT token string, encoded as UTF-8. It is the shared secret of the initiator and the responder.
* "Initiator" and "Responder" stand for the US-ASCII octets of these words, without a terminating null octet.
* cb-data is the channel binding data of the selected channel binding type.

The cb-data is the raw value that the specification of the channel binding type defines, for example, the 32 octets of exported keying material for the cb-type 'EXPR' ({{Section 2 of RFC9266}}).
It does not include the channel binding unique prefix and the colon that are described in {{Section 2.1 of RFC5056}}.

Both sides **MUST** use the SASL-HT token exactly as the responder issued it, without Unicode normalization and without decoding it, for example, from base64.
Both sides **MUST** calculate the HMACs over the exact octets of the initiator-msg-bare and of the success-response-bare that were sent.
The application protocol defines how the responder prepares the authcid before it looks up the SASL-HT tokens.

Since neither the authcid, the authzid, nor the initiator-ase can contain a null octet, the initiator-msg-bare ends with the third null octet of the initiator-msg.
The initiator-hashed-token consists of all remaining octets of the initiator-msg.
As it is the output of the HMAC function, it may itself contain null octets.
The initiator-hashed-token is exactly as long as the output of the selected HT hash algorithm.
If the received initiator-hashed-token has a different length, or if the initiator-msg does not match the grammar in any other way, the authentication **MUST** fail.

### Use of Early Data {#use-of-tls-13-early-data}

In this document, early data refers to TLS 1.3 0-RTT early data {{RFC9846}} and to application data that is sent in QUIC 0-RTT packets ({{Section 4.6 of RFC9001}}).

The initiator **MAY** send the initiator-msg as early data if the application-protocol-specific extension defines a profile for this use (see [](#requirements-for-the-applicationprotocol-extension)).
Otherwise, the initiator **MUST NOT** send the initiator-msg as early data.
{{Appendix F.5 of RFC9846}} and {{Section 9.2 of RFC9001}} require such a profile for every use of early data by an application protocol.

When the initiator sends the initiator-msg as early data, it has not yet received any TLS handshake message from the responder.
Of the cb-types defined in this document, only 'NONE' can be used in this case (see [](#channel-binding-considerations)).
The responder is authenticated only by its knowledge of the TLS pre-shared key (PSK), not by a certificate ({{Section 2.3 of RFC9846}}).
Therefore, the initiator **MUST NOT** send the initiator-msg as early data unless the PSK meets one of the following conditions:

* The initiator obtained the PSK on a TLS connection on which it verified the channel authentication of the responder as required in [](#applicability).
* The PSK is an external PSK that was provisioned for the responder.

Early data can be replayed ({{Section 2.3 of RFC9846}}).
An attacker who does not know the PSK can replay early data, but cannot complete the TLS handshake.
Until the TLS handshake has completed, the responder **MUST NOT** revoke or replace the SASL-HT token, and it **MUST NOT** count a failed authentication against the account.
The responder **MAY** send the responder-msg and the outcome message before the TLS handshake has completed.
It **MAY** also record the initiator-msgs that it received as early data in order to detect replays.
This is only reliable if an Authentication Security Extension makes each initiator-msg unique, because an initiator that uses the same SASL-HT token again can otherwise send an identical initiator-msg.
The responder **MUST NOT** act on the result of the authentication exchange in any other way until the TLS handshake has completed.

If the responder rejects the early data, the TLS handshake continues as a handshake without early data ({{Section 4.3.10 of RFC9846}}).
The initiator **MAY** then send an initiator-msg after the TLS handshake has completed.
If the SASL-HT token is pinned to a mechanism, the initiator uses this mechanism.
Otherwise, the initiator **SHOULD** use a mechanism with channel binding, preferably one with the cb-type 'EXPR'.

> With early data, the initiator can receive the responder-msg one round trip after its ClientHello, instead of two.
> This does not speed up effects that have to wait for the completion of the TLS handshake, for example, restoring the state of an earlier application-protocol session.

## Initiator Authentication

Upon receiving the initiator-msg, the responder looks up the valid SASL-HT tokens of the authcid.
A token is not valid if it is expired, revoked, or pinned to a mechanism other than the one in use (see [](#requirements-for-the-applicationprotocol-extension)).
There can be several valid tokens, for example, one for each device of a user.
The application-protocol-specific extension can provide data that narrows the lookup, for example, a client identifier.

For each of these tokens, the responder calculates the initiator-hashed-token and compares it with the received value.
If no calculated value is equal to the received value, the authentication **MUST** fail immediately.
Otherwise, the responder uses the matching token to calculate the responder-hashed-token.

The responder then checks the authzid.
If an authzid is provided, the responder **MUST** verify that the authcid is authorized to act as this authzid and that the SASL-HT token is permitted to be used for this authzid.
If either check fails, the authentication **MUST** fail.
Unless the responder restricted the SASL-HT token to certain authorization identities when it issued the token, the token is permitted to be used for every authzid that the authcid is authorized to act as.
If no authzid is provided, the authorization identity is derived from the authcid as described in {{RFC4422}}.
It does not depend on the authorization identity that was in effect when the SASL-HT token was obtained.
The authentication **MUST** also fail if the responder restricted the SASL-HT token to certain authorization identities and the derived authorization identity is not one of them.

> For example, an entity that performed a strong authentication with a second factor can later act as a different authorization identity without repeating the second factor.

Finally, the responder processes the Initiator Authentication Security Extensions as described in [](#authentication-security-extensions).
If they contain a mandatory Authentication Security Extension that the responder does not support, the responder **MUST** fail the authentication.
If the responder sends a failure-response in this case, the failure-description **SHOULD** be "unknown-mandatory-ase".

If all checks succeed, the initiator has been successfully authenticated.

## Responder Message

After processing the initiator-msg, the responder sends the responder-msg to the initiator.
If all checks described in [](#initiator-authentication) succeeded, the responder-msg is a success-response.
Otherwise, it is a failure-response.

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

The success-response consists of the following elements, in this order:

1. A null octet.
2. responder-ase: the Responder Authentication Security Extensions (see [](#authentication-security-extensions)), encoded as comma-separated key/value pairs. This field is empty if the responder does not send any extensions.
3. A null octet.
4. responder-hashed-token: the output of the HMAC function, as defined below.

Since the responder-ase cannot contain a null octet, the success-response-bare ends with the second null octet of the success-response.
The responder-hashed-token consists of all remaining octets.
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

The responder can use the responder-ase to send Authentication Security Extensions (see [](#authentication-security-extensions)).

If the responder-hashed-token is correct, the initiator knows that it was calculated by an entity that knows the SASL-HT token.
The initiator also knows that neither the initiator-msg-bare nor the success-response-bare was modified in transit.
With the cb-types 'ENDP' and 'NONE', the success-response is not bound to the TLS connection.
It then does not prove that the peer of the current TLS connection knows the SASL-HT token.

The initiator **MUST** verify the responder-hashed-token to achieve mutual authentication.
The initiator **MUST** consider the authentication as failed in each of the following cases, even if the responder indicated a successful outcome:

* The initiator did not receive a success-response, or the success-response does not match the grammar.
* The received responder-hashed-token is not equal to the value that the initiator calculated.
* The responder-ase contains a repeated key, or it contains a mandatory Authentication Security Extension that the initiator does not support (see [](#authentication-security-extensions)).

If the responder has already indicated a successful outcome in such a case, the initiator **SHOULD** close the connection.

### Failure Response

The failure-response consists of an octet with the value one (0x01), followed by the failure-description, which states the reason for the failure.

~~~
failure-description     = "unknown-user" /
                          "invalid-token" /
                          "unknown-mandatory-ase" /
                          "other-error" /
                          failure-description-ext
failure-description-ext = 1*SAFE ;; additional custom failure reasons
~~~

SASL does not allow additional data in the outcome message of a failed authentication ({{Section 3.6 of RFC4422}}).
Therefore, the responder sends the failure-response as a challenge, and the initiator answers it with an empty response.
The responder then indicates that the authentication failed.
The responder **MAY** instead indicate the failure without sending a failure-response, which saves a round trip.
In this case, the application protocol can convey the reason in its own error message.

The failure-descriptions have the following meaning:

* "unknown-user": The responder does not know the authcid.
* "invalid-token": No valid SASL-HT token of the authcid matches the received initiator-hashed-token (see [](#initiator-authentication)).
* "unknown-mandatory-ase": The initiator-ase contains a mandatory Authentication Security Extension that the responder does not support.
* "other-error": Any other reason, for example, that the authcid is not authorized to act as the authzid.

The initiator compares failure-descriptions case-sensitively and treats an unrecognized one as "other-error".
The responder can send "other-error" instead of the actual reason to avoid disclosing information.
To hide whether an account exists, the responder has to send the same failure-description for an unknown user and for an invalid token.

# Compliance with SASL Mechanism Requirements

This section provides the information that {{Section 5 of RFC4422}} requires from a SASL mechanism specification.

1. The mechanism names have the form HT2-\<hash-alg\>-\<cb-type\> (see [](#the-ht-family-of-mechanisms)).

2. The server-challenges and client-responses are defined in [](#the-ht-authentication-exchange).

   * HT is a client-first mechanism.
   * HT sends additional data with success (the success-response).
     If the server sends this data as a challenge, the client answers with an empty response.

3. HT is capable of transferring authorization identity strings from the client to the server.

4. HT does not offer a security layer.

5. HT protects the integrity of the authorization identity string.

# Authentication Security Extensions {#authentication-security-extensions}

Authentication Security Extensions (ASEs) are key/value pairs that are relevant to the authentication.
The initiator and the responder can exchange them during the authentication exchange.
ASEs provide for future extensibility.
They **MUST NOT** be used for application-level data.

The ASEs in a message can appear in any order.
Keys are compared as case-sensitive US-ASCII strings.
The "=" character separates the key from the value and cannot be part of either.
Hence, padded base64 is not supported.
ASEs that carry base64-encoded data have to use base64 without padding ({{Section 3.2 of RFC4648}}).
A key **MUST NOT** appear more than once in a message.
If a recipient receives a message with a repeated key, it **MUST** fail the authentication.

An ASE is mandatory if its key begins with the US-ASCII string "mandatory-".
If a message contains a mandatory ASE that the recipient does not support, the recipient **MUST** fail the authentication.
All other ASEs are optional.
The recipient **MUST** ignore optional ASEs that it does not support.

This document does not define any ASEs, and it does not create a registry for their keys.
An application-protocol-specific extension can define ASEs for its application protocol.
The definition of an ASE specifies its key, the format and meaning of its value, and whether the initiator, the responder, or both send it.
The prefix "mandatory-" is part of the key.

# Requirements for the Application-Protocol Extension {#requirements-for-the-applicationprotocol-extension}

The application-protocol-specific extension **MUST** provide a way for the initiator to request a SASL-HT token.
The SASL-HT token is a Unicode string.
Each time the responder issues a SASL-HT token, it **MUST** generate a new one with a cryptographically secure random number generator (see, for example, {{RFC4086}}).
The SASL-HT token **MUST** contain at least 128 bits of entropy.

The application-protocol-specific extension **SHOULD** allow the initiator to state which HT mechanism it intends to use with the requested token.
If the initiator states an HT mechanism, the token is pinned to this mechanism.
The responder **MUST** fail the authentication if a pinned token is used with any other mechanism.
Pinning prevents an attacker from downgrading the authentication to a weaker HT mechanism, for example, one without channel binding.

The application-protocol-specific extension **SHOULD** define a way for the initiator to request the rotation or revocation of a token.

The connection can break after the responder has accepted a token and before the initiator has received a new one.
If the responder revokes a token as soon as it accepts it, the initiator is then left without a valid token and has to authenticate with another SASL mechanism.
An application-protocol-specific extension can avoid this by keeping the old token valid until the initiator uses the new one.

The application-protocol-specific extension **MUST** specify which HT mechanisms, including their cb-type, are mandatory to implement for that application protocol.
This document does not mandate a specific HT mechanism, because the deployment constraints differ between application protocols.
For example, some channel binding types are unavailable if TLS is terminated by a separate entity.
The application-protocol-specific extension **SHOULD** make an HT mechanism with channel binding mandatory to implement, preferably one with the cb-type 'EXPR' (see [](#channel-binding-considerations)).

A responder **SHOULD** only advertise HT mechanisms whose channel binding type is available on the current connection.
For example, mechanisms with the cb-type 'UNIQ' are not advertised on TLS 1.3 connections, mechanisms with the cb-type 'ENDP' are not advertised on resumed connections, and mechanisms with the cb-type 'EXPR' are not advertised if the responder cannot obtain the tls-exporter channel binding data.
Since the number of HT mechanisms can be large, application protocols with limits on the length of the mechanism list **MAY** define that only a subset of the supported HT mechanisms is advertised.
If the SASL-HT token is pinned to a mechanism, the initiator already knows which mechanism it needs to use, even if the responder does not advertise it.

A pinned token cannot be used if its mechanism is not applicable to the current connection (see [](#channel-binding-considerations)).
For example, a token that is pinned to a mechanism with the cb-type 'ENDP' cannot be used on a resumed TLS connection.
In this case, the initiator has to establish a TLS connection without session resumption or authenticate with another SASL mechanism.

An application-protocol-specific extension that allows the initiator-msg to be sent as early data **MUST** define a profile for this use (see [](#use-of-tls-13-early-data)).
This profile **MUST** specify the following:

1. How the initiator learns, before it sends early data, that the responder accepts an initiator-msg in early data and which HT mechanisms the responder supports. As only mechanisms with the cb-type 'NONE' can be used in early data, both sides need to have at least one of these mechanisms in common.
2. Which data, besides the initiator-msg and the framing of the SASL profile, the initiator may send as early data. Such data is not protected by the initiator-hashed-token (see [](#security-considerations)).
3. How the responder prevents replays of the early data from having unwanted effects on the application protocol, including replays that reach different server instances ({{Appendix F.5 of RFC9846}}). Examples are deferring such effects until the TLS handshake has completed ({{Section 3 of RFC8470}}) and an Authentication Security Extension that allows the responder to detect a repeated initiator-msg.
4. How the responder learns that the TLS handshake has completed if TLS is terminated by a separate entity.
5. How the initiator proceeds if the responder rejects the early data.

If a SASL-HT token is pinned to a mechanism with the cb-type 'NONE' so that it can be used in early data, no authentication exchange that uses this token is bound to the TLS connection.
This also holds on a connection on which the responder rejected the early data.

If a SASL-HT token was used in early data, the responder **SHOULD** replace it with a new token after the TLS handshake of that connection has completed.
This limits how long an attacker who later learns the TLS PSK can use the initiator-msg (see [](#security-considerations)).
An application-protocol-specific extension that allows early data **SHOULD** provide a way for the responder to replace the token.

# Security Considerations {#security-considerations}

On TLS 1.2 or earlier, HT mechanisms **MUST NOT** be used unless the Extended Main Secret extension was negotiated.
This applies to all cb-types, including 'NONE'.
{{RFC7627}} specifies this extension under its original name "Extended Master Secret", and {{Appendix D of RFC9846}} renames it.

The responder **SHOULD** periodically require a full authentication with a strong SASL mechanism that does not use the SASL-HT token.

The security of the HT mechanism depends on SASL-HT tokens that an attacker cannot guess.
[](#requirements-for-the-applicationprotocol-extension) specifies how they are generated.

The responder **SHOULD** use a constant-time comparison function when it compares the received initiator-hashed-token with the calculated value.
This protects against timing attacks.

The responder **SHOULD** limit the lifetime of SASL-HT tokens, for example, by the number of uses or by the time since they were issued.

The responder has to store the SASL-HT token, or a value that is equivalent to it, because the token is the key of the HMAC.
An attacker who obtains the stored tokens can authenticate as the respective users until the tokens expire or are revoked.
A short token lifetime limits this risk.

Initiators **SHOULD** use HT mechanisms with channel binding whenever possible.

The channel binding types provide different security properties.
The cb-type 'EXPR' (tls-exporter) binds the authentication exchange to the specific TLS connection and **SHOULD** be preferred whenever it is available.
The cb-type 'ENDP' (tls-server-end-point) binds the authentication exchange only to the server's certificate.
It therefore does not protect against an attacker who possesses the private key of this certificate.
However, it remains useful if the cb-type 'EXPR' is unavailable, for example, because TLS is terminated by a separate entity.

The initiator-msg and the responder-msg do not contain a nonce.
Only the channel binding ties them to a TLS connection.
With the cb-types 'EXPR' and 'UNIQ', an initiator-msg is valid only on the TLS connection for which it was computed.
With the cb-type 'ENDP', it is valid on every TLS connection to a server that uses the same certificate.
With the cb-type 'NONE', it is valid on every connection.
Hence, an attacker who learns an initiator-msg with the cb-type 'ENDP' or 'NONE', for example, from an entity that terminates TLS, can use it to authenticate as the initiator for as long as the SASL-HT token is valid.
A short token lifetime limits this risk.

Sending the initiator-msg as early data gives up channel binding in exchange for lower latency.
TLS 1.3 does not guarantee forward secrecy for early data, which is protected only by keys derived from the TLS PSK ({{Section 2.3 of RFC9846}}).
The TLS PSK is unrelated to the SASL-HT token.
Every entity that knows the PSK can decrypt an initiator-msg sent as early data, even after the connection has ended.
An attacker could learn the PSK, for example, from a compromised session cache or a compromised session ticket encryption key.
An external PSK may also be known to other entities ({{Appendix F.8 of RFC9846}}).
As the cb-type is 'NONE', an attacker who has decrypted the initiator-msg can use it on a TLS connection of its own for as long as the SASL-HT token is valid.
Initiators therefore **SHOULD NOT** send an initiator-msg as early data under an external PSK that is known to entities other than the initiator and the responder.
Responders that accept an initiator-msg in early data **SHOULD** use session tickets that are lookup keys for a server-side database, and they **SHOULD** delete the PSK from this database when the ticket is used ({{Section 8.1 of RFC9846}}).
They also **SHOULD NOT** accept early data with the psk_ke key exchange mode ({{Section 4.3.9 of RFC9846}}).
The psk_dhe_ke mode does not protect the early data itself, but it protects the remainder of the connection, including the responder-msg and any new SASL-HT token, against an attacker who learns the PSK later.

Data that is sent as early data together with the initiator-msg is not protected by the initiator-hashed-token.
An entity that knows the PSK can modify such data without being detected, even if the TLS handshake completes afterwards, because the TLS handshake transcript does not include early data.
Parameters that affect the security of the authentication therefore **SHOULD** be carried in Authentication Security Extensions.

# IANA Considerations

Note to the RFC Editor: Replace "RFC XXXX" with the number of this document and remove this note.

IANA is requested to add the following family of SASL mechanisms to the "SASL Mechanisms" registry established by {{RFC4422}}:

> To: iana@iana.org
>
> Subject: Registration of a new SASL family HT2
>
> SASL mechanism name (or prefix for the family): HT2-*
>
> Security considerations:
>   [](#security-considerations) of RFC XXXX
>
> Published specification (optional, recommended):
>   RFC XXXX
>
> Person & email address to contact for further information:
> IETF Kitten WG \<kitten@ietf.org\>
>
> Intended usage: COMMON
>
> Owner/Change controller: IESG \<iesg@ietf.org\>
>
> Note: Members of this family MUST be explicitly registered
> using the "IETF Review" {{RFC8126}} registration procedure.
> Reviews MUST be requested on the Kitten WG mailing list
> \<kitten@ietf.org\> (or a successor designated by the responsible
> Security AD).

IANA is requested to add the following entry to the registration procedures of the "SASL Mechanisms" registry: For names beginning with "HT2-", see RFC XXXX.

IANA is also requested to register the following members of this family in the same registry, with the same security considerations, published specification, contact, intended usage, and owner as the family:

~~~
HT2-SHA-256-ENDP   HT2-SHA-512-ENDP   HT2-SHA3-512-ENDP
HT2-SHA-256-UNIQ   HT2-SHA-512-UNIQ   HT2-SHA3-512-UNIQ
HT2-SHA-256-EXPR   HT2-SHA-512-EXPR   HT2-SHA3-512-EXPR
HT2-SHA-256-NONE   HT2-SHA-512-NONE   HT2-SHA3-512-NONE
~~~


--- back

# Test Vectors {#test-vectors}

All values are hexadecimal unless they are enclosed in quotation marks.
Line breaks within a value are for display purposes only.
Both examples use the SASL-HT token "dGhpcyBpcyBhIHRlc3QgdG9rZW4", which is used as is and not decoded.

HT2-SHA-256-NONE without authzid and without Authentication Security Extensions:

~~~
authcid: "user"
cb-data: (empty)

initiator-hmac-message:
  496e69746961746f7275736572000000
initiator-hashed-token:
  f98d417675d5b481b13142855cafd0de1f3fc092ff9eecd3e4a8c74e29cf8168
initiator-msg:
  75736572000000f98d417675d5b481b13142855cafd0de1f3fc092ff9eecd3e4
  a8c74e29cf8168

responder-hmac-message:
  526573706f6e646572757365720000000000
responder-hashed-token:
  7abe659a1c11d22d725fda209724dd78ce7548df8258cfc14348411284001170
responder-msg:
  00007abe659a1c11d22d725fda209724dd78ce7548df8258cfc1434841128400
  1170
~~~

HT2-SHA-256-EXPR with authzid and Authentication Security Extensions:

~~~
authcid: "user"
authzid: "admin"
initiator-ase: "example=initiator"
responder-ase: "example=responder"
cb-data:
  000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f

initiator-hmac-message:
  496e69746961746f72000102030405060708090a0b0c0d0e0f10111213141516
  1718191a1b1c1d1e1f757365720061646d696e006578616d706c653d696e6974
  6961746f7200
initiator-hashed-token:
  46145f4cafd24e54900401f02d41c0696c2e2cd76490f5367ea9f881fba45cc3
initiator-msg:
  757365720061646d696e006578616d706c653d696e69746961746f720046145f
  4cafd24e54900401f02d41c0696c2e2cd76490f5367ea9f881fba45cc3

responder-hmac-message:
  526573706f6e646572000102030405060708090a0b0c0d0e0f10111213141516
  1718191a1b1c1d1e1f757365720061646d696e006578616d706c653d696e6974
  6961746f7200006578616d706c653d726573706f6e64657200
responder-hashed-token:
  12e9bfa051950130875065fcf02af22cf23d76dc2c769f9348650320415b940a
responder-msg:
  006578616d706c653d726573706f6e6465720012e9bfa051950130875065fcf0
  2af22cf23d76dc2c769f9348650320415b940a
~~~

# Acknowledgments
{:numbered="false"}

This document benefited from discussions on the KITTEN WG mailing list.
The authors especially thank Thijs Alkemade, Sam Whited, Simon Josefsson, and Alexey Melnikov for their comments.
Furthermore, the authors thank Alexander Würstlein, who devised the idea to pin the token to a SASL mechanism for increased security.
And last but not least, thanks to Matthew Wild for working on the -NONE variant of SASL-HT.
