# Glossary

| Term | Meaning |
|---|---|
| Animation set | A list of scripts to play. See [Animation modes](52-animation-modes.md#track-8--12--count-bytes). |
| Attachment | Additional data of an entity, such as an entity for collision. See [Entities](42-entities.md#attachments). |
| Bone | A point of a skeleton. It moves parts of a model. See [Skins](50-skins.md#bone-8-bytes). |
| Channel | One number that changes with the time in an animation, see [Animations](51-animations.md#channels), or one property of an item in a script, see [Scripts](30-scripts.md#channels). |
| Channel sound | A sound of a zone that is also audible in zones near it. See [Maps](20-maps.md#channel-sounds). |
| Class | The first u32 in the data of many EDB records. It gives the type of object. See [EDB](12-edb.md#objects). |
| Capsule | A volume with the same distance to a line on all sides, like a cylinder with round ends. See [Forms](42-entities.md#forms). |
| Color group | A list of placements whose color sets change together. See [Maps](20-maps.md#colorgroup-8-bytes). |
| Controller | The changes of an item of a script in time. See [Scripts](30-scripts.md#controller-12--8--channel_count-bytes). |
| Data file | A file with the contents of the listed files. Its extension is a number, such as `FILELIST.000`. |
| Detail level | An entity that the game draws in place of another one at some distances. See [EDB records](13-edb-records.md#detail-levels). |
| EDB | A file with the extension `.edb`. It contains the data of a level, an object or a screen. See [EDB](12-edb.md). |
| Emitter | The object that a particle system is attached to. See [Particles](44-particles.md). |
| Entity | A visible object, or a part of a level. See [Entities](42-entities.md). |
| File list | The index `FILELIST.BIN`. See [File list](11-file-list.md). |
| Font | The positions of the characters in a texture. See [Fonts](73-fonts.md). |
| Global hashcode | A hashcode with the highest bit 0. It is valid outside its file. |
| Frame | The unit of time in an animation or a script. See [Animations](51-animations.md) and [Scripts](30-scripts.md). |
| GS | The graphics chip of the console |
| GUIB | The format of `panel.bin` and `titles.bin`, named after its magic value. See [Screens](74-screens.md). |
| Hashcode | A 32-bit number that identifies a file, or a record in an EDB. The game finds them with it. |
| Item | In a script: something that a command creates, such as an entity or a sound. See [Scripts](30-scripts.md). In a screen: a picture, text or box. See [Screens](74-screens.md). |
| Key | The values of a channel at one time. See [Scripts](30-scripts.md#key-4--4--n-bytes). |
| Layer | A strip that the game draws on top of the strip before it. See [Meshes](43-meshes.md#strip-flags). |
| Listed file | A file that has an entry in the file list |
| Local hashcode | A hashcode with the highest bit 1. It contains the index of a record in its table. |
| Location | The position of a listed file: an offset and the number of a data file |
| Map | A level, or a screen with a three-dimensional scene. See [Maps](20-maps.md). |
| Mesh | An entity with triangles. See [Meshes](43-meshes.md). |
| Mipmap | A smaller version of an image, for surfaces that are far away |
| Mode | A state of an object, such as running. See [Animation modes](52-animation-modes.md). |
| Monitor | A trigger without a model that only runs a trigger script. See [Trigger values](24-trigger-values.md#monitor-41000078). |
| Marker | A position in music or in a stream: start, end or jump. See [Music](77-music.md#marker-types). |
| MUSX | The format of the audio files with the extension `.sfx`, named after its magic value. See [Sound](75-sound.md). |
| Objective | A bit in the saved game that says that something is done. See [Trigger values](24-trigger-values.md#hashcodes-in-values). |
| Palette | The list of colors of an image. The pixels are indexes in this list. |
| Particle system | Many small pictures or entities that move and disappear, such as smoke. See [Particles](44-particles.md). |
| Path | A line of points that objects and cameras follow. See [Map objects](21-map-objects.md#path-80-bytes). |
| Placement | An entity at a position in a map. See [Map objects](21-map-objects.md#placement-60-bytes). |
| Portal | An opening between two zones. See [Maps](20-maps.md#portals). |
| Reference | A record of an EDB that is found only by its index. See [EDB records](13-edb-records.md#reference-16-bytes). |
| Realm | One of the four worlds of the game. See [Levels of the game](27-levels.md). |
| Relative offset | An offset that counts from the field that contains it. See [Conventions](01-conventions.md#offsets). |
| Sample | One recording of a sound in a sound bank. See [Sound banks](76-sound-banks.md#sample-32-bytes). |
| Script | A list of commands that plays animations, entities, sounds and other things together. See [Scripts](30-scripts.md). It is not a trigger script. |
| Section | A part of an EDB that the game loads separately. See [EDB](12-edb.md#sections). |
| Segment | A part of a channel with its own polynomial. See [Animations](51-animations.md#segments). |
| Sector | 0x800 bytes, the block size of the disc |
| Skin | The connection between meshes and a skeleton. See [Skins](50-skins.md). |
| Slot | In a skin: the position of a bone in the short list of bones of one mesh. See [Skins](50-skins.md#weights). For sound: memory for a sound bank. See [Sound](75-sound.md#slots). |
| Sound | Rules to play one or more samples. See [Sound banks](76-sound-banks.md). |
| Sound bank | A file with sounds and their samples. See [Sound banks](76-sound-banks.md). |
| Speaker | The person who says a text. See [Texts](72-text.md#speakers). |
| Split entity | An entity that is a group of other entities. See [Entities](42-entities.md#split-entity-class-603-92--4--count-bytes). |
| Spreadsheet | A record of an EDB with tables of values, or with the texts. See [Spreadsheets](70-spreadsheets.md). |
| State | What a player character does at the moment, such as falling or climbing. The code sets it. See [Movement](61-movement.md#states-of-the-players). |
| Stream | A long sound that the game reads from the disc while it plays, such as speech. See [Music and streams](77-music.md#streams). |
| Strip | A list of corners in which each corner makes a triangle with the two before it. See [Meshes](43-meshes.md#strips). |
| Start point | A trigger where the player can start in a level. See [Levels of the game](27-levels.md#start-points). |
| Swoosh | A ribbon that follows moving points, such as the trail of a weapon. See [Swooshes](45-swooshes.md). |
| Text | A string of the game in one language, found by its hashcode. See [Texts](72-text.md). |
| Track | A place where an object plays a script, see [Animation modes](52-animation-modes.md#track-8--12--count-bytes), or where a script has one item, see [Scripts](30-scripts.md). |
| Transition | The change from one mode to another. See [Animation modes](52-animation-modes.md#transition-8-bytes). |
| Trigger | A record in a map that creates an object of the game or starts an action. See [Triggers](22-triggers.md). |
| Trigger script | A compiled program of a trigger. See [Trigger scripts](25-trigger-scripts.md). |
| Vertex set | Changes of the positions of all vertices of a mesh, for example for a face. See [Meshes](43-meshes.md#vertex-sets-block-2). |
| Weight | The influence of a bone on a vertex, or of a vertex set on a mesh. See [Skins](50-skins.md#weights). |
| Zone | A part of a map. See [Maps](20-maps.md#zone-132-bytes). |
