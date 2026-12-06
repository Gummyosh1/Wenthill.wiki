# Multiplayer

Co-op for **up to 4 players** (tested with 2). It was built on the **`multiplayer-stage7`** branch in eight stages, each a commit on that branch, and has been merged into **`dev`** (PR #36). The two branches currently hold the same code.

## Design decisions

- **Shared goal:** players defend the same main tower together.
- **Downed players respawn** after 5 s, with a grey screen and countdown. The game only ends when every player is down at the same time, or the tower falls.
- **Waves scale** with player count: +50% of the base wave per extra player.
- **Player colors** by slot: Player 1 (host) normal, Player 2 red, Player 3 blue, Player 4 black. They are softened so the art still shows, and can be changed on the Player prefab's `PlayerNetwork` component.
- **Shared gold** was decided on, but there is no gold system yet.
- **Players don't collide** with each other.

## Packages

| Package | Version | Used for |
| --- | --- | --- |
| `com.unity.netcode.gameobjects` | 2.13.3 | Networking (NGO 3.x needs Unity 6.7) |
| `com.unity.services.multiplayer` | 2.3.3 | Sessions and Unity Relay |
| `com.unity.multiplayer.playmode` | 3.0.0 | Testing several players in the Editor |
| Steamworks.NET (`com.rlabrecque.steamworks.net`) | 2025.165.0 | Steam API. Embedded in `Packages/`; ships a universal Mac bundle |
| SteamNetworkingSockets transport (`com.community.netcode.transport.steamnetworkingsockets`) | 1.0.1 | NGO transport over Steam. Embedded in `Packages/` with local fixes |

Steamworks.NET replaced Facepunch.Steamworks, whose Mac native library had no Apple Silicon (arm64) build.

## Authority model

| Thing | Who decides |
| --- | --- |
| Player movement, facing, animation state | **The player's own machine** (owner-authoritative `NetworkTransform`), so platforming has no input delay |
| Player health and alive state | **The owner**, after the host tells it an enemy touched it |
| Enemies (AI, physics, damage, death) | **Host** |
| Waves, level banner, game over, restart | **Host** |
| Tower health | **Host** (`NetworkVariable` on `LevelNetwork`) |
| Hat | **Host** runs it; every screen flies its own copy from the host's state |
| Built towers | **Host** places them |
| Slash damage | **Host**, after a range check |

`NetRole.IsAuthority` is true for the host online, and for everyone offline, so single-player code paths keep working unchanged.

```mermaid
sequenceDiagram
  participant C as Client (owner)
  participant H as Host
  participant O as Other clients
  C->>C: Slash plays locally
  C->>O: SlashVisualRpc (visual only)
  C->>H: SlashHitRpc(enemy, position)
  H->>H: Check enemy is within 4 units, apply damage
  H->>O: HitFlashRpc / PlayDeathRpc
  H->>C: PlayerNetwork.HitRpc (when an enemy touches C)
  C->>C: Apply knockback and lose a heart
```

## What is synced

| Script | Synced data |
| --- | --- |
| `PlayerNetwork` | `NetworkTransform` (scale sync off). Owner-written `NetworkVariable`s: moving, sliding, facing, dash trail, health, alive. RPCs: `HitRpc`, `ResetForNewGameRpc`, `SlashVisualRpc`, `SlashHitRpc`, `ThrowHatRpc` |
| `EnemyNetwork` | `NetworkTransform`, plus facing and Ghost faded-out flags. RPCs for hit flash and death explosion |
| `LevelNetwork` | Tower health `NetworkVariable`. RPCs for level banner, start, game started, game over, restart request and reset |
| `TowerNetwork` | `PlaceTowerRpc`; host spawns the tower `NetworkObject` |
| `HatNetwork` | A `HatState` (position, direction, speed, moving, version) sent only when it is thrown, bounces, or stops. Each screen simulates the flight. This replaced a `NetworkTransform`, which made the hat hang at the player's feet before catching up |

Facing is sent as a bool rather than through scale, because the `NetworkTransform` smooths scale and a flip from 1 to -1 would squash through 0.

## Connecting

The **Host / Join** panel (`NetworkConnectUI`) sits in the top-right corner.

### Steam

- **Host on Steam** creates a friends-only Steam lobby (up to 4) and starts hosting over Steam networking.
- **Invite** opens the Steam overlay to invite friends. Friends can also use **Join Game** from the Friends list.
- If the game wasn't running when an invite was accepted, Steam launches it with `+connect_lobby` and it joins automatically.
- The Steam buttons only show when Steam is running.
- The game uses Valve's test app ID **480 ("Spacewar")** for now (`SteamLobby.AppId`, `steam_appid.txt`), so players show as playing Spacewar. Change it when Wenthill has its own app ID.
- `SteamLobby` swaps the `NetworkManager` transport to the Steam transport for Steam games and back to Unity Transport for Relay and local games.

### Online with a code (Unity Relay)

- **Host Online** signs in anonymously, creates a session with Relay, and shows a short **join code** with a copy button.
- A friend types the code and presses **Join Online**. No port forwarding or IP addresses needed.
- In the Editor, each Multiplayer Play Mode window signs in with its own throwaway profile, since the same player can't be in a session twice.
- The project is linked to Unity Cloud (project "Wenthill").

### Local

Under a toggle: **Host** / **Join** with an IP address and port (default `127.0.0.1:7777`). The host listens on every network interface, so others on the same Wi-Fi can join. Used for quick tests.

## Game flow online

- Any player can press **Start Game**. A client's button asks the host to start, and the button hides for everyone.
- Players spawn at `PlayerSpawnPoints` children by slot (host first).
- When an enemy touches a client's player, the host tells that player's machine, which applies the knockback and loses the heart.
- A player at 0 hearts is hidden, sees the respawn countdown, then reappears at their spawn point.
- **Game over** when all players are down at once or the tower reaches 0 (`LevelManager.CheckAllPlayersDown`, `GameOverRpc`).
- **Restart** resets in place instead of reloading the scene: the host clears enemies, hats and built towers, resets level and tower health, and tells each player to reset. A client's Restart asks the host.

## Stage history

| Stage | Commit | What it added |
| --- | --- | --- |
| 0 | `5a90322` | Untangled the code for multiple players: `PlayerRegistry`, `PlayerHud`, `PlayerChildFinder`, Player made a prefab |
| 1 | `4515075` | Two players moving: `PlayerNetwork`, spawn points, player colors, local Host/Join UI |
| 2 | `c59fc5b` | Networked enemies and waves: `NetRole`, `EnemyNetwork`, `LevelNetwork`, wave scaling, UI scaling |
| 3 | `1d16210` | Networked combat: slash visuals and host-checked hits, host-run hat, shared Start Game |
| 4 | `6320318` | Player damage, respawn, tower health sync, game over and in-place restart; `HatNetwork` |
| 5 | `29f3828` | Networked tower building: `TowerNetwork` |
| 6 | `bb193bd` | Online play through Unity Relay (join codes) |
| 7 | `eaae6c2` | Steam co-op with Spacewar app ID 480 |

## Testing

- **In the Editor:** Window > Multiplayer Play Mode, tick Player 2, then use Local Host / Join or Relay. The build profile must be Mac or Windows, not Web.
- **Two machines over Relay:** make a desktop build (Tools > Wenthill > Use Multiplayer Test Build Settings), host online on one, join with the code on the other.
- **Steam:** needs two machines, each signed into a different Steam account, and the two accounts must be Steam friends.

## Known issues

- Player slot comes from the client ID, so a player who leaves and rejoins can reuse another slot's color and spawn point.
- A player who joins mid-game can still see the Start Game button.
- No gold system, so there is nothing to share yet.
- The game still uses Spacewar's app ID instead of its own.
