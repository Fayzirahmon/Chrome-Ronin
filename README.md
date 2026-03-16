# Chrome Ronin

Chrome Ronin is a 2D cyberpunk action-platformer built in Unity for a Game Design and Development final project. The project combines melee combat, ranged threats, traversal challenges, level-to-level progression, boss encounters, dialogue, and stylized sci-fi presentation.

## Project Overview

The game is organized around multiple stage segments and a main menu scene:

- `MainMenu`
- `L1R1`, `L1R2`, `L1R3`
- `L2R1`, `L2R2`
- `L3R1`, `L3R2`
- `L4R1`, `L4R2`
- `L5R1`, `L5R2`, `L5R3`

Core gameplay systems in the project include:

- player movement and combat
- enemy AI for melee, ranged, turret, and boss encounters
- portals, doors, moving platforms, hazards, and interactive objects
- HUD, pause flow, game over flow, and victory sequencing
- background music, sound effects, dialogue voice assets, and UI systems

## Tech Stack

- Unity `2022.3.62f2`
- C#
- Unity 2D Tilemap
- Cinemachine
- Post Processing
- TextMesh Pro

## Project Structure

- `Assets/` - game scenes, scripts, art, audio, prefabs, UI, and effects
- `Packages/` - Unity package manifest and dependencies
- `ProjectSettings/` - Unity project configuration

Folders such as `Library/`, `Logs/`, `obj/`, and user/editor cache directories are intentionally excluded from Git through `.gitignore` because they are generated locally and can become very large.

## Opening The Project

1. Open Unity Hub.
2. Add this project folder.
3. Use Unity Editor version `2022.3.62f2`.
4. Open `MainMenu` or any gameplay scene from `Assets/Scenes`.

## Notes

This repository is intended to store the source project and collaboration files, not machine-specific Unity cache output. If Unity regenerates local files such as `Library` or solution/project files, they should remain outside version control.
