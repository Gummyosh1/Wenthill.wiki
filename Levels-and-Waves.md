# Levels and Waves

The game currently has one map, in **Assets/Scenes/SampleScene.unity**. Each "level" is a wave of enemies on that map. Waves are run by `LevelManager.PlayGame()`.

## The map

- A ground strip (`BottomGround`) with background layers.
- One-way platforms the player can jump through and drop down from.
- The **main tower** in the middle, which enemies head for.
- Two enemy spawn points, `LeftSpawn` and `RightSpawn`.
- (Multiplayer branch) A `PlayerSpawnPoints` object with one child per player slot.

## How a wave works

1. Press **Start Game** in the shop (Escape). It is hidden once the game is running.
2. The "Level N" banner shows for 3 s.
3. Enemies spawn one at a time, every **3 s**, alternating between the right and left spawn.
4. When the whole wave has been killed or has blown up, the next level starts.

## Wave sizes

| Level | Enemies (1 player) | 2 players | 4 players |
| --- | --- | --- | --- |
| 1 | 1 | 2 | 3 |
| 2 | 2 | 3 | 5 |
| 3 | 6 | 9 | 15 |
| 4 | 10 | 15 | 25 |
| 5 | 10 | 15 | 25 |

All waves are Wasps for now. In co-op each extra player adds 50% of the base wave, rounded up (`LevelManager.extraEnemiesPerPlayer = 0.5`).

## Known gaps

- **There is no win state yet.** Only levels 1 to 5 are defined. After level 5 is cleared, the wave loop looks up level 6, which doesn't exist, and the waves stop with an error in the Console.
- Level banner art exists for levels 1 to 10 (`Assets/Sprites/Levels`), so the table can grow to 10 levels.
- Ghosts are not in any wave yet.
- "Towns" (multiple maps to defend) are part of the game's vision but there is only one map so far.

See [Development Roadmap](Development-Roadmap).
