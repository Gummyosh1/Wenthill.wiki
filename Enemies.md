# Enemies

Both enemies share the same health, damage, and chase logic. Their prefabs are in `Assets/Prefabs/Enemies`.

## Shared behavior

| Value | Setting |
| --- | --- |
| Health | 10 (two hits from the slash or hat) |
| Walk speed | 3 |
| Damage to player | 1 heart, with knockback |
| Damage to tower | 1 heart, then the enemy explodes |

**Targeting**

- By default an enemy walks toward the **nearest tower** (anything tagged `Tower`).
- If a player comes within **4 units**, it chases the player instead. When the player gets away it goes back to the nearest tower. On `multiplayer-stage7` it chases the nearest living player.

**Jumping**

- Enemies jump when their target is at least 1 unit above them and within 3 units sideways.
- They jump just high enough to reach the target, up to 4 units, with a 1 s cooldown.
- They use 3x gravity and fall 1.5x faster than they rise, so jumps are snappy.

**Getting hit**

- Hits knock them back with physics, and their chase logic pauses until the push ends.
- When they die they slow down to 20% speed and play an explosion animation, then are removed.

## Wasp

The basic enemy.

- Flashes **black** when hit (Wasps are already red).
- **Explodes on contact** with the player, as well as at the tower. It still explodes if the player is in their post-hit protection and takes no damage.

## Ghost

- **Phases in and out**: visible for 3 s, then faded out for 1.5 s, on repeat.
- While faded out it is almost invisible (5% opacity), **passes through players**, and **can't be hit** by the slash or the hat. The hat flies through it.
- Flashes **red** when hit.
- Does not explode when it touches the player. It keeps going and can hit again.

> **Note:** Waves currently only spawn Wasps. The Ghost prefab is set up on `LevelManager` but not yet used by the wave spawner. See [Levels and Waves](Levels-and-Waves).

## Art in the project

`Assets/Sprites/Enemies` also has a `RangedEnemy` sprite folder, a possible future enemy that has no prefab or script yet.
