---
title: "🥔 (‮P̷̙̩̩̖̦̦̮̲͖͗̅͋̇̊o̷̢͚̼͎͉̙̩̻̱̊̂̽̀̅̚͟͡t̴̤̖̞͖̰̐̇̋̍̑̓̏̕͝ȁ̷̩̹͎͖̮͚͋͑̏̀̓̂͡͞ͅt̗̹̩̭͈̳̫͈͈̒͆̃̿̚͝͠o͖͓͈̩̻̤͎͐̐͐̅̂́͟‬) - HTTP, Inverted"
abbrev: "🥔"
category: std

docname: draft-thomson-ptth-potato-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Web and Internet Transport"
workgroup: "Protocol for Transposed Transactions over HTTP"
keyword:
 - "b̤͇̜̯̪̼̱̲͕͊͋̑͆̽̏́͑a̧̨̬͙̟̤̟̓͆̓̄̒̚ç̧͇̥͔͕̼͋̏͆̉̍͢ǩ̴͇͙͎̹̼̳̫͗̏̂̊̆̉̌͘͟͝w̸̗̼͔̲̗͍͙͎͋̈́̀̔̋̓̒͡a̸̡̲͍̱̥͎̦͐̋͌́͑̃̓̚ŗ̷̧̥̖̙̀͆̈͊͡d̗̲̦̻͚̥̐̌̐̐͂̄͠s̵̢͚͈̖̟̽͊̅̐͐͗͘͟͠"
 - recursion
 - "left-handed thread"
venue:
  group: "Protocol for Transposed Transactions over HTTP"
  type: "Working Group"
  mail: "ptth@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/ptth/"
  github: "martinthomson/potato"
  latest: "https://martinthomson.github.io/potato/draft-thomson-ptth-potato.html"

author:
 -
    fullname: "Martin Thomson"
    organization: Mozilla
    email: "mt@lowentropy.net"

normative:
  RFC9000:
    display: QUIC
  HTTP: RFC9110
  RFC9112:
    display: HTTP/1.1
  RFC9113:
    display: HTTP/2
  RFC9114:
    display: HTTP/3

informative:

...

--- abstract

This document defines 🥔 (‮P̷̙̩̩̖̦̦̮̲͖͗̅͋̇̊o̷̢͚̼͎͉̙̩̻̱̊̂̽̀̅̚͟͡t̴̤̖̞͖̰̐̇̋̍̑̓̏̕͝ȁ̷̩̹͎͖̮͚͋͑̏̀̓̂͡͞ͅt̗̹̩̭͈̳̫͈͈̒͆̃̿̚͝͠o͖͓͈̩̻̤͎͐̐͐̅̂́͟‬),
a suite of reversed versions of HTTP for origin servers.


--- middle

# Introduction

Operating an HTTP server that is accessable on the public internet
creates an unmanageable risk of denial of service
for many organizations,
especially smaller operators.
Content delivery networks (CDNs) are able to provide a measure of protection.
This helps, but only to a degree.
A CDN typically operates as a gateway,
which imposes requirements on origin servers
for reachability, security, and scalability
that can be operationally challenging.

An alternative deployment model has emerged as a means of addressing this concern,
where, rather than have the gateway initiate a connection to the origin,
the origin connects to the gateway.

~~~ aasvg
+--------+     +---------+      +----------+    +--------+
| Client |     | Gateway |      | Firewall |    | Origin |
+---+----+     +----+----+      +----+-----+    +---+----+
    |               |                |              |
    |               |<================ connect 🥔 ===+
    |               |                |              |
 ~~~~~~~~~~~~~~~~~~~~ some time later ~~~~~~~~~~~~~~~~~~~
    |               |                |              |
    +-- request --->|                |              |  | messages
    |               +-- request ------------------->|  | exchanged
    |               |                |              |  | over
    |               |<------------------ response --+  | existing
    |<-- response --+                |              |  | connection
    |               |                |              |
~~~

This arrangement has several advantages.
It greatly simplifies the configuration of firewalls,
which are better able to authorize outward-bound connections.
It also changes the way that the origin scales up
in the case where multiple server instances are needed.

