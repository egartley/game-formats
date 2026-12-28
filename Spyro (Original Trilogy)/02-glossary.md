# Glossary

| Term | Meaning |
|---|---|
| Animation group | A number that the game uses to start and stop ground animations |
| Atlas | The book in the pause menu of S3 with the pages of the levels. In S2 it is the guidebook |
| Chunk | A block of a cutscene that contains 60 ticks |
| Class | Number that selects the model and the code of a moby |
| Depth | Distance from the camera in the direction of view |
| Entry | One file in the WAD |
| Far, near | Distance from the camera. Many structures have different data for each. |
| Fodder | Small animals that give butterflies |
| Group (mobys) | Mobys that are active together |
| High face, low face | A face of the ground for a small depth, and a face with less detail for a large depth |
| Homeworld | A level that contains the portals to other levels |
| HUD | The counters and icons in front of the picture of the level |
| Level | A WAD entry with the VRAM image, sound, level data, models and mobys of one place |
| Level index | Number of a level from 0, in the order of the WAD entries |
| Moby | A thing in a level with a class and a place: a gem, an enemy, a tree or an invisible marker. Spyro and the ground are not mobys |
| Overlay | Code and data that the game loads behind the executable |
| Pair | An offset and a size, two `u32` |
| Part (ground, sky) | A piece of the ground or the sky with its own position, vertices and faces |
| Part (static model) | One of the shapes of a static model |
| Patch | A change of the face list of a model for one frame |
| Position unit | 1/16 ground unit |
| Scene | The subfile of a level with the start position, ground animations and mobys |
| Section | A part of a subfile that starts with its size |
| Sector | 0x800 bytes of file data on the disc |
| Subfile | A part of a level that a pair in the level header describes |
| Sublevel | A smaller place in a level of S3, with its own ground, models and scene |
| Step | One pass of the game through its main loop. It takes 2 to 4 pictures of the screen, normally 2: 1/30 second |
| Tick | 1/30 second. One step of a cutscene |
| VRAM | Video memory: 1024 × 512 values of 16 bits |
| WAD | The archive `WAD.WAD` |
