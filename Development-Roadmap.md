# Development Roadmap

## Done

- Platformer movement: run, jump, half jump, dash, slide, slopes, one-way platforms
- Slash attack and bouncing hat throw, with knockback and hit flashes
- Wasp and Ghost enemies with chase and jump AI
- Player and tower health, low health warning, game over and restart
- Waves for levels 1 to 5, with level banners
- Tower building from the shop
- Smooth camera follow
- Co-op for up to 4 players over local network, Unity Relay and Steam (`multiplayer-stage7`)

## Next up

- **Win state.** Define what happens after the last level (only levels 1 to 5 exist; there is banner art up to 10).
- **Ghosts in waves.** Add the Ghost to the wave spawner and mix enemy types per level.
- **Gold.** Earn gold from enemies and spend it in the shop. Shared between players in co-op.
- **Towers that fight.** Give built towers attacks, prices, and upgrades.
- **Merge multiplayer** into `dev`, and bring `dev` into `main`.

## Later

- Wenthill's own Steam app ID, replacing Spacewar (480).
- More towns and maps to defend.
- New enemies (there is art for a ranged enemy).
- Audio and more visual feedback.
- Multiplayer fixes: keep a player's slot when they rejoin, and hide Start Game for players who join mid-game.