This document defines alternative, "reversed", versions of HTTP {{HTTP}} protocols.
These protocols are all nearly identical to their "forward" counterparts,
with the exception that the client and server roles are inverted
after completing the transport and TLS layer establishment.

This document defines reversed equivalents to
HTTP/1.1 {{RFC9112}} in {{h1}},
HTTP/2 {{RFC9113}} in {{h2}},
and HTTP/3 {{RFC9114}} in {{h3}}.


## Comparative Notes

This is one of a set of different options in this space.
Other designs include
reverse tunnels {{?I-D.kazuho-ptth-ptth}}
and reverse HTTP transport {{?I-D.bt-httpbis-reverse-http}}.

These alternatives are all broadly capable of achieving the goal.

Key points of divergence exist around the use of tunnels
(for reverse tunnels)
and how different roles are authenticated and authorized.

There are some minor differences in use of terminology,
which need to be cleared up.


# Conventions and Definitions

{::boilerplate bcp14-tagged}

This document uses terminology from {{HTTP}}.

Because having roles reversed can be especially confusing,
this document tries to be consistent in its use of language.

The terms *client* and *server*,
when unqualified,
refer to the HTTP client and HTTP server roles respectively.

In this document, a *gateway* will generally be the HTTP client
and an *origin server* will generally be the HTTP server.
These terms will be used where it makes sense.

Where it is necessary to identify a client or server role
outside of the context of reversed HTTP,
the term will be qualified.
This typically will use the protocol where the role is used.
For example, "TLS client role" or "acting as QUIC client".


# Overview and Scope

This document describes how to establish reversed HTTP connections.

The overall approach is
to allocate new Application-Layer Protocol Negotiation (ALPN) {{!ALPN=RFC7301}}
identifiers to each reversed HTTP version.

The origin server acts in the client role
for establishing the transport and security layers of a connection
to the gateway, which provides a server for those layers.
That is, for HTTP/1.1 and HTTP/2,
the origin server is the TCP and TLS client
and the gateway is the TCP and TLS server.
For HTTP/3, the origin server is the QUIC client
and the gateway is the QUIC server.

If the gateway selects the reversed HTTP version
in the protocol negotiation,
the corresponding HTTP version is conducted
with the usual roles reversed.
The gateway becomes the HTTP client
and the origin server becomes the HTTP server.
No other changes are made to the protocol.

The document explores some of the implications of this design,
including authorization ({{auth-gateway}} and {{auth-origin}}),
and interactions with some protocol features.
However, there are numerous factors that are relevant
when choosing an appropriate server deployment architecture.
This document will address only those
that are relevant to the design of the protocol
and essential to its secure and correct operation.

This document does not define a protocol
that allows both endpoints to make requests over the same connection.
Separate connections can be used
if requests need to be exchanged in both directions.
Alternatively, tunnels (e.g., CONNECT or variants {{?RFC9298}})
within a regular HTTP connection
and a 🥔 variant can use that tunnel.
Finally, a 🥔 connection could also be established
and a tunnel with 🥔 variant inside,
but the role inversions
and the authentication and authorization that are involved
could be more confusing than helpful.


# Reversed HTTP

This section defines the basic operation of 🥔
for each major HTTP version.

All versions of 🥔 require special handling
for questions of server authority.
Authorizing the origin server is discussed in {{auth-origin}}.
Similarly the means by which a gateway authorizes
an origin server are discussed in {{auth-origin}}.

Most HTTP features,
including extensions to specific HTTP versions,
are unaffected by the reversal of the protocol.

Only those features that depend on lower protocols layers
that also depend on assumptions
about how the the TLS or transport-layer role
relates to the HTTP client or server role.
Such features cannot be used without additional profiling.

The features that cannot be used with 🥔
include:
the Client-Cert HTTP field {{?RFC9440}}.

A small adjustment to the operation of
the HTTP/3 Datagram extension {{!HTTP-DGRAM=RFC9297}}
is described in {{h3}}.


