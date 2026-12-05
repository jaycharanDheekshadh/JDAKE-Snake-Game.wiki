
<h1>🐍 JDAKE SNAKE GAME – SKETCH EXPLAINED</h1>

<p>
  Welcome to the JDAKE Snake Game Sketch Explained page!
  This guide explains the basic structure, hardware configuration,
  game logic, display systems, progression and storage architecture
  used in JDAKE V1.3 SZN-2.
</p>

<p><strong>Current Version: V1.3 SZN-2</strong><br>
<strong>Release Date: December 6, 2026</strong></p>

<hr>

<h2>1. Introduction</h2>

<p>
  The JDAKE Snake Game sketch is the main program responsible
  for running the entire game.
</p>

<p>
  It is written in Arduino C++ and currently developed for
  the ESP32 Dev Module, with separate OLED and TFT display editions.
</p>

<p>
  The project originally started with the Arduino Mega 2560,
  SSD1306 OLED display and joystick controller. The Mega
  remains the legacy hardware platform for earlier releases.
</p>

<p>
  The program combines classic Snake gameplay with arcade-style
  menus, five game modes, progression systems, animations,
  challenges, account management and customization.
</p>

<hr>

<h2>2. Hardware and Libraries</h2>

<p>JDAKE V1.3 SZN-2 currently uses the following hardware:</p>

<h3>ESP32 Dev Module</h3>

<ul>
<li><strong>ESP32 Dev Module:</strong> Main controller that executes game logic, handles inputs, manages storage and controls the selected display.</li>
<li><strong>SSD1306 OLED:</strong> Used by the OLED Edition to display menus, gameplay, animations and statistics.</li>
<li><strong>ST7789 TFT:</strong> Used by the TFT Edition to display full-colour graphics, menus and gameplay.</li>
<li><strong>HW-504 Joystick:</strong> Controls snake movement and menu navigation.</li>
</ul>

<h3>ESP32 Joystick Connections</h3>

<table>
<thead>
<tr><th>Joystick Pin</th><th>ESP32 Pin</th></tr>
</thead>
<tbody>
<tr><td>GND</td><td>GND</td></tr>
<tr><td>VCC</td><td>3.3V</td></tr>
<tr><td>VRX</td><td>GPIO 34</td></tr>
<tr><td>VRY</td><td>GPIO 35</td></tr>
<tr><td>SW</td><td>GPIO 27</td></tr>
</tbody>
</table>

<p>
  The ESP32 normally uses 12-bit analog readings, ranging from
  0 to 4095. The joystick thresholds are configured accordingly.
</p>

<h3>OLED Edition – SSD1306</h3>

<ul>
<li>Display product code: GM009605V4.3</li>
<li>Resolution: 128 × 64 pixels</li>
<li>Communication: I²C</li>
<li>I²C address: 0x3C</li>
<li>SCL: GPIO 21</li>
<li>SDA: GPIO 23</li>
</ul>

<h3>TFT Edition – ST7789</h3>

<ul>
<li>Display: 1.9-inch ST7789 TFT</li>
<li>Resolution: 170 × 320 pixels</li>
<li>Landscape rendering: 320 × 170 pixels</li>
<li>Communication: SPI</li>
<li>SPI Clock: GPIO 18</li>
<li>SPI MOSI: GPIO 23</li>
<li>RES: GPIO 25</li>
<li>DC: GPIO 14</li>
<li>CS: GPIO 13</li>
<li>BLK: 3.3V</li>
</ul>

<p>
  The OLED and TFT editions use separate display configurations,
  drivers and rendering systems. The ESP32 runs one edition's
  firmware at a time.
</p>

<h3>Required Software Libraries</h3>

<p><strong>Common libraries:</strong></p>

<ul>
<li><code>EEPROM.h</code> – Compatible non-volatile storage interface.</li>
<li><code>stdio.h</code> – Formatting text and numerical values.</li>
<li><code>Adafruit_GFX.h</code> – Graphics drawing functions.</li>
</ul>

<p><strong>OLED Edition:</strong></p>

<ul>
<li><code>Wire.h</code> – I²C communication with the OLED.</li>
<li><code>Adafruit_SSD1306.h</code> – SSD1306 OLED display control.</li>
</ul>

