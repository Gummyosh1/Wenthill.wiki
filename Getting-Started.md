# Getting Started

## Requirements

- **Unity 6000.6.0f1** (Unity 6.6). Netcode for GameObjects 3.x needs Unity 6.7, so the project stays on 6.6 with Netcode 2.13.3.
- macOS or Windows. The project has build profiles for Mac, Windows, and Web. Multiplayer testing needs a desktop build target (see below).
- For Steam co-op: the Steam client running and signed in.

## Getting the project

```bash
git clone https://github.com/Gummyosh1/Wenthill.git
cd Wenthill
git checkout dev                  # latest single-player gameplay
# or
git checkout multiplayer-stage7   # latest gameplay + co-op multiplayer
```

`main` only contains the initial Unity setup, so use one of the branches above. See [Branches](Branches).

Open the folder in Unity Hub with Unity 6000.6.0f1, then open **Assets/Scenes/SampleScene.unity**. The whole game currently runs in this one scene.

## Playing in the Editor

1. Press Play.
2. Press **Escape** to open the shop.
3. Press **Start Game** in the shop to start the waves. The "Level 1" banner appears and enemies start spawning from both sides.
4. Defend the main tower. See [Player Controls](Player-Controls).

When the player or the main tower runs out of hearts the Game Over screen appears with a **Restart** button.

## Playing co-op (multiplayer-stage7 branch)

A Host / Join panel appears in the top-right corner of the screen. It has three ways to play:

| Mode | When to use it |
| --- | --- |
| **Host on Steam** / invite friends | Normal online play with Steam friends. Needs Steam running. |
| **Host Online** / **Join Online** with a code | Online play through Unity Relay. The host shares a short join code. |
| **Local** Host / Join (behind a toggle) | Same computer or same Wi-Fi. Used for quick tests with Multiplayer Play Mode. |

The full details are on the [Multiplayer](Multiplayer) page.

## Editor tools

The project adds a **Tools > Wenthill** menu (on the multiplayer branch):

| Menu item | What it does |
| --- | --- |
| Multiplayer Stage 0 to 5 Setup | One-time scene and prefab setup steps for each multiplayer stage. Already run on the branch; only needed if the scene is rebuilt. |
| Create Player Spawn Points | Adds a `PlayerSpawnPoints` object with child spawn points you can drag around. |
| Use Multiplayer Test Build Settings | Switches build settings for a desktop test build. |
| Scale UI With Screen Size | Sets every canvas to Scale With Screen Size at 1920x1080. |

## Things to know

- **Enter Play Mode Options has domain reload turned off.** Static fields keep their values between play sessions, so any new static state must be reset with `[RuntimeInitializeOnLoadMethod]` (see `PlayerRegistry` for an example).
- **Multiplayer Play Mode** needs the build profile set to Mac or Windows. With the Web profile selected, Player 2 shows a black screen with shader errors. If that happens, switch the profile, untick Player 2, and delete `Library/VP/mppm*`.
