# CC Fronted

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED",  "MAY", and "OPTIONAL" in this document are to be
interpreted as described in [RFC 2119].

------

## Abstract

[server] <-> [client] <-> *frontend* <-> user-end subsystems

CC Frontend is the CC game engine's user-end. It deals with particular subsystem
implementations required to deliver content to the end user and to precess user
input data and send it back to the client.

User-end subsystems include but are not limited to:

* 3D rendering engine
* audio engine
* wwwwww
* wtf
* meh

## Implementations

1. cc-frontend-ogre: [implementation abstract], [code], [programmer's docs]

[RFC 2119]: https://www.ietf.org/rfc/rfc2119.txt
[server]: cc-server.md
[client]: cc-client.md
[code]: https://github.com/noko3/cc-frontend-ogre
[implementation abstract]: cc-core/frontend.md
[programmer's docs]: ../code/cc-frontend.md