<p><strong>TFT Edition:</strong></p>

<ul>
<li><code>SPI.h</code> – SPI communication with the TFT.</li>
<li><code>Adafruit_ST7789.h</code> – ST7789 TFT display control.</li>
</ul>

<h3>Legacy Arduino Mega 2560 Hardware</h3>

<p>
  Earlier JDAKE versions used the Arduino Mega 2560 with an
  SSD1306 OLED and joystick controller.
</p>

<p>Legacy hardware connections:</p>

<table>
<thead>
<tr><th>Component</th><th>Mega Connection</th></tr>
</thead>
<tbody>
<tr><td>OLED GND</td><td>GND</td></tr>
<tr><td>OLED VDD</td><td>3.3V</td></tr>
<tr><td>OLED SCL</td><td>Pin 21</td></tr>
<tr><td>OLED SDA</td><td>Pin 20</td></tr>
<tr><td>Joystick GND</td><td>GND</td></tr>
<tr><td>Joystick VCC</td><td>5V</td></tr>
<tr><td>Joystick VRX</td><td>A0</td></tr>
<tr><td>Joystick VRY</td><td>A1</td></tr>
<tr><td>Joystick SW</td><td>Pin 2</td></tr>
</tbody>
</table>

<p>
  The legacy Mega uses 10-bit analog readings, ranging from
  0 to 1023, unlike the usual 12-bit ESP32 readings.
</p>

<hr>

<h2>3. Game Configuration and Variables</h2>

<p>
  The configuration section defines important game settings,
  including screen dimensions, joystick thresholds, snake size,
  food size, power-up hitboxes, difficulty intervals and
  progression limits.
</p>

<p>It also defines the four difficulties:</p>

<ul>
<li>Easy</li>
<li>Normal</li>
<li>Hard</li>
<li>Extreme</li>
</ul>

<p>The four worlds are:</p>

<ul>
<li>Jungle Ruins</li>
<li>Desert</li>
<li>Neon City</li>
<li>Space</li>
</ul>

<p>
  The sketch uses variables to track the snake's position,
  direction, length, score, in-run level, food, power-ups,
  achievements, accounts, Ranked progression and other
  gameplay information.
</p>

<p>
  Display dimensions and joystick thresholds are configured
  according to the selected hardware edition.
</p>

<hr>

<h2>4. Game Modes and States</h2>

<p>The game supports five main modes:</p>

<ul>
<li><strong>Normal Mode:</strong> Traditional Snake gameplay with difficulty-based progression and score records.</li>
<li><strong>World Mode:</strong> Explore themed worlds, avoid obstacles and defeat world bosses.</li>
<li><strong>Endless Mode:</strong> Continue playing and aim for a higher score.</li>
<li><strong>Champion Tournament:</strong> Compete in the offline Ranked system and progress through 20 ranks.</li>
<li><strong>Boss Rush:</strong> Fight all four world bosses in sequence.</li>
</ul>

<p>
  The game-state system controls which screen or activity is
  currently running.
</p>

<p>Examples of game states include:</p>

<ul>
<li><strong>START:</strong> Main menu.</li>
<li><strong>MODE_SELECT:</strong> Game mode selection.</li>
<li><strong>SECRET_MENU:</strong> Secret challenges and related content.</li>
<li><strong>PLAYING:</strong> Active Snake gameplay.</li>
<li><strong>TUTORIAL:</strong> Gameplay instructions.</li>
<li><strong>PAUSED:</strong> Suspended gameplay.</li>
<li><strong>GAMEOVER:</strong> Game over and result handling.</li>
<li><strong>VICTORY:</strong> Victory result screen.</li>
<li><strong>SETTINGS:</strong> Game and display settings.</li>
<li><strong>DIFFICULTY_MENU:</strong> Difficulty selection.</li>
<li><strong>ACHIEVEMENTS_MENU:</strong> Achievement progress.</li>
<li><strong>STATISTICS_MENU:</strong> Gameplay and Ranked statistics.</li>
<li><strong>SNAKE_STYLE_MENU:</strong> Snake skins and accessories.</li>
<li><strong>WORLD_MENU:</strong> World selection and progression.</li>
<li><strong>DAILY_MENU:</strong> Daily tasks.</li>
<li><strong>MEDALS_MENU:</strong> Medal collection.</li>
</ul>

