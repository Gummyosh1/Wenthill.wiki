# Towers

## Main tower

The main tower (`MainTower` in the scene, an instance of the `PlayerTower` prefab) is what you are defending.

- It has **7 hearts** (`TowerHealth`).
- The floating **Mask** on top bobs up and down (`MaskFloat`). Enemies that reach the Mask deal 1 damage and explode.
- When its hearts run out, the game is over.

## Building towers

Towers are bought from the shop.

1. Press **Escape** to open the shop.
2. Press **Buy**. The shop closes and a preview tower follows the mouse along the ground.
3. **Left click** to place it.
   - The game checks the middle and both edges of the preview for an existing tower. If any of them overlap one, the preview flashes red and you can pick another spot.

Built towers are tagged `Tower`, so enemies treat them as targets: an enemy walks to the **nearest** tower (see [Enemies](Enemies)). Towers have physics set up so the player can climb on them.

## Current limits

- **Towers are free.** There is no gold system yet, so the shop has no prices.
- **Built towers don't attack.** They currently act as extra targets and platforms.
- Tower upgrades are planned. See [Development Roadmap](Development-Roadmap).

## In co-op

On `multiplayer-stage7`, any player can build. Their game sends the spot to the host (`TowerNetwork.PlaceTowerRpc`), and the host places the tower for everyone so all players and all enemies see the same towers. On restart the host removes every built tower.
