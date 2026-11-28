# 🐍 JDAKE SNAKE GAME – SKETCH EXPLAINED

## 1. Introduction

The JDAKE Snake Game sketch is the main program responsible for running the entire game.<br>
It is written in Arduino C++ and designed for the Arduino Mega 2560, SSD1306 OLED display and joystick controller.<br>
The program combines classic Snake gameplay with arcade-style menus, multiple game modes, progression systems, animations, challenges and customisation.<br>

## 2. Hardware and Libraries

The sketch uses the following hardware:<br>

- **Arduino Mega 2560:** Main controller that executes the game logic.<br>
- **SSD1306 OLED (128×64):** Displays the game, menus, animations and statistics.<br>
- **Joystick:** Controls snake movement and menu navigation.<br>

The program includes these libraries:<br>

- `Wire.h` – I2C communication with the OLED.<br>
- `EEPROM.h` – Saving and loading player progress.<br>
- `stdio.h` – Formatting text and numerical values.<br>
- `Adafruit_GFX.h` – Graphics drawing functions.<br>
- `Adafruit_SSD1306.h` – SSD1306 OLED display control.<br>

## 3. Game Configuration and Variables

The configuration section defines important game settings, including screen dimensions, joystick thresholds, snake size, food size, power-up hitboxes, difficulty intervals and progression limits.<br>

It also defines the four difficulties:<br>
- Easy<br>
- Normal<br>
- Hard<br>
- Extreme<br>

The four worlds are Jungle Ruins, Desert, Neon City and Space.<br>

The sketch uses variables to track the snake's position, direction, length, score, level, food, power-ups, achievements and other gameplay information.<br>

## 4. Game Modes and States

The game supports three main modes:<br>

- **Normal Mode:** Traditional Snake gameplay with difficulty-based progression and score records.<br>
- **World Mode:** Explore themed worlds, avoid obstacles and defeat world bosses.<br>
- **Endless Mode:** Continue progressing through levels while trying to achieve a higher score.<br>

The game-state system controls which screen or activity is currently running.<br>
These states include the main menu, mode selection, gameplay, tutorial, pause screen, victory screen, game-over screen, settings and progression menus.<br>

## 5. Startup and Display System

The `setup()` function prepares the hardware and loads the saved game information before starting the game.<br>

The startup animation displays the JDAKE logo, arcade system label and loading progress bar.<br>

Several drawing functions are used throughout the sketch to create centred text, arcade frames, buttons and world illustrations.<br>

## 6. Main Menu and Navigation

The main menu provides access to starting a game, the tutorial and settings.<br>

The mode-selection menu allows players to choose Normal Game, World Mode or Endless Mode.<br>

The joystick is used to navigate between options, while the joystick button confirms selections.<br>

The settings menu is divided into pages to keep the small OLED interface organised.<br>

## 7. Snake Movement and Gameplay

The snake is represented using arrays that store the X and Y coordinates of its body segments.<br>

The joystick controls the snake's direction.<br>
Movement is restricted to the game's movement grid, and direction locking helps prevent invalid reverse turns.<br>

The game checks collisions with walls, the snake's own body and mode-specific hazards.<br>

Eating food increases the score and snake length, while the level increases as more food is collected.<br>

## 8. Food and Scoring System

The sketch supports three food types:<br>

- Standard food – 1 point.<br>
- Five-point food – 5 points.<br>
- Premium food – 10 points.<br>

Food is randomly generated and checked against the snake, obstacles and power-ups to avoid invalid placement.<br>

The scoring system also includes combo multipliers, double-points effects and level-up bonuses.<br>

## 9. Power-Up System

Three power-ups are available:<br>

- **Shield:** Protects the snake from one collision.<br>
- **Slow Motion:** Temporarily reduces the snake's movement speed.<br>
- **Double Points:** Doubles points earned from food.<br>

Power-ups appear on the board for a limited time, and their effects also have a limited duration.<br>

## 10. Combo System

The combo system rewards players for collecting food repeatedly within a four-second time window.<br>

As the combo count increases, the combo multiplier rises up to Tier 5.<br>

Higher combo tiers also improve the chances of receiving valuable food and power-ups.<br>

## 11. Worlds and Environmental Hazards

World Mode contains four themed environments:<br>