<hr>

<h2>5. Startup and Display System</h2>

<p>
  The <code>setup()</code> function prepares the hardware,
  initializes the selected display, configures the joystick
  inputs and loads saved game information before starting the game.
</p>

<h3>OLED Edition</h3>

<p>
  The OLED initialization system configures the SSD1306 display
  through I²C. Drawing functions create monochrome text, menus,
  arcade frames, buttons and gameplay graphics.
</p>

<h3>TFT Edition</h3>

<p>
  The TFT initialization system configures the ST7789 display
  through SPI. It uses full-colour drawing functions to render
  the interface in landscape orientation at 320 × 170 pixels.
</p>

<p>
  The TFT renderer manages display memory carefully and uses
  smaller rendering buffers to avoid unnecessarily large
  framebuffer allocations.
</p>

<p>
  Both editions maintain separate display initialization,
  drawing functions and visual configurations.
</p>

<hr>

<h2>6. Main Menu and Navigation</h2>

<p>
  The main menu provides access to starting a game,
  the tutorial and settings.
</p>

<p>
  The mode-selection menu allows players to choose between
  Normal Game, World Mode, Endless, Champion Tournament
  and Boss Rush.
</p>

<p>
  The joystick is used to navigate between options, while
  the joystick button confirms selections.
</p>

<p>
  Menus and settings are organised into separate screens
  and pages to keep navigation clear.
</p>

<p>
  The OLED and TFT editions use different screen layouts
  and rendering functions.
</p>

<hr>

<h2>7. Snake Movement and Gameplay</h2>

<p>
  The snake is represented using arrays that store the X
  and Y coordinates of its body segments.
</p>

<p>
  The joystick controls the snake's direction. Movement is
  restricted to the game's movement grid, and direction locking
  helps prevent invalid reverse turns.
</p>

<p>
  The game checks collisions with walls, the snake's own body
  and mode-specific hazards.
</p>

<p>
  Eating food increases the score and snake length, while the
  in-run level increases as more food is collected.
</p>

<hr>

<h2>8. Food and Scoring System</h2>

<p>The sketch supports three food types:</p>

<ul>
<li><strong>Standard food:</strong> 1 point.</li>
<li><strong>Five-point food:</strong> 5 points.</li>
<li><strong>Premium food:</strong> 10 points.</li>
</ul>

<p>
  Food is randomly generated and checked against the snake,
  obstacles and other active objects to avoid invalid placement.
</p>

<p>
  The scoring system also includes combo multipliers,
  Double Points effects and level-up bonuses.
</p>

<h3>Display Differences</h3>

<ul>
<li><strong>OLED:</strong> Food types are distinguished using shapes and symbols.</li>
<li><strong>TFT:</strong> Standard, Mid and Premium food use colour-coded visuals for easier identification.</li>
</ul>

<p>
  Champion Tournament uses fixed scoring rules. Only standard
  1-point food can spawn in Ranked. Five-point and premium
  food are disabled.
</p>

<hr>

<h2>9. Power-Up System</h2>

<p>Three power-ups are available:</p>

<ul>
<li><strong>Shield:</strong> Protects the snake from one collision.</li>
<li><strong>Slow Motion:</strong> Temporarily reduces the snake's movement speed.</li>
<li><strong>Double Points:</strong> Doubles points earned from food.</li>
</ul>

<p>
  Power-ups appear on the board for a limited time,
  and their effects also have a limited duration.
  Their effects last approximately 8 seconds after collection.
</p>

<p>
  Power-ups are disabled in Champion Tournament.
</p>

<h3>TFT Power-Up Visuals</h3>

<ul>
<li><strong>Shield:</strong> Cyan indicator and protective barrier around the snake's head.</li>
<li><strong>Slow Motion:</strong> Yellow indicator without a head barrier.</li>
<li><strong>Double Points:</strong> Magenta indicator without a head barrier.</li>
</ul>

<p>
  Only Shield activates the protective barrier around the snake's head.
  The barrier disappears when the Shield effect expires.
</p>

<hr>

<h2>10. Combo System</h2>

<p>
  The combo system rewards players for collecting food repeatedly
  within a four-second time window.
