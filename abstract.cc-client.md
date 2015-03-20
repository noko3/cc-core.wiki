# CC Client

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED",  "MAY", and "OPTIONAL" in this document are to be
interpreted as described in [RFC 2119].

-----

## Abstract

[server] <-> client <-> [frontend]

CC Client is the component that:

1. Receives all the needed data from the [server], processes it and provides it
   in a handy form to the [frontend]
2. Implements i/o interfaces for the frontend
3. Receives input data from the frontend, processes it and transmits it to the
   server

## Implementations

1. cc-client: [implementation abstract], [code], [programmer's docs]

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
[frontend]: cc-frontend
[code]: https://github.com/noko3/cc-client
[implementation abstract]: cc-core.client
[programmer's docs]: code.cc-client