- **Jungle Ruins:** Features jungle-themed decorations and thorny obstacles.<br>
- **Desert:** Features desert scenery and rocky obstacles.<br>
- **Neon City:** Features futuristic buildings and laser-style obstacles.<br>
- **Space:** Features asteroid obstacles and meteor showers.<br>

World obstacles are checked for collisions and are disabled outside World Mode.<br>

## 12. World Boss System

World bosses become available after the player reaches Level 5 in World Mode.<br>

Each boss has eight health points.<br>

Collecting food during the boss encounter reduces its health.<br>

The boss periodically warns the player before firing a horizontal laser attack.<br>

Defeating the boss completes the current world and saves its completion status.<br>

## 13. Space World Meteor Shower

The Space World meteor system has four states:<br>

1. Idle – Waiting for the next meteor.<br>
2. Warning – Displays the meteor's landing position.<br>
3. Falling – Animates the meteor travelling towards its target.<br>
4. Impact – Displays the impact effect and checks collision with the snake.<br>

Meteor frequency increases as the player advances through levels.<br>

## 14. Achievements and Secret Challenges

The achievement system tracks nine achievements, including food collection, score milestones, power-up collection, combos, level progression, games played and difficulty completion.<br>

The secret challenge system tracks three hidden objectives:<br>

- Combo Legend – Reach a ten-food combo.<br>
- Boss Slayer – Defeat a world boss.<br>
- Endless Survivor – Reach 150 points in Endless Mode.<br>

Completing all three secret challenges unlocks the Phantom skin.<br>

## 15. Daily Challenges

The daily challenge system contains three objectives:<br>

- Eat 20 foods to unlock Flame.<br>
- Collect 3 power-ups to unlock Frost.<br>
- Reach Combo Tier 3 to unlock Toxic.<br>

The challenge system tracks progress, displays completion marks and manages its 24-hour reset timer.<br>

## 16. Snake Garage and Accessories

The Snake Garage allows players to select different snake appearances.<br>

The available styles include Classic, Dotted, Outline, Flame, Frost, Toxic, Champion, Phantom and World Master.<br>

Some styles are unlocked through daily challenges, achievements, secret challenges and world completion.<br>

The accessory system provides cosmetic additions such as crowns, horns, helmets, antennas and halos.<br>

Accessories do not change the snake's collision hitbox.<br>

## 17. Survival Medals

The survival medal system awards three medals based on completed secret challenges:<br>

- Bronze – Complete one secret challenge.<br>
- Silver – Complete two secret challenges.<br>
- Gold – Complete all three secret challenges.<br>

Medal progress is saved so earned rewards remain available after restarting the game.<br>

## 18. EEPROM Save System

The sketch uses the Arduino Mega 2560's EEPROM memory to preserve important player progress.<br>

Saved information includes high scores, lifetime statistics, achievements, selected snake skins, world completion, secret challenges, daily challenge progress, survival medals and equipped accessories.<br>

The snake skin storage also uses a backup value and verification byte to help detect invalid or incomplete saved records.<br>

## 19. Graphics and Animations

The sketch uses Adafruit GFX drawing functions to render graphics directly on the OLED display.<br>

Its visual effects include:<br>

- Snake skin animations.<br>
- Food collection animations.<br>
- Particle bursts.<br>
- Floating score messages.<br>
- Power-up shield aura.<br>
- Victory fireworks.<br>
- Game-over effects.<br>
- World-specific decorations.<br>

## 20. Tutorial System

The tutorial introduces players to the basic gameplay mechanics.<br>

It demonstrates avoiding walls, avoiding the snake's own body and collecting food.<br>

Players can also pause or exit the tutorial.<br>

## 21. Main Loop – `loop()`

The `loop()` function is the central execution cycle of the entire game.<br>

It repeatedly checks player input, updates timers, processes gameplay events, manages menu navigation and draws the appropriate screen.<br>

Depending on the current game state, it runs the relevant system, such as gameplay, settings, tutorial, world selection, daily challenges or result screens.<br>

This allows the different game systems to operate together without requiring a separate program for each feature.<br>

## 22. Conclusion

The JDAKE Snake Game sketch combines gameplay logic, graphics, progression, persistent storage and interactive menus into one Arduino program.<br>

Its modular function structure makes it possible to maintain and expand individual systems while keeping them connected through the main game loop.<br>

The result is an arcade-style Snake game that goes beyond the traditional version with worlds, bosses, challenges, achievements, customisation and long-term progression.