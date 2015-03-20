# CC Core

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED",  "MAY", and "OPTIONAL" in this document are to be
interpreted as described in [RFC 2119].

------

## Abstract

CC Core library is a library implementing all the common algorithms and models
used by [CC Server], [CC Client] and [CC Frontend].

The library MUST implement the following:

1. [Object system]
1. [Object tracking system]
2. [Domain system]
3. [Plugin system]
4. [Common server functions]
5. [Common client functions]
6. [Common frontend functions]
7. Other *common* functions related to the more or less universal game engine
   yet unrelated to any particular specialization or implementation.

## Implementations

1. cc-core (aka libcc)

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

[Object system]: abstract.cc-core.object
[Object tracking system]: abstract.cc-core.objtracker
[Domain system]: abstract.cc-core.wdomain
[Plugin system]: abstract.cc-core.plugin
[Common server functions]: abstract.cc-core.server
[Common client functions]: abstract.cc-core.client
[Common frontend functions]: abstract.cc-core.frontend
[RFC 2119]: https://www.ietf.org/rfc/rfc2119.txt
