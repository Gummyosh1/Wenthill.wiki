# Player Controls

| Action | Input | Notes |
| --- | --- | --- |
| Move | **A / D** or **Left / Right arrows** | Walk speed 8. Follows slopes up to 60 degrees. |
| Jump | **Space** | Jump power 16. Only from the ground. |
| Short hop | Release **Space** early | Cuts upward speed in half for a smaller jump. |
| Dash | **Left Shift** | Fast horizontal burst (speed 24 for 0.2 s), ignores gravity, leaves a trail. 1 s cooldown. |
| Slide | **Tab** | Slide at speed 10 for 0.5 s. Available just before you touch the ground (when the slide check near your feet hits ground but you are not yet standing). 2 s cooldown. |
| Drop through a platform | **S** or **Down arrow** while standing on a one-way platform | The platform stops colliding with you until you leave it. |
| Slash | **Left mouse button** | See below. |
| Throw hat | **2** (top row or numpad) | See below. Moved from Q, and CapsLock was unreliable on Mac. |
| Open shop | **Escape** | Holds Start Game and Buy (tower). Attacks are disabled while the shop is open. |

## Slash direction

- **While moving**, the slash goes the way you are facing.
- **While standing still**, it goes toward the side of the screen the mouse is on.
- The side is locked when the slash starts, so turning around mid-swing doesn't move it.

## Hat throw

The hat flies straight in the direction you are facing. You can only have one hat out at a time. Walk into it to pick it up. See [Gameplay Systems](Gameplay-Systems#hat-throw) for how it bounces.

## Building a tower

Open the shop with **Escape**, press **Buy**, then move the mouse to choose a spot and **left click** to place it. If the spot overlaps another tower the preview flashes red and you can try again. See [Towers](Towers).
