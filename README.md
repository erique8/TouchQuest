# TouchQuest

**Can a player tell a river from a road with one fingertip?**

I’m designing a cooperative, modular board game for blind and visually impaired children. Players explore a map by touch, describe adjacent terrain to one another and plan a route to a safe zone. Rearranging the tiles changes the route.

## Reading the map

The first design uses 60 mm square tiles. Each terrain type has a proposed tactile cue.

| Terrain | Cue | Terrain | Cue |
| --- | --- | --- | --- |
| Forest | Rounded bumps | River | Wavy ridges |
| Mountain | Broad, rounded peaks | Road | Straight parallel lines |
| Danger | Crosshatching | Safe zone | Rings around a smooth center |

## What can the printer contribute?

I’m using AI-assisted OpenSCAD modeling to explore texture spacing and relief. I want to compare modeled features with textures produced by FDM printing itself. For example, can a deliberately placed Z seam help a player orient a tile, or does it feel like an unintended obstacle?

## Project files

| Design | Fabrication | Evaluation |
| --- | --- | --- |
| [CAD](CAD/) | [STL](STL/) | [Prototype photos](Prototype-Photos/) |
| [Design iterations](Design-Iterations/) | [3MF](3MF/) | [Tactile experiments](Tactile-Experiments/) |

**Status** · Prototype in development. The proposed cues still need testing with the intended players.