</p>

<p>
  As the combo count increases, the combo multiplier rises
  up to Tier 5.
</p>

<p>
  Higher combo tiers also improve the chances of receiving
  valuable food and power-ups.
</p>

<hr>

<h2>11. Worlds and Environmental Hazards</h2>

<p>World Mode contains four themed environments:</p>

<ul>
<li><strong>Jungle Ruins:</strong> Jungle-themed decorations and thorny obstacles.</li>
<li><strong>Desert:</strong> Desert scenery and rocky obstacles.</li>
<li><strong>Neon City:</strong> Futuristic buildings and laser-style obstacles.</li>
<li><strong>Space:</strong> Asteroid obstacles and meteor showers.</li>
</ul>

<p>
  World obstacles are checked for collisions and are disabled
  outside World Mode.
</p>

<h3>TFT World Visuals</h3>

<p>The TFT Edition uses different colours for each world:</p>

<ul>
<li>Jungle Ruins – Green.</li>
<li>Desert – Orange.</li>
<li>Neon City – Cyan and neon-inspired colours.</li>
<li>Space – Purple.</li>
</ul>

<hr>

<h2>12. World Boss System</h2>

<p>
  World bosses become available after the player reaches
  Level 5 in World Mode.
</p>

<p>Each boss has eight health points.</p>

<p>
  Collecting food during the boss encounter reduces its health.
</p>

<p>
  The boss periodically warns the player before firing
  a horizontal laser attack.
</p>

<p>
  Defeating the boss completes the current world, saves its
  completion status and awards 20 Player XP.
</p>

<p>
  Defeating all four world bosses unlocks the World Master
  skin and Boss Rush mode.
</p>

<hr>

<h2>13. Space World Meteor Shower</h2>

<p>The Space World meteor system has four states:</p>

<ol>
<li><strong>Idle:</strong> Waiting for the next meteor.</li>
<li><strong>Warning:</strong> Displays the meteor's landing position.</li>
<li><strong>Falling:</strong> Animates the meteor travelling towards its target.</li>
<li><strong>Impact:</strong> Displays the impact effect and checks collision with the snake.</li>
</ol>

<p>
  Meteor frequency increases as the player advances through levels.
</p>

<hr>

<h2>14. Champion Tournament – Ranked System</h2>

<p>
  Champion Tournament is an offline, single-player Ranked mode
  using JDAKE Ranking Points (JRP).
</p>

<p>
  The system contains 20 ranks, beginning at Bronze I and
  progressing to the highest rank, ARCHNEMESIS.
</p>

<ul>
<li>Each cleared round awards +10 JRP.</li>
<li>Each round requires 10 points to clear.</li>
<li>There are 10 rounds in each cycle.</li>
<li>After Round 10, the counter returns to Round 1.</li>
<li>JRP carries forward when players rank up.</li>
<li>Failed rounds return the player to Round 1 and may deduct JRP.</li>
</ul>

<h3>Ranked Restrictions</h3>

<ul>
<li>Only standard 1-point food appears.</li>
<li>Five-point and premium food are disabled.</li>
<li>Power-ups do not spawn in Ranked.</li>
</ul>

<h3>JRP Shield</h3>

<p>
  The JRP Shield is a separate Ranked protection system.
  It can block one failed-round JRP deduction for eligible
  players below Gold I.
</p>

<ul>
<li>Only one charge can be stored.</li>
<li>A used charge recharges after two hours of powered-on time.</li>
<li>It does not protect against Elo Decay.</li>
</ul>

<h3>Elo Decay</h3>

<ul>
<li>Applies at Gold I and above.</li>
<li>Deducts 100 JRP after every two hours of Ranked inactivity.</li>
<li>A warning appears 15 minutes before the deduction.</li>
<li>Playing a Ranked round resets the inactivity timer.</li>
<li>Only powered-on time is counted.</li>
<li>JRP cannot fall below zero.</li>
</ul>

<hr>

<h2>15. Boss Rush System</h2>

<p>
  Boss Rush unlocks after defeating all four world bosses.
  It challenges players to fight consecutive boss battles
  without repeating normal world exploration.
</p>

