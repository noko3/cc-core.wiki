# CC documentation

CC engine is being developed for the ChanCity game project (keywords: large
open world, first person, shooter).  
The engine aims to provide all subjects of the game making chain with flexible,
fast, lightweight and handy tools.

* For the coders, there shall be a handy and extendable codebase;
* For the game world designers, there shall be an easy to use powerful toolkit;
* For the modellers, there shall be a set of tools to convert models from their
  favourite 3D editing software format into the CC engine format;
* For the game process designers and storywriters, there shall be a powerful
  scripting engine.

CC engine is going to be a client-server type game engine still being able to
run in a single-user mode.  
It is designed to refrain from utilizing any particular subsystem
implementation, giving the application creators an ability to attach favourable
components.

Components of CC engine:

1. Core library (cc-core, libcc): common models and algorithms.
   [abstract](abstract.cc-core),
   [code](https://github.com/noko3/cc-core),
   [programmer's docs](code.cc-core)
2. CC Server:
   [abstract](abstract.cc-server),
   [programmer's docs](code.cc-server)
3. CC Client:
   [abstract](abstract.cc-client),
   [programmer's docs](code.cc-client)
4. CC Frontend:
   [abstract](abstract.cc-frontend),
   [programmer's docs](code.cc-frontend)

Editor is not a part of cc-core since it only extends a final client
implementation.

Known final CC Engine implementations:

1. ChanCity engine: [cc-server], [cc-client], [cc-frontend-ogre], cc-editor-ogre
  1. Network library: [libenet](http://enet.bespin.org/)
  2. Physics library: [bullet3](https://github.com/bulletphysics/bullet3)
  3. 3D Rendering engine: [Ogre3D](http://www.ogre3d.org/) with plugins
  4. Audio engine: OpenAL
  5. User input engine: OIS
  6. Scripting engine: Lua or Python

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

[cc-server]: https://github.com/noko3/cc-server
[cc-client]: https://github.com/noko3/cc-client
[cc-frontend-ogre]: https://github.com/noko3/cc-frontend-ogre
