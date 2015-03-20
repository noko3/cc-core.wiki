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

<!--- Navigation -->
------
###### CC Core Wiki navigation
**[Home][H]**           | **CC Core components**
:-----------------------|:------------------------
[Core abstract][AL]     | [Objects][ALOBJ]
[Server abstract][AS]   | [Object tracker][ALOTR]
[Client abstract][AC]   | [World domains][ALWDM]
[Frontend abstract][AF] | [Plugins][ALPLG]
[Editor abstract][AE]   | [Server][ALSRV]
                        | [Client][ALCLI]
                        | [Frontend][ALFRO]
[H]: Home
[AL]: abstract.cc-core
[AS]: abstract.cc-server
[AC]: abstract.cc-client
[AF]: abstract.cc-frontend
[AE]: abstract.cc-editor
[ALOBJ]: abstract.cc-core.object
[ALOTR]: abstract.cc-core.objtracker
[ALWDM]: abstract.cc-core.wdomain
[ALPLG]: abstract.cc-core.plugin
[ALSRV]: abstract.cc-core.server
[ALCLI]: abstract.cc-core.client
[ALFRO]: abstract.cc-core.frontend
<!--- /Navigation -->

[RFC 2119]: https://www.ietf.org/rfc/rfc2119.txt
[server]: cc-server
[client]: cc-client
[code]: https://github.com/noko3/cc-frontend-ogre
[implementation abstract]: cc-core.frontend
[programmer's docs]: code.cc-frontend