<ul>
<li>The order is Jungle, Desert, Neon City and Space.</li>
<li>Each boss battle begins with three fresh lives.</li>
<li>After defeating a boss, the next boss appears directly.</li>
<li>Losing all three lives resets the entire attempt to the Jungle Boss.</li>
<li>Defeating all four bosses completes Boss Rush.</li>
</ul>

<h3>Boss Rush Reward</h3>

<p>
  Completing Boss Rush unlocks the exclusive Rush Crown accessory
  and awards a one-time 100 Player XP bonus per account.
</p>

<hr>

<h2>16. Achievements and Secret Challenges</h2>

<p>
  The achievement system tracks nine achievements, including
  food collection, score milestones, power-up collection,
  combos, level progression and difficulty completion.
</p>

<p>The nine achievements are:</p>

<ol>
<li>First Food</li>
<li>Food Master</li>
<li>Score 50</li>
<li>Score 100</li>
<li>Power User</li>
<li>Combo Master</li>
<li>Level 10</li>
<li>Veteran</li>
<li>Beat the Game</li>
</ol>

<p>The secret challenge system tracks three hidden objectives:</p>

<ul>
<li><strong>Combo Legend:</strong> Reach a ten-food combo.</li>
<li><strong>Boss Slayer:</strong> Defeat a world boss.</li>
<li><strong>Endless Survivor:</strong> Reach 150 points in Endless Mode.</li>
</ul>

<p>
  Completing all three secret challenges unlocks the Phantom skin.
</p>

<hr>

<h2>17. Daily Challenges</h2>

<p>The daily challenge system contains three objectives:</p>

<ul>
<li>Eat 20 foods to unlock Flame.</li>
<li>Collect 3 power-ups to unlock Frost.</li>
<li>Reach Combo Tier 3 to unlock Toxic.</li>
</ul>

<p>
  The challenge system tracks progress, displays completion marks
  and manages its 24-hour reset timer.
</p>

<hr>

<h2>18. Snake Garage and Accessories</h2>

<p>
  The Snake Garage allows players to select different snake appearances.
</p>

<p>Available styles include:</p>

<ul>
<li>Classic</li>
<li>Dotted</li>
<li>Outline</li>
<li>Flame</li>
<li>Frost</li>
<li>Toxic</li>
<li>Champion</li>
<li>Phantom</li>
<li>World Master</li>
<li>Golden Snake</li>
</ul>

<p>
  Some skins are unlocked through daily challenges, achievements,
  Secret Quests, world completion and Player Level progression.
</p>

<p>
  Reaching Player Level 10 unlocks Golden Snake.
</p>

<h3>Accessories</h3>

<p>
  The accessory system provides cosmetic additions such as
  crowns, horns, helmets, antennas and halos.
</p>

<p>
  Completing Boss Rush unlocks the Rush Crown.
  Accessories do not change the snake's collision hitbox.
</p>

<hr>

<h2>19. Survival Medals</h2>

<p>
  The survival medal system awards three medals based on
  completed secret challenges:
</p>

<ul>
<li><strong>Bronze:</strong> Complete one secret challenge.</li>
<li><strong>Silver:</strong> Complete two secret challenges.</li>
<li><strong>Gold:</strong> Complete all three secret challenges.</li>
</ul>

<p>
  Medal progress is saved so earned rewards remain available
  after restarting the game.
</p>

<hr>

<h2>20. Player XP and Level Progression</h2>

<p>
  Player XP is separate from the in-run game level and Tournament JRP.
</p>

<table>
<thead>
<tr><th>Action</th><th>XP Earned</th></tr>
</thead>
<tbody>
<tr><td>Collect food</td><td>+2 XP</td></tr>
<tr><td>Collect a power-up</td><td>+3 XP</td></tr>
<tr><td>Defeat a World boss</td><td>+20 XP</td></tr>
<tr><td>Complete an eligible run</td><td>+5 XP</td></tr>
<tr><td>First Boss Rush completion</td><td>+100 bonus XP</td></tr>
</tbody>
</table>

<p>
  Practice runs do not award XP. The Boss Rush completion bonus
  is awarded only once per account.
</p>

<p>
  XP required for the next Player Level starts at 100 XP and
  increases by 50 XP for every subsequent level.
</p>

<p>
  Reaching Player Level 10 unlocks the Golden Snake skin.
