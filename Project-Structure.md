# Project Structure

## **Assets/, Hiearchy placement in Unity** *(Main directory for game content)*
### **1. Animations/** *(Contains all animation-related assets)*
   - `GameRestart/` Animator controller for the Restart Animation, Player --> Canvas --> GameRestart--> Animator
   - `Restart Animation/` Plays when the player is at 0HP, inside the GameRestart animator controller

![Image of Restart Animation inside the controller](https://github.com/user-attachments/assets/f9601c1a-94fa-4202-bde3-3ec5a0bad312)

***

### **2. Enemy/** *(All assets related to the Enemy)*
   - `SFX/` *(Gunshots, zombie growls, footsteps, etc.)*
   - `Music/` *(Background music and theme tracks)*

***

### **3. Materials/** *(Holds all material assets for rendering)*

***

### **4. Prefabs/** *(Reusable game objects, reducing redundancy)*
   - `Enemies/` *(Zombie, robots, ghosts, etc.)*
   - `Weapons/` *(Gun models, projectile bullets)*
   - `Props/` *(Environment details like barricades, obstacles)*

***

### **5. Scenes/** *(Organized game levels and UI screens)*
   - `MainMenu.unity` *(Main menu UI)*
   - `Level_1.unity` *(First level of the game)*
   - `GameOver.unity` *(Game over screen)*

***

### **6. Scripts/** *(All game logic categorized)*
#### **Player**
   - `PlayerController.cs` *(Handles movement, shooting, interactions)*
   - `PlayerHealth.cs` *(Manages player health and damage)*
   - `PlayerWeapons.cs` *(Handles weapon switching, firing, reloading)*

#### **Enemies**
   - `EnemyAI.cs` *(Handles enemy pathfinding and attack logic)*
   - `EnemySpawner.cs` *(Controls enemy spawning frequency and location)*
   - `EnemyShooter.cs` *(Handles shooting for ranged enemies)*

#### **Game Management**
   - `GameManager.cs` *(Controls game state, timers, win/lose conditions)*
   - `LevelCompleteCheck.cs` *(Tracks enemy kills and level progression)*
   - `Leaderboard.cs` *(Manages score tracking and leaderboards)*

#### **UI**
   - `MainMenuUI.cs` *(Handles menu navigation, start, exit)*
   - `HUD.cs` *(Displays health, ammo, score in-game)*

***

### **7. Shaders/** *(Custom shaders for visuals, effects, and post-processing)*

***

### **8. Textures/** *(Images and sprite sheets for UI, environment, and characters)*

***

### **9. VFX/** *(Particle systems for explosions, blood splatter, etc.)*

---

### **3. Physics Settings** *(Adjust gravity, collision detection)*

### **4. Input Manager** *(Define keyboard, controller inputs)*
