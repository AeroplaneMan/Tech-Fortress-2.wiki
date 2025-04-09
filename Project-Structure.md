# Project Structure

## **Assets/, Hierarchy placement in Unity**
### **1. Animations/** *(Contains all animation-related assets)*
   - `GameRestart/` Animator controller for the Restart Animation, Player --> Canvas --> GameRestart--> Animator.
   - `Restart Animation/` Plays when the player is at 0HP, inside the GameRestart animator controller.

![Image of Restart Animation inside the controller](https://github.com/user-attachments/assets/f9601c1a-94fa-4202-bde3-3ec5a0bad312)

***

### **2. Enemy/** *(All assets related to the Enemy)*
   - `Miscellaneous/` Old Scripts used for the original enemies in the game, nothing to worry about.
   - `SciFiWarriorPBRHPolyart/` Prefab used for the Enemies in-game.

***

### **3. Materials/** *(The only ones that need attention are):*
   - `friction` Used for Player Movement Physics.
   - `Wall Material.mat` Used to make out-of-bounds walls transparent.

***

### **4. Prefabs/** *(Assets that don't need its own category)*
   - `Art/` Assets used for the _unused_ Laboratory level assets. 
   - `Fantasy Skybox FREE/` Asset used for the Skybox in-game.
   - `Main Menu/` Assets used for the Main Menu.
   - `Samples/` ProBuilder stuff, nothing important.
   - `VolumetricLines/` Used for the lasers of the Laser Gun.

***

### **5. Scenes/** *(Game levels and UI)*
   - `MainMenu.unity` Main menu UI.
   - `SmarterEnemyScene` Demo level of the game.

***

### **6. Scripts/**
#### **Enemy**
   - `EnemyAI.cs` Controls the behavior of an enemy AI, including movement, attacking, and taking damage.
   - `EnemyShooter.cs` Handles the shooting behavior of an enemy, including raycasting and bullet trails.
   - `EnemySpawner.cs` Handles spawning enemies in the game at random positions within a defined area.

#### **Player**
   - `MoveCamera.cs` Updates the camera's position to match a target position every frame.
   - `PlayerCam.cs` Controls the player's camera and mouse look functionality.   
   - `PlayerDamage.cs` Handles the player's health, damage, death, and game over behavior.
   - `PlayerMovement.cs` Handles all player movement, including walking, sprinting, jumping, crouching, sliding, and air control.
   - `Sliding.cs` Manages the player's sliding mechanic, including movement, timer, and scaling.

#### **UI**
   - `GameOverUI.cs` Manages the game over UI, audio, and freezing the game when the player dies.
   - `LevelCompleteCheck.cs` Handles level completion, checking if enough enemies have been defeated.
   - `MainMenu.cs` Handles menu navigation, game start/exit.
   - `PauseMenu.cs` Handles pause menu navigation, continuing/exiting the game.

***

### **7. Settings/** *(Built-in Unity scriptable objects used for the game's graphics)*

***

### **8. Sounds/** *(Music used throughout the game)*
   - `Sounds/Dr. Robotnik's Mean Bean Machine - 2 Player Vs.mp3` Song used for the Main Menu (Song Name: [Dr. Robotnik's Mean Bean Machine - 2 Player Vs](https://www.youtube.com/watch?v=2558kyUsDE8)).
   - `Sounds/youtube_9HfgjgyxlLk_audio.mp3` Song used for the Pause Menu (Song Name: [Yakuza 0 OST - Substories Track (Apathy/Guitar Riff) Extended](https://www.youtube.com/watch?v=4dA7xyeTDXg)).
   - `Sounds/youtube_9HfgjgyxlLk_audio.mp3` Song used for the Demo Level (Song Name: [Crush 40 - I Am... All Of Me](https://www.youtube.com/watch?v=NucG0kD3pkg)).
   - `Sounds/youtube_OzGvRyGbVao_audio.mp3` Song used for the Game Over Screen (Song Name: [Mario Kart DS OST - Boss Battle](https://www.youtube.com/watch?v=OzGvRyGbVao)).

***

### **9. Weapons/** *(All assets used for the in-game weapons, besides scripts)*

***