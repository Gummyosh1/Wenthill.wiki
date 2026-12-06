# Architecture

How the Unity project is put together. Paths are relative to `Assets/`. The multiplayer-only parts are covered in more depth on the [Multiplayer](Multiplayer) page.

## Tech stack

| Part | Choice |
| --- | --- |
| Engine | Unity 6000.6.0f1 (6.6), Universal Render Pipeline 17.6 with 2D lighting |
| Input | Legacy `Input` manager (`Input.GetAxisRaw`, `GetKeyDown`) |
| UI | uGUI canvases (Scale With Screen Size, 1920x1080, match 0.5) and TextMesh Pro. The connect panel is IMGUI |
| Physics | Rigidbody 2D |
| Networking (multiplayer branch) | Netcode for GameObjects 2.13.3, Multiplayer Services 2.3.3 (Relay), Steamworks.NET 2025.165.0 and the community SteamNetworkingSockets transport 1.0.1, Multiplayer Play Mode 3.0.0 |

## Folder layout

```
Assets/
  Scenes/SampleScene.unity      The only scene: map, UI, GameManager
  Prefabs/
    Player/Player.prefab
    Enemies/Wasp.prefab, Ghost.prefab
    Projectiles/ThrownHat.prefab
    Towers/PlayerTower.prefab
  Scripts/
    Animation/   Movement/   Attacks/   Health/
    Enemy/       Towers/     Levels/    Environment/
    Shop/        Players/    Network/   Editor/
  Sprites/       Attacks, Enemies, Environments, Levels (banners), Player, UI
Packages/
  com.rlabrecque.steamworks.net/                         (embedded)
  com.community.netcode.transport.steamnetworkingsockets/ (embedded, with local fixes)
```

## The scene

| Object | Purpose |
| --- | --- |
| **GameManager** | Holds `LevelManager`, `DamageManager`, and on the multiplayer branch `PlayerHud`, `LevelNetwork`, `TowerNetwork` and a `NetworkObject` |
| **Player** | The player (a prefab instance on `dev`; spawned by Netcode on the multiplayer branch). Children: `GroundCheck`, `SlideCheck`, `SlashPointLeft/Right`, `HatThrowPoint` |
| **Main Camera** | `CameraFollow` |
| **Environment** | Ground, one-way platforms, backgrounds |
| **Towers / MainTower** | The main tower with `TowerHealth` and its floating `Mask` |
| **LeftSpawn / RightSpawn** | Enemy spawn points |
| **EnemyHolder** | Parent for enemies in single player |
| **Canvases** | Player hearts (`PlayerHealth`), tower hearts (`TowerHealth`), low health `Viginette`, `CurrentLevel` banner, `GreyOut`, Restart button, `Shop` (Buy, Start Game, Exit) |

## Scripts by system

### Player

| Script | Job |
| --- | --- |
| `Movement/PlayerMove` | Input, running on slopes, jump, half jump, dash, slide, knockback, facing |
| `Movement/CameraFollow` | Smooth follow with landing-based vertical anchor and low health shake |
| `Movement/PlayerTagUpdater` | Tells the camera when the player lands on the ground vs. a platform |
| `Environment/OneWayPlatform` | Drop through platforms with S / Down |
| `Animation/Player/PlayerAnimateMove` | Sprite-swap walk, idle and slide animation |
| `Attacks/HatAttack/PlayerAttackManager` | Reads attack input; blocks it while the shop is open or the game is over |
| `Attacks/HatAttack/PlayerSlashAttack` | Slash animation, side choice, hit box, damage |
| `Attacks/HatAttack/PlayerHatAttack` | Spawns the hat (one at a time) |
| `Attacks/HatAttack/HatProjectile` | Hat flight, terrain stop, enemy bounce, pickup, timeout |
| `Health/PlayerHealth` | Hearts, damage, post-hit protection, hit flash, low health vignette; respawn on the multiplayer branch |

### Enemies

