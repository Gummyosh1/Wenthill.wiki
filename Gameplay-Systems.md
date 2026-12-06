# Gameplay Systems

This page explains how the core systems behave in play. For the code behind them, see [Architecture](Architecture).

## Goal

Enemies spawn from the left and right edges of the map and head for the **main tower**. Each enemy that reaches the tower explodes and takes one of its hearts. Stop them with your slash and hat, and build extra [Towers](Towers). You lose when the main tower or the player runs out of hearts.

## Movement

Handled by `PlayerMove`.

| Value | Setting |
| --- | --- |
| Walk speed | 8 |
| Jump power | 16 |
| Fall gravity | 1.5x normal while falling, so jumps don't feel floaty |
| Half jump | Releasing Space while rising halves upward speed |
| Dash | Speed 24 for 0.2 s, no gravity, trail on, 1 s cooldown |
| Slide | Speed 10 for 0.5 s, 2 s cooldown |
| Slopes | Walkable up to 60 degrees. The player sticks to the ground on slopes instead of bouncing off them |

**One-way platforms** (tag `OneWayPlatform`) can be jumped through from below and dropped through with S / Down. The hat also flies through them.

## Camera

`CameraFollow` follows the player sideways smoothly but doesn't bob with every jump. It keeps a resting height from the last place the player landed, and only moves up if the player gets more than 3.5 units above it. When falling, it holds still until the player nears the bottom of the screen and then follows them down. It uses a different vertical offset on the bottom ground than on platforms, and only switches after the player has landed.

## Combat

Enemies have **10 HP**. Both attacks deal **5 damage**, so an enemy dies in two hits.

### Slash

- Left click. Deals damage on its second animation frame, in a box from the player's center to the far edge of the slash sprite.
- Each enemy can only be hit once per slash.
- Knocks enemies back 0.75 units over 0.15 s. The killing hit has no knockback, so the explosion plays where the enemy died.
- 0.2 s cooldown after the animation ends.
- Faded-out Ghosts can't be hit.

### Hat throw

- Press 2. Only one hat can be out at a time.
- Flies straight at **1.5x walk speed** (12).
- When it hits an enemy it deals damage and knockback, then **bounces back** at the same speed. It can ping-pong between enemies, but never hits the same enemy twice in a row.
- It **stops** when it hits terrain on the Ground layer, and flies through one-way platforms.
- A stopped hat is harmless.
- You can pick it up by walking into it, after a 1 s buffer, or straight away once it has bounced or stopped.
- It disappears after 5 s if you don't pick it up.
- Passes through faded-out Ghosts, like the slash.

### Hit feedback

- Enemies flash a color when hit. Each prefab sets its own **Hit Flash Color**: Wasps flash black (they're already red), Ghosts flash red.
- The player flashes red when hurt.
- Enemies blow up with an explosion animation when they die.

## Player health

Handled by `PlayerHealth`.

- **7 hearts**, shown as animated hearts on the HUD.
- Touching an enemy costs 1 heart and knocks the player back (speed 8, lift 5, for 0.25 s).
- After a hit the player can't be hurt again until the knockback ends plus 0.25 s.
- **Low health**: at 2 hearts or fewer, a red vignette fades in and the camera shakes once.
- **Wasps explode** when they touch the player. Ghosts keep going.

On `dev`, reaching 0 hearts ends the game. In co-op on `multiplayer-stage7`, a downed player sees a grey screen with a 5 second countdown and then respawns at their spawn point with full hearts and 1 s of protection. The game only ends when every player is down at once or the tower falls.

## Tower health

Handled by `TowerHealth`.

- The main tower has **7 hearts**, shown on their own HUD bar.
- An enemy that touches the tower's **Mask** (the floating mask on top of the tower) deals 1 damage and explodes.
- The mask flashes red on each hit.

## Game over and restart

`LevelManager.endGame()` runs once when the player or the tower reaches 0 hearts. It shows the Game Over banner and grey overlay, shows the **Restart** button, stops the waves, and removes every enemy. Player movement and attacks are locked while `isGameOver` is true.

**Restart** reloads the scene, which puts everything back as it was: level, enemies, health, and built towers. In a network game the host resets everything in place instead of reloading (see [Multiplayer](Multiplayer#game-flow-online)).
