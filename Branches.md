# Branches

| Branch | What it holds |
| --- | --- |
| `main` | Initial Unity setup only. Not yet updated with gameplay. |
| `dev` | **Latest single-player game.** Everything from the feature branches below, plus the hat rework, camera follow, hit flashes, and game over / restart (last commit `560f64c`, Dec 2026). |
| `multiplayer-stage7` | **`dev` plus co-op multiplayer**, stages 0 to 7 (last commit `eaae6c2`). Not merged into `dev` yet. See [Multiplayer](Multiplayer). |
| `MovementSystem` | Early movement: horizontal movement, gravity, dashing |
| `SlideMechanic` | Slide |
| `TowerSystems` | Tower placement |
| `HatAttack` | Hat throw and pickup |
| `EnemyMovement` | Enemy movement. Has one commit (`3838d95`, running animation and AI targeting) that isn't in `dev` |
| `CombatSystems` | Combat and health |

The feature branches are older work that has been merged into `dev`, except the one `EnemyMovement` commit noted above.

## Development timeline (dev)

| Date | Milestone |
| --- | --- |
| Aug 31 to Sep 2, 2026 | Repository and Unity project set up |
| Sep 6 to 22 | Movement (run, gravity, dash), one-way platforms, slide, first enemy movement, Web and Mac build profiles |
| Oct 12 | Tower placement, hat attack and pickup, attack manager, enemy refactor |
| Nov 1 to 2 | Player and enemy health, the Ghost enemy, climbable towers |
| Nov 15 to 16 | Low health warning, tower health, enemy explosions, level and spawn system, game over |
| Dec 6 | Slash attack, knockback, physics-based enemy movement, hat rework, camera follow, hit flashes, restart |
| Dec 6 | Multiplayer stages 0 to 7 on `multiplayer-stage7` |
