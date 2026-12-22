# Matching Puzzle Game

A 2D card-matching puzzle game built with Unity. Flip cards, find matching pairs, and clear each level. Progress and play time are saved between sessions.

## Features

- Card matching gameplay with multiple levels
- Level manager and win logic
- Save system for progress
- Play time UI
- Sound effects and audio manager
- Entry, menu, and play scenes

## Requirements

- Unity **6000.3.2f1** (Unity 6)
- Universal Render Pipeline (installed through the package manifest)

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/AurtherRod/Matching-Puzzel-Game.git
   ```
2. Open Unity Hub, choose **Add project from disk**, and select the cloned folder.
3. Open it with Unity 6000.3.2f1. Unity restores the packages automatically.
4. Open `Assets/Scenes/Entry.unity` and press **Play**.

## Project Structure

```
Assets/
├── Scenes/      Entry, Menu, Play
├── Scripts/
│   ├── Core/      Card, LevelManager, SpawnManager, PlayTimeUI
│   ├── Manager/   GameManager, AudioManager, SceneChange, MenuCanvas
│   └── SaveGame/  SaveSystem
├── Prefabs/
├── Resources/
└── Settings/
```

## Building

Use **File > Build Profiles**, make sure the scenes are listed in this order (Entry, Menu, Play), then select your target platform and build.
