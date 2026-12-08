# IndieBoy

A 2D run-and-gun platformer made in Unity, for Android and desktop. Jump across platforms, shoot enemies, collect coins, and buy better weapons in the shop.

## Gameplay

- **Six levels** plus a **Challenge** level, picked from a level selector. Finishing a level unlocks the next.
- **Three weapons:** a pistol to start with, then an automatic gun and a bazooka (rocket launcher) that you buy in the shop. Switch between the ones you own.
- **Ammunition** is picked up in levels or bought in the shop.
- **Enemies that shoot back**, and a **boss** with its own gun.
- **Level pieces:** spikes, trampolines, elevators, coins, extra lives, weapon and ammo pickups.
- A health bar of 100 points. Money, owned weapons, and unlocked levels are saved on the device.

### Controls

| Action | Android | Desktop |
| --- | --- | --- |
| Move | On-screen left / right buttons | Arrow keys or A / D |
| Jump | On-screen button | Space |
| Shoot | On-screen button | Right Ctrl |
| Change weapon | On-screen button | Right Alt |

The on-screen buttons are removed automatically on non-mobile builds (`DestroyOnNonMobile.cs`).

## Project

| | |
| --- | --- |
| Engine | Unity 5.2.1f1 |
| Platforms | Android, Windows / macOS / Linux |
| Language | C# |

```text
Assets/
├── Scenes/              MainMenuScene, LevelSelector, Level1–Level6, Challenge, Shop
├── Scripts/
│   ├── Game/Player/     Movement, jumping, guns, bullets and rockets, health, ammo
│   ├── Game/Enemy/      Enemies, enemy guns, boss
│   ├── Game/Collection/ Coins, lives, ammo, weapons, end of level
│   ├── Game/            Camera follow, elevators, trampolines, spikes, pause panel
│   ├── LevelSelector/   Level unlocking
│   ├── Shop/            Buying and selling weapons and ammo
│   └── ScoreScript.cs   Money
├── Prefabs/, Graphics/, Animation/, PhysicsMaterial/
```

## Opening the project

1. Install **Unity 5.2** (5.2.1f1) from the [Unity download archive](https://unity.com/releases/editor/archive), with Android Build Support if you want the mobile version. Newer versions can open it after an automatic upgrade.
2. Open the repository folder in Unity Hub.
3. Open `Assets/Scenes/MainMenuScene.unity` and press Play. In the editor, use the desktop keys above.

Comments in the code are in Slovak.
