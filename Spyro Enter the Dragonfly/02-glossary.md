# Glossary

| Term | Meaning |
|---|---|
| AGR | A text file that gives names to the animation clips of a model. |
| Ambient light | A `c6Light` of type Ambient. The ones in the levels, named `envFogLight`, have no effect. |
| Arbitrator | The character that starts a minigame and has its rules. |
| Batch | A run of VIF codes in a MSH file that ends with a VU1 program call. One batch draws a small group of vertices. |
| Blend stage | One texture and its color and alpha operations, in a render pass. All passes in the data have one stage. |
| BSP | Binary space partition: a tree of planes that divides the collision polygons of a level. |
| Bundle | A CNK member that contains other files back to back. Its table of contents is a separate member. |
| Capsule | A cylinder with a half sphere at each end. The shape of the `Pill` and `Cylinder` primitives. |
| Class | The type of a node, such as `c6PS2Mesh`. The class sets the fields of the node. |
| Clip | A `c6Clip`: one animation of a model. It groups curves. |
| CLUT | Color look-up table: the palette of an indexed texture. |
| CNK | An archive file on the disc. It contains a table of contents and the files of one level or screen. |
| Coag | The game's name for a bundle ("coagulated" file). The file names of bundles end in `coag.zzz`. |
| Connection | A record in a graph that makes an animation curve drive an attribute of a node. |
| Conversation script | A text file that controls a conversation with a character. |
| Custom node | A `c6CustomNode`. It places an entity, an entry point, a sublevel or a sublevel trigger. |
| Cycle | One run of an AI state, normally one pass of its animation. |
| Dialog list | A sound list with the voices of one language. |
| Driven attribute | The attribute of a node that a connection writes to. |
| EDF | A text file that defines a kind of entity. A custom node names it. |
| Entity | A game object that the game creates from a custom node, such as a gem, an enemy or an ambient effect. |
| Entry point | A position where the player can start in a level. A custom node defines it. |
| File id | The hash of a lowercase file name. A CNK finds its members by file id. |
| GIF | The PS2 interface that sends data to the GS. A PXT file is a GIF packet. |
| Graph | The contents of one MRB file: a list of nodes, the hierarchy links between them, and connections. |
| GS | Graphics Synthesizer: the PS2 rasterizer. Some values are stored in its register formats. |
| Helper node | A node in the model of an entity that gives the place and size of a collision shape, such as `bbc`. It is not drawn. |
| Hierarchy link | A parent and child pair of NodeIDs in a graph. The links make the transform tree. |
| Include | A `c6GraphLoader` node. It loads another MRB file as a child of its parent node. |
| Instance | One placement of a graph. A graph that is included more than once has one instance for each include. |
| Light kit | An MRB file with up to four lights for the level, the entities or the menus. |
| Loading screen | The scene that the game shows before a cutscene, a demo, the title or the credits. It has its own CNK, such as `T_S_INT1`. |
| Main pass | The render pass that draws the base texture of a shader. See [Shaders](47-shaders.md#main-pass). |
| Mechanism | An entity that reacts to the player, such as an exit, a power-up gate or a whirlwind. |
| Mesh | A node of class `c6PS2Mesh`, `c6PS2DeformedMesh` or `c6PS2BlendMesh`. Its vertices are in the MSH file. |
| MRB | A scene graph file. |
| MSH | A geometry file. It contains the VIF batches of all meshes of one MRB file. |
| Node | One object in a graph: a transform, mesh, shader, texture, curve or other class. |
| NodeID | The 32-bit identifier of a node. References between nodes use it. |
| PixelMap | The record in a texture node that names one PXT file and gives its GS register values. |
| Platform | An entity that moves under the weight of the player. |
| Preload cache | A handle table and a memory image with the geometry or animations that are loaded at the start. |
| Projectile | A thing that is shot, thrown or picked up. An EDF file defines it. |
| PXH | The header of a PXT file that no texture node describes, such as the font. |
| PXT | A texture file: a GS upload packet with the palette and the mipmap levels of one image. |
| Render pass | One drawing of a mesh with one texture and one framebuffer blend. A shader has one or more passes. |
| Root graph | The MRB file that the world definition names. No other MRB file includes it. Loading it loads the whole level. |
| Runtime-lit mesh | A mesh whose vertex colors are all black. Only the lights color it. |
| Shader | A node of class `c6PS2Shader`. It lists the render passes of the meshes that use it. |
| Shrapnel | The pieces of a broken object. An EDF file defines them. |
| Sound list | A text file that gives an ID, a file, a volume and a rate to each sound of a CNK. |
| State | One behavior of an entity, such as an attack. A state machine changes between states. |
| State flow | An entry of an AI state that names a possible next state. |
| Strip | A triangle strip: each vertex after the first two makes one triangle with the two vertices before it. |
| Sublevel | A part of a level that the game loads and unloads as a group. A custom node defines it. |
| Surface type | Bits 0–4 of the ID of a collision polygon, such as ground, water or lava. |
| TOC | Table of contents: the list of file ids, offsets and sizes at the start of a CNK or a bundle. |
| Transition | The scene that the game shows between two levels. It has its own CNK, such as `T_1_DD`. |
| Type id | The hash of a class name. Each node in a graph starts with its type id. |
| Variable surface | A collision surface whose type depends on world flags. |
| VIF | VU interface: the PS2 unit that unpacks data into VU memory. A MSH file is a stream of VIF codes. |
| VU1 | Vector unit 1 of the PS2. Its programs transform and light the vertices of a batch. |
| World definition | The text file of a CNK that names the root graph, the lights, the lists and the effects. |
| World flag | One bit of the saved game state. Two numbers give it: the level and the number in the level. |