</p>

<hr>

<h2>21. Player Titles System – Season 2</h2>

<p>
  Player Titles are account-specific progression rewards
  introduced in V1.3 SZN-2.
</p>

<p>
  Titles unlock automatically when their requirements are met.
  Unlocking a new title does not automatically replace
  the currently equipped title.
</p>

<p>
  Players can browse their collection under Account Settings
  and manually equip or unequip a title.
</p>

<h3>Available Titles</h3>

<ul>
<li>ROOKIE</li>
<li>FOOD HUNTER</li>
<li>COMBO MASTER</li>
<li>VETERAN</li>
<li>WORLD CONQUEROR</li>
<li>BOSS BREAKER</li>
<li>GOLDEN LEGEND</li>
<li>SILVER STAR</li>
<li>GOLD ELITE</li>
<li>PLATINUM ACE</li>
<li>DIAMOND DOMINATOR</li>
<li>IRON WARLORD</li>
<li>NEMESIS</li>
<li>SEASON 1 ARCHNEMESIS</li>
</ul>

<p>
  The SZN-2 ARCHNEMESIS title is reserved for a future version,
  V1.6 SZN-3.
</p>

<hr>

<h2>22. Season 2 Progression</h2>

<p>
  V1.3 SZN-2 introduces a new seasonal Ranked progression cycle.
</p>

<ul>
<li>Eligible ranks reset to Bronze I at the start of Season 2.</li>
<li>The reset is performed only once per account.</li>
<li>Season 1 ARCHNEMESIS eligibility is recorded before the reset.</li>
<li>Eligible Season 1 ARCHNEMESIS accounts receive a special legacy reward.</li>
<li>Permanent Player Titles remain unlocked through seasonal rank resets.</li>
</ul>

<p>
  Players who reach ARCHNEMESIS during Season 2 are planned
  to receive the SZN-2 ARCHNEMESIS title in V1.6 SZN-3.
</p>

<hr>

<h2>23. Account System</h2>

<p>
  The account system supports up to six local player accounts.
</p>

<ul>
<li>Players can sign up for a new account.</li>
<li>Players can log in to an existing account.</li>
<li>Display names can be changed through Account Settings.</li>
<li>Passwords can be changed through Account Settings.</li>
<li>Each account maintains its own supported progression and customization data.</li>
<li>Player Titles are saved as account-specific unlocks.</li>
</ul>

<p>
  Accounts are stored locally on the device. This is not an
  online account service or cloud synchronization system.
</p>

<hr>

<h2>24. EEPROM Save System</h2>

<h3>ESP32 Editions</h3>

<p>
  The ESP32 OLED and TFT editions use EEPROM-compatible storage
  emulation in flash memory to preserve supported game progress.
</p>

<p>
  ESP32 EEPROM emulation requires initialization and committing
  modified data to flash storage.
</p>

<p>Typical operations include:</p>

<pre><code>EEPROM.begin(size);
EEPROM.commit();</code></pre>

<h3>Legacy Arduino Mega 2560 Edition</h3>

<p>
  Earlier JDAKE versions use the Arduino Mega 2560's built-in
  EEPROM memory to save supported game progress.
</p>

<h3>Saved Information</h3>

<p>Supported saved information includes:</p>

<ul>
<li>Account information and player progression.</li>
<li>High scores and lifetime statistics.</li>
<li>Achievement progress and difficulty clears.</li>
<li>World and Secret Quest progression.</li>
<li>Daily challenge progress.</li>
<li>Selected snake skins and accessories.</li>
<li>Player XP and Player Level.</li>
<li>Player Titles and title selection.</li>
<li>Champion Tournament rank, round and JRP.</li>
<li>Supported Ranked protection and seasonal progression data.</li>
<li>Boss Rush completion reward status.</li>
<li>Display settings supported by the selected edition.</li>
</ul>

<p>
  Save data is stored locally. It is not automatically synchronized
  to the cloud or transferred between the Mega and ESP32 platforms.
</p>

<hr>

<h2>25. Graphics and Animations</h2>

<h3>OLED Graphics</h3>

<p>
  The OLED Edition uses Adafruit GFX drawing functions
  to render monochrome graphics directly on the SSD1306 display.
