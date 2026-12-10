



# XRApp

A 3D Unity prototype built in **Unity 6.3 LTS** (`6000.3.30f1`, DirectX 11) featuring a ground plane, a physics-driven player sphere, collectible cylinders, obstacle blocks, and a player controller script.

## Project Structure
- `Assets/Scenes/` — Scene files (including `MainLevel`)
- `Assets/Materials/` — Materials (`GroundMat`, `PlayerMat`, `CoinMat`)
- `Assets/scripts/` — C# scripts (`PlayerController.cs`)
- `Packages/` & `ProjectSettings/` — Unity package manifest and project configuration

## Controls & Gameplay
- **Move:** `WASD` or **Arrow Keys** to apply force to the `Player` sphere via `Rigidbody`.
- **Collectibles:** Touching `Coin`-tagged trigger cylinders increments the score and removes the collected cylinder.
- **Respawn:** Falling below the platform (`Y < -5`) reloads the active scene.

## Running the Project
1. Open **Unity Hub** and load the project using **Unity 6.3 LTS (`6000.3.30f1`)**.
2. Open `MainLevel` from `Assets/Scenes` (or `Assets`).
3. Click **Play** in the Unity Editor to test.
