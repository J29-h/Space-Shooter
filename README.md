# Space Shooter

A 2D arcade space shooter made in **Unity** with **C#** during the Saudi Digital Academy (SDA) Unity workshop (2024).

## Gameplay

- Move left and right with the arrow keys or A/D, and shoot with **Space**.
- Enemy ships spawn at random positions and intervals. Meteors fall at random speeds.
- Shooting a meteor scores **+1** and shooting an enemy ship scores **+2**.
- At **50 points** the ship upgrades to a stronger weapon. Reaching **100 points** wins the game.
- You have **3 lives**, and the ship respawns after a hit until the game is over.
- The high score is saved between sessions.

## What I built

- **Game managers:** singleton `LevelManager` (lives, respawn, win and game-over pop-ups), `ScoreManager` (score and saved high score with `PlayerPrefs`), and `AudioManager` (shot and explosion sounds).
- **Spawning:** `EnemyGenerator` uses a coroutine to spawn enemies at random positions and times.
- **Gameplay scripts:** player movement and shooting, bullets, enemies, meteors, and explosion effects.
- **UI animation:** score, high score, and lives slide in with LeanTween, and text uses TextMesh Pro.

## Tech

Unity 2021.3 · C# · TextMesh Pro · LeanTween

## Run it

Open the project folder in **Unity Hub** with Unity 2021.3, open `Assets/Scenes/Gameplay.unity`, and press **Play**.

## Credits

Made while following the SDA workshop lessons and assignments. Art from the "Space shooter assets (300 assets)" pack and animation with [LeanTween](https://github.com/dentedpixel/LeanTween).