</p>

<h3>TFT Graphics</h3>

<p>
  The TFT Edition uses Adafruit GFX and the ST7789 driver
  to render full-colour graphics.
</p>

<p>Its visual elements include:</p>

<ul>
<li>Colour-coded Standard, Mid and Premium food.</li>
<li>Distinct power-up colours.</li>
<li>World-specific colour environments.</li>
<li>Coloured boss attacks and environmental effects.</li>
<li>A cyan protective barrier around the snake's head when Shield is active.</li>
</ul>

<p>Other visual effects include:</p>

<ul>
<li>Snake skin animations.</li>
<li>Food collection animations.</li>
<li>Particle bursts.</li>
<li>Floating score messages.</li>
<li>Game-over effects.</li>
<li>World-specific decorations.</li>
<li>Boss battle effects.</li>
<li>Rank-up and special rank animations.</li>
</ul>

<p>
  The Shield barrier is exclusive to the regular Shield power-up.
  Slow Motion and Double Points do not activate it.
</p>

<hr>

<h2>26. Tutorial System</h2>

<p>
  The tutorial introduces players to the basic gameplay mechanics.
</p>

<p>It demonstrates:</p>

<ul>
<li>Avoiding walls.</li>
<li>Avoiding the snake's own body.</li>
<li>Collecting food.</li>
<li>Controlling movement using the joystick.</li>
</ul>

<p>Players can also pause or exit the tutorial.</p>

<hr>

<h2>27. Main Loop – <code>loop()</code></h2>

<p>
  The <code>loop()</code> function is the central execution
  cycle of the entire game.
</p>

<p>
  It repeatedly checks player input, updates timers,
  processes gameplay events, manages menu navigation
  and draws the appropriate screen.
</p>

<p>
  Depending on the current game state, it runs the relevant
  system, such as gameplay, settings, tutorial, world selection,
  daily challenges, Ranked progression or result screens.
</p>

<p>
  This allows the different game systems to operate together
  without requiring a separate program for each feature.
</p>

<hr>

<h2>28. Development Branches</h2>

<p>
  JDAKE uses separate development branches for its two ESP32
  display editions.
</p>

<ul>
<li><strong>oled-edition:</strong> Contains the ESP32 OLED version.</li>
<li><strong>tft-edition:</strong> Contains the ESP32 TFT version.</li>
</ul>

<p>
  Each branch maintains its own display-specific sketch,
  drivers, pin configuration and rendering system.
</p>

<p>
  Shared gameplay improvements can be adapted across both
  editions after checking compatibility.
</p>

<hr>

<h2>29. Legacy Platform – Arduino Mega 2560</h2>

<p>
  The Arduino Mega 2560 is the original hardware platform
  used by earlier JDAKE releases.
</p>

<p>Its sketch architecture includes:</p>

<ul>
<li>Arduino Mega 2560 as the main controller.</li>
<li>SSD1306 OLED using I²C communication.</li>
<li>HW-504 joystick using A0, A1 and digital pin 2.</li>
<li>Built-in EEPROM for local save data.</li>
<li>Adafruit SSD1306 and Adafruit GFX for graphics.</li>
</ul>

<p>
  The Mega uses different hardware pins, analog input resolution
  and storage implementation from the current ESP32 editions.
</p>

<p>
  Older Mega sketches remain documented for users maintaining
  the legacy version.
</p>

<hr>

<h2>30. Conclusion</h2>

<p>
  The JDAKE Snake Game sketch combines gameplay logic, graphics,
  progression, persistent storage and interactive menus into
  a hardware-based arcade game.
</p>

<p>
  Its function-based structure makes it possible to maintain
  and expand individual systems while keeping them connected
  through the main game loop.
</p>

<p>
  JDAKE has evolved from its original Arduino Mega 2560
  implementation to the ESP32 platform, with two separate
  display editions.
</p>

<p>
  The OLED Edition preserves the traditional monochrome display
  experience, while the TFT Edition introduces full-colour
  graphics and additional visual possibilities.
</p>

<h3>Play. Progress. Become a Champion.</h3>

<p><strong>Developed by Jaycharan Dheekshadh</strong></p>

<p><strong>One game. Two display editions. Endless challenges. 🐍</strong></p>
