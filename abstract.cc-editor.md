# ChanCity editor

Subj is yet to be developed.  
Purpose: CREATE.

There are several ways to design the editor:

1. Frontend extension(s)
2. Standalone all-in-one application
3. Set of standalone tools
4. Converters for third-party formats

Explanation for either of these design models is not a subject of this document.
Below you will find the description of what an editor should implement.

### Table of contents
1. [World editor](#world-editor)
  1. [Terrain geometry editor](#terrain-geometry-editor)
  2. [Map editor](#map-editor)
  3. [Point set editor](#point-set-editor)
  4. [Objects along path](#objects-along-path)
  5. [Objects across region](#objects-across-region)
  6. [Objects throughout volume](#objects-throughout-volume)
  7. [Weather editor](#weather-editor)
2. [Object editor](#object-editor)
  1. [Geometry editor](#geometry-editor)
  2. [Material editor](#material-editor)
  3. [Animation editor](#animation-editor)
  3. [Object physics editor](#object-physics-editor)
  4. [Object interaction editor](#object-interaction-editor)
  5. [Object attributes editor](#object-attributes-editor)
3. [Staging editor](#staging-editor)
  0. [Stage editor](#stage-editor)
  0. [Actors editor](#actors-editor)
  0. [Act editor](#act-editor)
  0. [Script editor](#script-editor)
4. [Plugins](#plugins)
5. [Killer features](#killer-features)

## World editor
### Terrain geometry editor
### Point set editor
### Objects along path
### Objects across region
### Objects throughout volume
### Weather editor

## Object editor

This component enables user to edit objects themselves and their properties.

### Geometry editor

--

### Material editor
#### Texture editor
#### Shader editor
#### Physics-based material description

### Animation editor



### Object physics editor
### Object interaction editor
### Object attributes editor

## Staging editor
### Stage editor
### Actors editor
### Act editor
### Script editor

## Plugins

For the game engine, various content can be generated on the fly: [trees],
[buildings] [animals] and such). That content should be available to play with
in the editor.  

## Killer features

These are completely up to you. Invent or reuse something and make your editor
the best one!

## Implementations

1. cc-editor (TBA)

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