## 🥔 for HTTP/1.1 {#h1}

A reversed version of HTTP/1.1 {{RFC9112}}
is identified by the ALPN label "Ɩɥ"
or the byte sequence 0xc6, 0x96, 0xc9, 0xa5.

To negotiate the use of 🥔 for HTTP/1.1,
an origin server advertises the "Ɩɥ" token
in its TLS handshake using ALPN {{ALPN}}
and a gateway selects that token.

Once a TLS connection is established,
the origin server (as a TLS client) becomes the HTTP server
and the gateway (as TLS server) becomes the HTTP client.
Messages sent by the gateway are HTTP requests
and messages from the origin server are HTTP responses.

HTTP/1.1 depends only on an undifferentiated stream of bytes.
No special considerations apply to this version.


## 🥔 for HTTP/2 {#h2}

A reversed version of HTTP/2 {{RFC9113}}
is identified by the ALPN label "Շɥ"
or the byte sequence 0xd5, 0x87, 0xc9, 0xa5.

To negotiate the use of 🥔 for HTTP/2,
an origin server advertises the "Շɥ" token
in its TLS handshake using ALPN {{ALPN}}
and a gateway selects that token.

Once a TLS connection is established,
the origin server (as a TLS client) becomes the HTTP/2 server
and the gateway (as TLS server) becomes the HTTP/2 client.
Each send a preface ({{Section 3.4 of RFC9113}})
and establishes an HTTP connection.

HTTP/2 depends only on an undifferentiated stream of bytes.
No changes are necessary to the base protocol.

In operation, the gateway (as HTTP/2 client) initiates requests
on odd-numbered streams,
just like a regular HTTP/2 connection.
Any push promises from the origin server (as HTTP server)
are sent on even-numbered streams.


## 🥔 for HTTP/3 {#h3}

A reversed version of HTTP/3 {{RFC9114}}
is identified by the ALPN label "Ɛɥ"
or the byte sequence 0xc6, 0x90, 0xc9, 0xa5.

To negotiate the use of 🥔 for HTTP/3,
an origin server advertises the "Ɛɥ" token
in its QUIC handshake using ALPN {{ALPN}}
and a gateway selects that token.

Once a QUIC connection is established,
the origin server (as a QUIC client) becomes the HTTP/3 server
and the gateway (as QUIC server) becomes the HTTP/3 client.

Unlike HTTP/2, the streaming layer that HTTP/3 uses
is provided by QUIC.
Therefore, the identifiers given to streams change.
This should not be visible to the HTTP/3 layer;
the HTTP/3 design generally does not depend on stream identifiers
being in any particular form.

One exception to this is the Quarter Stream ID concept
introduced in {{Section 2.1 of !HTTP-DGRAM=RFC9297}}.
Because requests in reversed HTTP/3 are made
on bi-directional, server-initiated streams,
those identifiers end with two bits (0b01);
see {{Section 2.1 of RFC9000}}.
To construct a Quarter Stream ID from a stream identifier,
any remainder is discarded.
To construct a stream identifier from a Quarter Stream ID
in reversed HTTP/3,
the value is multiplied by 4,
then the stream type (0b01) is added.
This adjustment only requires an understanding of the type of QUIC stream
that the HTTP client uses to make requests,
which works for regular HTTP/3 as well.

{:aside}
> Note that the same Quarter Stream ID adjustment is safe to use
> in a regular HTTP/3 implementation of HTTP datagrams.

Any extension that makes similar assumptions
about the structure of stream identifiers
can be adjusted in a similar manner.


# Authorizing Origin Servers {#auth-origin}

Authorization arrangements between gateways and origin servers
are often privately arranged.
This section discusses a range of options that are available
for origin servers to provide proof of authorization.

* Newly-defined HTTP/2 or HTTP/3 frames ({{auth-frames}})

* TLS client certificate authentication ({{auth-cert}})

* HTTP requests ({{auth-http}})

Of these options,
using HTTP frames is preferred
because it introduces the fewest integration challenges.