| Script | Job |
| --- | --- |
| `Enemy/Wasp/EnemyMove` | Wasp chase and jump AI |
| `Enemy/Ghost/GhostMove` | Ghost chase and jump AI plus the fade in / fade out cycle |
| `Enemy/Wasp/EnemyHealth` | HP, hit flash, knockback, death and explosion (used by both enemies) |
| `Enemy/Wasp/EnemyDamage` | Damages the player on contact and the tower when touching its Mask |
| `Enemy/Wasp/WaspManager`, `Enemy/Ghost/GhostManager` | Register the enemy with `DamageManager` |

### Game flow and world

| Script | Job |
| --- | --- |
| `Levels/LevelManager` | Waves, level banner, game over, restart |
| `Attacks/DamageManager` | Routes enemy damage to the player and the tower; keeps a list of enemies |
| `Health/TowerHealth` | Main tower hearts and hit flash; ends the game at 0 |
| `Towers/TowerBuilder` | Tower preview, overlap check, placement |
| `Shop/ShopManager` | Opens the shop on Escape |
| `Environment/Mask/MaskFloat` | Bobs the tower Mask up and down |

### Multiplayer (multiplayer-stage7 branch)

| Script | Job |
| --- | --- |
| `Network/NetRole` | `IsAuthority`, `IsClientOnly`, `IsNetworkServer` helpers. "Authority" is the host online, or anyone offline |
| `Players/PlayerRegistry` | Static list of players; nearest living player lookup; players ignore each other's collisions |
| `Players/PlayerHud` | Binds the hearts, vignette, camera and shop to the local player; respawn countdown overlay |
| `Players/PlayerSpawnPoints` | Spawn point per player slot |
| `Players/PlayerChildFinder` | Finds player child objects without global name lookups |
| `Players/PlayerNetwork` | Networked player state, hits, slash and hat RPCs |
| `Players/NetworkConnectUI` | Host / Join panel (Steam, Relay, Local) |
| `Network/SteamLobby` | Steam init, lobbies, invites, transport switching |
| `Enemy/EnemyNetwork` | Enemy facing, Ghost fade, hit flash and death on clients |
| `Levels/LevelNetwork` | Level banner, start, tower health, game over, restart |
| `Towers/TowerNetwork` | Host-placed towers |
| `Attacks/HatAttack/HatNetwork` | Hat state sync |
| `Editor/*` | Tools > Wenthill setup menus (see [Getting Started](Getting-Started#editor-tools)) |

## How the pieces talk

```mermaid
flowchart LR
  Input --> PlayerMove
  Input --> PlayerAttackManager
  PlayerAttackManager --> PlayerSlashAttack
  PlayerAttackManager --> PlayerHatAttack --> HatProjectile
  PlayerSlashAttack -- TakeDamage --> EnemyHealth
  HatProjectile -- TakeDamage --> EnemyHealth
  LevelManager -- spawns --> Enemies[EnemyMove / GhostMove]
  Enemies -- contact --> EnemyDamage
  EnemyDamage --> DamageManager
  DamageManager --> PlayerHealth
  DamageManager --> TowerHealth
  PlayerHealth -- 0 hearts --> LevelManager
  TowerHealth -- 0 hearts --> LevelManager
  ShopManager --> Shop[Shop UI]
  Shop -- Buy --> TowerBuilder
  Shop -- Start Game --> LevelManager
```

## Tags, layers and sorting layers

| Kind | Values |
| --- | --- |
| Tags | `OneWayPlatform`, `BottomGround`, `AirGround`, `Tower`, `Enemy` |
| Layers | `Ground` (layer 6) is terrain for ground checks and for stopping the hat |
| Sorting layers | `Background`, `Ground`, `Tower`, `Player` |

## Conventions and gotchas

- Most tuning values are private fields or `[NonSerialized]`, so they are changed in code, not the Inspector. Exceptions include the slash timing and knockback, the enemy Hit Flash Color, player colors, and `extraEnemiesPerPlayer`.
- **Domain reload is off.** Reset static state with `[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.SubsystemRegistration)]`.
- On `dev`, several scripts find the player with `GameObject.Find("Player")` or compare `name == "Player"`. The multiplayer branch replaces these with `PlayerRegistry` and `PlayerChildFinder`, because there can be several players.
- Sprite tint multiplies the art, so hit flash colors need to be darker than the sprite to show (white looks like no change).