How gateways choose to authorize origin servers
is a matter for deployments.
An origin server might be authorized
for all requests to an origin
or for only a subset of requests.
A gateway could use HTTP method, URL,
or any other criteria a gateway chooses
to decide how to route messages.
Gateways can use input from the origin server,
provided in any one of the authorization options in this section,
to inform this choice.


## HTTP Frames {#auth-frames}

As soon as a reversed connection is established,
an origin server can offer a gateway proof of authorization
by sending an HTTP frame on the control channel.

Two modes are offered:

1. A single POTATO_AUTHORIZATION frame sent by the origin server;
   see {{auth-frame-uni}}.

2. A challenge-response exchange,
   where the gateway sends a POTATO_AUTHORIZE frame
   and the origin server responds with a POTATO_AUTHORIZATION frame;
   see {{auth-frame-cr}}.

It is expected that both gateway and origin server
have previously agreed which of these options
will be used.

Multiple POTATO_AUTHORIZATION frames can be sent,
either unilaterally or in response to a POTATO_AUTHORIZE,
to establish authorization for different purposes.

These options are only available in HTTP/2 and HTTP/3.
HTTP/1.1 has no means of exchanging frames.

The content of POTATO_AUTHORIZATION and POTATO_AUTHORIZE frames
is not specified in this document.
The content of authorization messages is a matter for private agreement
between gateway and origin server.

TODO: Should we add a parameter that identifies an authorization method,
so that future work can identify a specific scheme or format?


### Unilateral Authorization {#auth-frame-uni}

An origin server that establishes authorization with a gateway
using a bearer token or simple signature scheme
can use unilateral authorization.

~~~ aasvg
+---------+                       +--------+
| Gateway |                       | Origin |
+----+----+                       +---+----+
     |                                |
     |<================ connect 🥔 ====+
     |                                |
     |<------ POTATO_AUTHORIZATION ---+
     |                                |
~~~
{: #f-unilateral title="Unilateral Authorization"}

In this mode, the origin server sends a POTATO_AUTHORIZATION frame
at any time after establishing a 🥔 connection
(though ideally immediately afterwards).
This frame needs to contain all the information necessary to authorize
the forwarding of requests to the origin server.

An origin server can refresh this information at any time
by sending another POTATO_AUTHORIZATION frame with the same authorization identifier.


### Challenge-Response Authorization {#auth-frame-cr}

More complex authorization might involve a challenge-response exchange.
This could be used by a gateway confirm that the origin server has live access
to the secrets that are used to establish authorization.

~~~ aasvg
+---------+                       +--------+
| Gateway |                       | Origin |
+----+----+                       +---+----+
     |                                |
     |<================ connect 🥔 ====+
     |                                |
     +--- POTATO_AUTHORIZE ---------->|
     |                                |
     |<------ POTATO_AUTHORIZATION ---+
     |                                |
~~~
{: #f-challenge title="Unilateral Authorization"}

In this mode, the gateway sends a POTATO_AUTHORIZE frame
(again, ideally immediately after a connection is established)
and the origin server responds with a POTATO_AUTHORIZATION frame
with the same authorization identifier.

An origin server MUST answer every POTATO_AUTHORIZE frame
with a POTATO_AUTHORIZATION frame in a timely fashion.
After accounting for delays due to processing and any packet loss recovery,
a gateway MUST treat a failure to answer a challenge as a connection error.

If the origin server cannot provide an answer
that it knows will satisfy the challenge,
it responds with a POTATO_AUTHORIZATION frame
that contains an empty Authorization field.


### Authorization Identifiers {#auth-frame-id}

*[authorization identifier]: #auth-frame-id
*[authorization identifiers]: #auth-frame-id

The frames defined in Sections {{<frame-authorization}} and {{<frame-authorize}}
both carry an authorization identifier.

An authorization identifier is encoded as a variable-length integer
using the QUIC encoding (see {{Section 17.1 of RFC9000}}).

Only the most recent frame that carries the same identifier
is active.
This allows an origin server to update unilateral authentication
by sending a fresh POTATO_AUTHORIZATION frame with an existing identifier
or a gateway to provide a fresh challenge
by sending a POTATO_AUTHORIZE frame.

The identifier allows an origin server to have multiple
active pieces of authorization information
and to update that information over time.

The identifier space for each type of POTATO_AUTHORIZATION frame
(unilateral or challenge response)
is distinct.
This allows both modes of authorization exchange to be used concurrently.

Other than the bounds imposed by its encoding,
no constraints are placed on the values that can be used
for authorization identifiers.
Smaller values are only preferable for their smaller encoding.

The number of active authorization identifiers is potentially very large
A gateway is not obligated to retain authorization information.
It can discard or disregard authorization information
as it chooses,
retaining only those it considers relevant.
A gateway needs to consider denial of service risk
when processing authorizations, especially unilateral authorization;
see {{Section 10.5 of RFC9113}} and {{Section 10.5 of RFC9114}}.


### POTATO_AUTHORIZATION Frame {#frame-authorization}

*[POTATO_AUTHORIZATION]: #frame-authorization
*[protocol error]: #frame-authorization

A POTATO_AUTHORIZATION frame
carries information that a gateway uses
to guide authorization decisions about an origin server.

The content of this frame is unspecified,
with the exception of an authorization identifier
(see {{auth-frame-id}})
the frame otherwise contains opaque authorization information.

{{f-authorization}} shows the contents of the POTATO_AUTHORIZATION frame,
following the syntax of {{Section 1.3 of RFC9000}}.
This does not show the details of the frame header,
which varies based on HTTP protocol version;
see {{Section 4.1 of RFC9113}} and {{Section 7.1 of RFC9114}}.

~~~
POTATO_AUTHORIZATION Frame {
  Identifier (i),
  Authorization (..),
}
~~~
{: #f-authorization title="POTATO_AUTHORIZATION Frame Format"}

POTATO_AUTHORIZATION frames contain:

Identifier:

: A variable-length integer containing an authorization identifier
  for the authorization that this frame establishes or updates.

Authorization:

: An arbitrary amount of opaque data that conveys authorization information.

There are two types of POTATO_AUTHORIZATION frame:
one for establishing authorization unilaterally ({{auth-frame-uni}})
and one for answering a challenge ({{auth-frame-cr}}).
The codepoints for these frames are enumerated in {{t-codepoints}}.

|                    | HTTP/2     | HTTP/3     |
|:-------------------|:-----------|:-----------|
| Unilateral         | 0xTBD      | 0xTBD      |
| Challenge Response | 0xTBD      | 0xTBD      |
{: #t-codepoints title="Codepoints for POTATO_AUTHORIZATION Frames"}

A POTATO_AUTHORIZATION frame MUST be sent on the control stream of the protocol;
that is, an HTTP/2 frame contains a Stream Identifier stream 0 ({{Section 5.1.1 of RFC9113}})
and is sent on the HTTP/3 control stream ({{Section 6.2.1 of RFC9114}}).
A gateway MUST treat receipt of this frame on any other stream
as a protocol error.

A protocol error means using a connection-level
PROTOCOL_ERROR in HTTP/2 ({{Section 7 of RFC9113}})
or H3_GENERAL_PROTOCOL_ERROR in HTTP/3 ({{Section 8.1 of RFC9114}}).

The challenge response variant of POTATO_AUTHORIZATION is sent exactly once
in response to a POTATO_AUTHORIZE frame sent by the gateway.
A gateway MUST treat the receipt of a challenge response POTATO_AUTHORIZE frame
with an identifier that has either not be sent or has already been answered
as a protocol error.

A gateway MUST NOT send this frame.
An origin server MUST treat receipt of this frame as a protocol error.


### POTATO_AUTHORIZE Frame {#frame-authorize}

*[POTATO_AUTHORIZE]: #frame-authorize

The POTATO_AUTHORIZE frame is sent by a gateway
to request that an origin server offer proof of authorization.

The content of this frame is unspecified,
with the exception of an authorization identifier
(see {{auth-frame-id}})
the frame otherwise contains an opaque challenge.

{{f-authorize}} shows the contents of the POTATO_AUTHORIZE frame,
following the syntax of {{Section 1.3 of RFC9000}}.
This does not show the details of the frame header,
which varies based on HTTP protocol version;
see {{Section 4.1 of RFC9113}} and {{Section 7.1 of RFC9114}}.

~~~
POTATO_AUTHORIZE Frame {
  Identifier (i),
  Challenge (..),
}
~~~
{: #f-authorize title="POTATO_AUTHORIZE Frame Format"}


POTATO_AUTHORIZE frames contain:

Identifier:

: A variable-length integer containing an authorization identifier
  for the authorization that this frame is requesting.

Challenge:

: An arbitrary amount of opaque data that conveys a challenge
  that the origin server needs to answer.

A POTATO_AUTHORIZE frame MUST be sent on the control stream of the protocol;
that is, an HTTP/2 frame contains a Stream Identifier stream 0 ({{Section 5.1.1 of RFC9113}})
and is sent on the HTTP/3 control stream ({{Section 6.2.1 of RFC9114}}).
An origin server MUST treat receipt of this frame on any other stream
as a protocol error; see {{frame-authorization}}.

An origin server MUST NOT send this frame.
A gateway MUST treat receipt of this frame as a protocol error.


## TLS Client Certificates {#auth-cert}

TLS client certificates can be used to authenticate TLS clients.
That authentication could be used as the basis of authorization.

The choice of how to authenticate a client certificate is complex.
Multiple options are possible,
each with different operational and deployment properties:

* The gateway could use the same public key infrastructure (PKI) as the certificate
  that the gateway itself offers (see {{auth-gateway}}).

* A completely separate PKI could be used.
  This includes a PKI managed by the gateway.

* Self-signed certificates could be mapped
  to specific authorizations.

This option might introduce some challenges in implementation or deployment.
Because the TLS connection that is established to the gateway
uses the same endpoint as other clients,
the TLS server software would need to make its protocol selection
before deciding to request a client certificate.


## HTTP Request {#auth-http}

Once a 🥔 connection is established,
the gateway could make a request to a pre-arranged resource.

This request could be used to retrieve a shared secret
that authorizes the origin server.

~~~http
GET /some/prearranged/resource HTTP/1.1
Host: origin.example

~~~

The origin server replies
and presents evidence of its authorization:

~~~http
HTTP/1.1 200 OK

{some prearranged secret}
~~~

However, this is trivially vulnerable
to impersonation attack
if an adversary is able to capture the secret.

A marginally more complex and more secure exchange
might involve the origin server producing a signed object
that covers a challenge produced by the gateway.


## Authorization for Limited Path Scope

A gateway does not need to authorize an origin server
to serve all requests for an origin.
A gateway might direct only a subset of URLs to a specific origin.

Nor does a gateway need to limit its authorization
to a single origin.
A gateway could send requests for multiple origins,
varying host or port as configured.

The choice of which requests are forwarded to an origin server
is a matter for gateway policy.
That policy might be guided by the choice of credential
presented by the origin server.

If a HTTP request is used
to authorize the origin server,
the response might include information
that guides the gateway in determining
which requests are forwarded over the connection.
This could be as simple as
having the origin server list path prefixes that it can serve
or it could be bound to the credentials that are offered.

This might be used to enable different deployment architectures
where the one logical origin server is distributed
across multiple instances,
with different paths being served by different hosts.

This approach is also compatible with a gateway
that makes regular HTTP connections to some origin server nodes.
A gateway might forward requests
for the one origin
to origin servers that use both regular and reversed HTTP
based on whatever policy it chooses.


# Authenticating Gateways {#auth-gateway}

An origin server MUST authenticate a gateway
unless an alternative means of authentication
is privately arranged.

In all 🥔 variants,
when the the origin server establishes a TLS connection
to the gateway,
it confirms the identity of the gateway
according to the rules of the respective, non-🥔, HTTP version.

The rules in {{Section 4.3 of HTTP}}
regarding how clients determine whether a server can answer a request
are applied in reverse.
That is, an origin server that cannot successfully determine
that a gateway is authoritative for resources
MUST NOT answer requests from that gateway.

Because the server and client roles are reversed,
some methods for expanding the scope that a server can claim authority for
are invalidated.
Mechanisms like the ORIGIN frame {{?ORIGIN=RFC8336}} remain valid
as a means of limiting scope.

These requirements do not exist to provide protection against impersonation,
which is generally the reason to require that a server establish authority.
They exist to protect things like the confidentiality of responses.

TODO: For discovery, should this use
generic SVCB records, HTTPS records, or a new RR type?
It seems like HTTPS will work just fine for this.


# TLS Early Data {#early}

A gateway can use TLS session resumption
to make establishing connections more efficient.
This includes the possibility of enabling TLS early data.

Unlike in regular HTTP
where a client can use TLS early data to make a request,
reversed HTTP gives the server an opportunity to speak first.
This has little value,
as an HTTP server generally has to wait for requests.

This provides similar properties to the first flight of server application data
in a TLS 1.3 connection without early data.
There, the server is able to send first.

Though that data has no replay risk,
the data that a server might send in any HTTP version without a request
is unlikely to produce side effects
that might be a problem if replayed.

An origin can use early data to
reduce the latency of settings
or pre-populate header compression state.
These both only apply to HTTP/2 and HTTP/3.
These uses can avoid any replay attack risk,
as these do not cause side effects beyond the connection state.

For a gateway,
the first flight of application data can be used to make requests.
However, this data is sent prior to receiving client certificates
if those are used to authorize the origin server; see {{auth-cert}}.
This flight might be used to initiate a request to authorize the origin server,
such as the option described in {{auth-http}}.


# Scalability, Availability, and Connection Management {#sacm}

A gateway that is configured to make connections to an origin server
is able to make connections as needed.
The origin server might deploy a load balancer to manage inbound connections.
When roles are reversed,
having the origin server be responsible for connection establishment
can mean that the gateway cannot assume that it is able
to make new connections as demand increases.

This can mean that origin servers have a greater control
over their availability and service scaling.
Where an origin server that might need to scale up
to handle increased demand
might otherwise need to arrange for load balancing infrastructure,
that becomes something that the gateway assumes more responsibilty for.

As a passive participant,
a gateway is not able to act if an origin server goes offline.
The origin server is responsible for establishing connections
when it becomes available.

This can present scaling challenges
as a gateway cannot make additional connections
on the assumption that origin servers will scale to meet increased demand.
Gateways can attempt to make additional requests over existing connections,
but origin servers can use protocol features
designed to limit resource commitment --
such as stream limits and flow control --
to manage load.

This document does not define any mechanism
that might allow the gateway to communicate
changes in demand for capacity to origin server instances.
Defining mechanisms to help
with adding or removing capacity on demand
is a matter for future work.

The use of reversed HTTP/1.1 presents particular difficulty
for connection management,
which is borne by the origin server.
The lack of any concurrency features in that protocol
means that origin servers that use 🥔 for HTTP/1.1
will need to manage a pool of connections
if the gateway needs to handle requests
with any amount of concurrency or volume.
Consequently, a choice to use it is inadvisable
except for very specific conditions.


# Security Considerations

Using 🥔 changes the denial of service profile
for origin servers that rely on it.
Such servers are able to use different tools
to manage their reachability.

A gateway becomes a more central part of managing load,
but the gateway no longer has direct control over connection establishment.
This alters how gateways and origin servers need to be configured
to handle scaling, availability, and connections;
see {{sacm}} for details.

Other than these changes, the security considerations of HTTP
and the specific HTTP version in use apply in full.


# IANA Considerations

TODO: Register ALPN labels.


--- back


# Acknowledgments
{:numbered="false"}

This draft is based on discussions with many people.
Both <contact asciiFullname="Kazuho Oku" fullname="奥 一穂"/>
and {{{Andrew McGregor}}} both made helpful contributions.
