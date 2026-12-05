
<h1>🧪 JDAKE Snake Game – Behind the Game</h1>

<p>
  Ever wondered how JDAKE Snake Game works behind the scenes?
  This page explores the hardware, software architecture,
  gameplay systems, Ranked progression, Boss Rush, account storage,
  seasonal progression and display technologies powering
  <strong>JDAKE V1.3 SZN-2</strong>.
</p>

<p><strong>Current Version: V1.3 SZN-2</strong><br>
<strong>Release Date: December 6, 2026</strong></p>

<hr>

<h2>📌 1. Project Overview</h2>

<p>
  JDAKE Snake Game is a hardware-based Snake game developed by
  <strong>Jaycharan Dheekshadh</strong>.
</p>

<p>
  The project originally started using an Arduino Mega 2560,
  an SSD1306 OLED display and a joystick controller.
  It has since expanded to the ESP32 platform.
</p>

<p>
  JDAKE combines classic Snake gameplay with multiple difficulties,
  five game modes, achievements, themed worlds, boss battles,
  power-ups, player accounts, Ranked progression, cosmetic rewards
  and local save systems.
</p>

<h3>Current Development Platforms</h3>

<ul>
  <li><strong>ESP32 OLED Edition:</strong> ESP32 Dev Module with an SSD1306 OLED.</li>
  <li><strong>ESP32 TFT Edition:</strong> ESP32 Dev Module with an ST7789 colour TFT.</li>
</ul>

<p>
  Both editions are developed separately, with their own sketches,
  display drivers, wiring configurations and display interfaces.
</p>

<hr>

<h2>🔌 2. Hardware Architecture</h2>

<h3>ESP32 Dev Module – Current Platform</h3>

<p>
  The ESP32 Dev Module is the main controller used by both current
  JDAKE editions.
</p>

<p>It handles:</p>

<ul>
  <li>Joystick input processing.</li>
  <li>Snake movement and collision detection.</li>
  <li>Game state management.</li>
  <li>World and boss systems.</li>
  <li>Ranked progression and player accounts.</li>
  <li>Non-volatile save operations.</li>
  <li>OLED or TFT display communication.</li>
</ul>

<p>
  The ESP32 provides more processing and memory headroom than the
  legacy Arduino Mega 2560, making it suitable for JDAKE's expanded
  gameplay and colour graphics.
</p>

<h3>Legacy Arduino Mega 2560</h3>

<p>
  The Arduino Mega 2560 was the original main controller used by
  earlier JDAKE versions, including the legacy OLED-based releases.
</p>

<p>
  It processed joystick inputs, managed game logic and state
  transitions, handled EEPROM operations and controlled the OLED.
</p>

<p>
  The Mega 2560 remains documented for users of older JDAKE versions.
  It is not the target board for the V1.3 SZN-2 ESP32 editions.
</p>

<hr>

<h2>🖥️ 3. Display Architecture</h2>

<p>
  JDAKE V1.3 SZN-2 supports two separate display technologies.
  Each edition uses its own display communication and rendering system.
</p>

<h3>OLED Edition – SSD1306</h3>

<ul>
  <li>Display: GM009605V4.3</li>
  <li>Resolution: 128 × 64 pixels</li>
  <li>Communication: I²C</li>
  <li>I²C address: 0x3C</li>
  <li>Display supply: 3.3V</li>
  <li>SCL: ESP32 GPIO 21</li>
  <li>SDA: ESP32 GPIO 23</li>
  <li>Graphics: Monochrome rendering</li>
  <li>Libraries: Adafruit SSD1306 and Adafruit GFX</li>
</ul>

<p>
  The OLED Edition maintains the traditional monochrome JDAKE interface.
  Its theme system includes Classic, Neon, Minimal and Retro styles.
</p>

<h3>TFT Edition – ST7789</h3>

<ul>
  <li>Display: 1.9-inch ST7789 TFT</li>
  <li>Resolution: 170 × 320 pixels</li>
  <li>Landscape rendering: 320 × 170 pixels</li>
  <li>Communication: SPI</li>
  <li>Display supply: 3.3V</li>
  <li>SPI Clock: ESP32 GPIO 18</li>
  <li>SPI MOSI: ESP32 GPIO 23</li>
  <li>Reset: ESP32 GPIO 25</li>
  <li>Data/Command: ESP32 GPIO 14</li>
  <li>Chip Select: ESP32 GPIO 13</li>
  <li>Backlight: 3.3V</li>
  <li>Graphics: Full-colour rendering</li>
  <li>Libraries: Adafruit ST7735 and ST7789, Adafruit GFX</li>
</ul>

<p>
  The TFT Edition introduces colour-coded gameplay elements,
  distinct world environments, coloured power-up indicators and
  additional visual effects.
</p>

<p>
  The TFT uses SPI communication. Its SCL and SDA labels refer to
  SPI clock and MOSI signals, not I²C signals.
</p>

<h3>Display Edition Separation</h3>

<p>
  The two editions are maintained independently:
</p>

<ul>
  <li><strong>OLED Edition:</strong> SSD1306 driver and OLED rendering functions.</li>
  <li><strong>TFT Edition:</strong> ST7789 driver and TFT rendering functions.</li>
</ul>

<p>
  Shared gameplay concepts and progression systems can be maintained
  across both editions without requiring identical display code.
</p>

<hr>

<h2>🕹️ 4. Joystick Architecture</h2>

<p>
  Both ESP32 editions use the HW-504 joystick module.
</p>

<table>
<thead>
<tr><th>Joystick Connection</th><th>ESP32 Pin</th></tr>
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
  GPIO 34 and GPIO 35 are used for the analog joystick axes.
  GPIO 27 reads the joystick button.
</p>

<h3>ESP32 Analog Input</h3>

<p>
  The ESP32 analog-to-digital converter normally provides
  12-bit readings, ranging from 0 to 4095.
</p>

<p>
  Joystick thresholds therefore need to be calibrated for the ESP32
  rather than directly reusing the older Mega's 10-bit thresholds.
</p>

<h3>Legacy Mega Joystick Architecture</h3>

<table>
<thead>
<tr><th>Joystick Connection</th><th>Arduino Mega 2560 Pin</th></tr>
</thead>
<tbody>
<tr><td>GND</td><td>GND</td></tr>
<tr><td>+5V</td><td>5V</td></tr>
<tr><td>VRX</td><td>A0</td></tr>
<tr><td>VRY</td><td>A1</td></tr>
<tr><td>SW</td><td>Digital Pin 2</td></tr>
</tbody>
</table>

<p>
  The legacy Mega version uses its 10-bit analog input range,
  from 0 to 1023.
</p>

<hr>

<h2>💻 5. Software Architecture</h2>

<p>
  JDAKE is written in Arduino C++ and uses libraries to handle
  hardware communication, display rendering and persistent storage.
</p>

<h3>Common Software Components</h3>

<ul>
  <li><strong>Arduino Core:</strong> GPIO, analog input, timing and program execution.</li>
  <li><strong>EEPROM:</strong> Non-volatile save-data compatibility.</li>
  <li><strong>Adafruit GFX:</strong> Text, shapes and graphics drawing functions.</li>
</ul>

<h3>OLED-Specific Components</h3>

<ul>
  <li><strong>Wire:</strong> I²C communication with the OLED display.</li>
  <li><strong>Adafruit SSD1306:</strong> SSD1306 OLED display control.</li>
</ul>

<p>OLED I²C initialization:</p>

<pre><code>Wire.begin(23, 21); // SDA, SCL</code></pre>

<h3>TFT-Specific Components</h3>

<ul>
  <li><strong>SPI:</strong> Communication with the ST7789 display.</li>
  <li><strong>Adafruit ST7789:</strong> TFT display control.</li>
  <li><strong>Adafruit GFX:</strong> Colour graphics and text rendering.</li>
</ul>

<p>
  The TFT renderer uses display-specific drawing operations to
  present the game in landscape orientation.
</p>

<h3>Storage Architecture</h3>

<p>
  The ESP32 editions use an EEPROM-compatible storage layer.
  Its initialization and commit operations are handled for ESP32's
  emulated EEPROM storage.
</p>

<p>
  The legacy Arduino Mega edition uses the Mega's built-in EEPROM.
</p>

<p>
  Both platforms maintain local save data, but their storage
  implementations and layouts are not automatically interchangeable.
</p>

<hr>

<h2>🌿 6. Development Branch Architecture</h2>

<p>
  JDAKE maintains separate development paths for its two
  ESP32 display editions.
</p>

<ul>
  <li><strong>oled-edition:</strong> ESP32 OLED development branch.</li>
  <li><strong>tft-edition:</strong> ESP32 TFT development branch.</li>
</ul>

<p>
  Display-specific code, wiring definitions, graphics rendering
  and interface changes are maintained independently.
</p>

<p>
  Shared gameplay and progression improvements can be adapted
  between editions after checking compatibility.
</p>

<p>
  This separation prevents changes to one display implementation
  from unintentionally breaking the other edition.
</p>

<hr>

<h2>🎮 7. Game State and Menu System</h2>

<p>
  The game uses a state-based structure to manage menus and gameplay.
  A state determines which screen is displayed and which controls
  or actions are active.
</p>

<p>Examples of game states and menu areas include:</p>

<ul>
  <li><strong>START:</strong> Main menu and entry point.</li>
  <li><strong>MODE_SELECT:</strong> Game mode selection.</li>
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
  <li><strong>SECRET_MENU:</strong> Secret challenges and related content.</li>
</ul>

<p>
  Although the interface differs between OLED and TFT, the
  underlying gameplay states and progression concepts are
  maintained across the editions.
</p>

<hr>

<h2>🐍 8. Snake Movement and Collision System</h2>

<p>
  The snake moves around the game board according to joystick
  direction inputs. The movement system updates the head position
  and manages the body segments as the snake grows.
</p>

<p>
  Collision detection checks relevant board boundaries, the
  snake's own body and active world obstacles. Food collection
  and other object interactions use their own collision checks.
</p>

<p>
  Both display editions use the same fundamental Snake gameplay
  concept while rendering their graphics differently.
</p>

<hr>

<h2>🍎 9. Food Generation and Scoring</h2>

<p>JDAKE uses three food types during eligible non-Ranked gameplay:</p>

<ul>
  <li><strong>Standard Apple:</strong> Worth 1 point.</li>
  <li><strong>5-Point Apple:</strong> Uses a plus-mark appearance and is worth 5 points.</li>
  <li><strong>Premium Apple:</strong> Uses a star appearance and is worth 10 points.</li>
</ul>

<p>
  Food is generated on the game board and collecting it updates
  the run score and relevant progression counters.
</p>

<h3>OLED Food Rendering</h3>

<p>
  The monochrome OLED distinguishes food types through their
  visual shapes and symbols.
</p>

<h3>TFT Food Rendering</h3>

<p>
  The colour TFT Edition adds colour-coded food identification,
  making Standard, Mid and Premium food easier to distinguish
  during gameplay.
</p>

<h3>Ranked Food Restrictions</h3>

<p>
  Champion Tournament uses fixed scoring rules. Only the standard
  1-point apple can spawn in Ranked. The 5-point and 10-point apples
  are disabled, and power-ups do not spawn in Ranked matches.
  Each Tournament round requires 10 points to clear.
</p>

<hr>

<h2>⚡ 10. Power-Up System</h2>

<p>JDAKE includes three main gameplay power-ups:</p>

<ul>
  <li><strong>Shield:</strong> Provides temporary protection.</li>
  <li><strong>Slow Motion:</strong> Temporarily slows gameplay.</li>
  <li><strong>Double Points:</strong> Doubles points earned from food while active.</li>
</ul>

<p>
  Power-up effects last approximately <strong>8 seconds</strong>
  after collection.
</p>

<p>
  Power-ups are available during eligible regular gameplay and
  are disabled in Champion Tournament to keep Ranked rounds consistent.
</p>

<h3>TFT Power-Up Visuals</h3>

<ul>
  <li><strong>Shield:</strong> Cyan visual indicator and protective barrier around the snake's head.</li>
  <li><strong>Slow Motion:</strong> Yellow visual indicator without a head barrier.</li>
  <li><strong>Double Points:</strong> Magenta visual indicator without a head barrier.</li>
</ul>

<p>
  Only the Shield power-up activates the protective barrier.
  The barrier disappears when Shield expires.
</p>

<hr>

<h2>🔥 11. Combo and Difficulty Systems</h2>

<p>
  Collecting food in succession builds combos. Higher combo tiers
  improve opportunities to receive valuable food and power-ups,
  making continued successful play more rewarding.
</p>

<p>JDAKE includes four difficulty settings:</p>

<ul>
  <li><strong>Easy:</strong> A relaxed experience for beginners.</li>
  <li><strong>Normal:</strong> A balanced challenge.</li>
  <li><strong>Hard:</strong> Faster gameplay for experienced players.</li>
  <li><strong>Extreme:</strong> The toughest difficulty.</li>
</ul>

<p>
  Each difficulty uses its own gameplay speed settings and contributes
  to progression challenges and records.
</p>

<hr>

<h2>🌍 12. World Mode System</h2>

<p>
  World Mode is a progression-focused game mode where the player
  selects one of four themed worlds and works toward defeating
  that world's boss.
</p>

<h3>World Selection and Unlock Requirements</h3>

<table>
<thead>
<tr><th>World</th><th>Initial Unlock Requirement</th></tr>
</thead>
<tbody>
<tr><td>Jungle Ruins</td><td>Available from the start</td></tr>
<tr><td>Desert</td><td>Collect 100 lifetime foods</td></tr>
<tr><td>Neon City</td><td>Clear Normal difficulty</td></tr>
<tr><td>Space</td><td>Clear Hard difficulty</td></tr>
</tbody>
</table>

<h3>World Environments and Hazards</h3>

<ul>
  <li>Each world uses a different themed border and a distinct arrangement of four fixed obstacles.</li>
  <li>World obstacles are collision hazards and must be avoided.</li>
  <li>Space includes a meteor shower event. A warning appears before a meteor falls and creates an impact hazard.</li>
  <li>World-specific obstacles and meteor events are not part of Endless Mode or the standalone Boss Rush arena.</li>
</ul>

<h3>World Visual Architecture</h3>

<p>
  The TFT Edition provides distinct colour environments for
  the four worlds:
</p>

<ul>
  <li><strong>Jungle Ruins:</strong> Green-themed environment.</li>
  <li><strong>Desert:</strong> Orange-themed environment.</li>
  <li><strong>Neon City:</strong> Cyan and neon-inspired environment.</li>
  <li><strong>Space:</strong> Purple-themed environment.</li>
</ul>

<h3>World Boss Encounter</h3>

<ul>
  <li>The world boss encounter begins when the run reaches <strong>Level 5</strong>.</li>
  <li>The boss starts with <strong>8 HP</strong> and uses a timed horizontal attack with a warning phase.</li>
  <li>Collecting food while the boss is active reduces its remaining HP.</li>
  <li>Defeating the boss clears the selected world, saves its completion progress and awards <strong>20 Player XP</strong>.</li>
  <li>Completing all four worlds unlocks the <strong>World Master</strong> snake skin and makes Boss Rush available.</li>
</ul>

<hr>

<h2>♾️ 13. Endless Mode System</h2>

<p>
  Endless Mode is a score-focused survival mode. The player keeps
  playing for as long as possible and tries to set a new high score.
</p>

<h3>Endless Gameplay</h3>

<ul>
  <li>Endless Mode uses the currently selected difficulty setting.</li>
  <li>There is no fixed round target or world boss to defeat.</li>
  <li>Regular food types, combo scoring, level-up bonuses and gameplay power-ups remain available.</li>
  <li>The snake's movement speed increases as the score rises, down to the selected difficulty's minimum movement interval.</li>
  <li>The in-run level continues increasing, with an Endless Mode level cap of 9,999.</li>
</ul>

<h3>Endless Records and Challenge Progress</h3>

<ul>
  <li>Endless high scores are tracked separately for each difficulty.</li>
  <li>A new best score is saved using the platform's local storage system.</li>
  <li>Reaching <strong>150 points</strong> completes the score requirement for the <strong>Endless Survivor</strong> Secret Quest.</li>
  <li>Eligible Endless gameplay can earn Player XP. Practice runs do not award XP.</li>
</ul>

<hr>

<h2>🏆 14. Champion Tournament – Ranked System</h2>

<p>
  Champion Tournament is JDAKE's offline, single-player Ranked mode.
  It does not use online matchmaking or multiplayer opponents.
  Progression is measured using <strong>JDAKE Ranking Points (JRP)</strong>.
</p>

<h3>Rank Progression</h3>

<p>
  The Tournament contains 20 ranks, beginning at Bronze I and progressing
  through Bronze, Silver, Gold, Platinum, Diamond and Iron divisions,
  followed by Nemesis and the highest rank, <strong>ARCHNEMESIS</strong>.
  Archnemesis requires <strong>4,000 JRP</strong>.
</p>

<h3>Round and JRP Rules</h3>

<ul>
  <li>Each Tournament round requires 10 points to clear.</li>
  <li>A successfully cleared round awards +10 JRP.</li>
  <li>There are 10 rounds in each cycle; after Round 10, the counter returns to Round 1.</li>
  <li>JRP carries forward when a player ranks up.</li>
  <li>Failing a round returns the player to Round 1 and may deduct JRP according to the current rank.</li>
  <li>JRP cannot fall below zero, and rank is recalculated after applicable penalties.</li>
</ul>

<h3>Rank Icons and Promotion Animations</h3>

<p>
  Rank icons visually identify the player's current Tournament rank.
  They are used in Ranked displays and Ranked Statistics.
  Promotions trigger rank-up animations, with a separate special
  animation for ARCHNEMESIS.
</p>

<h3>JRP Shield</h3>

<p>
  The JRP Shield is a Ranked protection system and is separate from
  the regular gameplay Shield power-up.
</p>

<ul>
  <li>It can block one JRP deduction caused by a failed Tournament round.</li>
  <li>It is available below <strong>Gold I</strong>.</li>
  <li>Only one charge can be stored at a time.</li>
  <li>After use, it recharges after 2 hours of powered-on time.</li>
  <li>It does not protect against Elo Decay.</li>
</ul>

<h3>Elo Decay</h3>

<ul>
  <li>Elo Decay applies at <strong>Gold I and above</strong>.</li>
  <li>After every 2 hours of Ranked inactivity, 100 JRP is deducted.</li>
  <li>A warning appears 15 minutes before the next deduction.</li>
  <li>Playing a Ranked round resets the inactivity timer.</li>
  <li>JRP cannot fall below zero.</li>
  <li>The timer counts powered-on time; time while the board is switched off is not counted.</li>
</ul>

<h3>Season 2 Ranked Progression</h3>

<p>
  V1.3 SZN-2 introduces a new seasonal progression cycle.
</p>

<ul>
  <li>At the beginning of Season 2, eligible ranks reset to <strong>Bronze I</strong>.</li>
  <li>The reset is performed only once per account.</li>
  <li>Season 1 ARCHNEMESIS eligibility is recorded before the reset.</li>
  <li>Players who reached ARCHNEMESIS in Season 1 qualify for the special <strong>SEASON 1 ARCHNEMESIS</strong> title.</li>
  <li>Permanent Player Titles are retained through season resets.</li>
</ul>

<p>
  Players who reach ARCHNEMESIS in Season 2 are planned to receive
  the special <strong>SZN-2 ARCHNEMESIS</strong> title in V1.6 SZN-3.
</p>

<hr>

<h2>👑 15. Boss Rush System</h2>

<p>
  Boss Rush unlocks after defeating all four world bosses.
  It focuses on consecutive boss battles rather than replaying
  normal world exploration.
</p>

<ul>
  <li>The player fights the Jungle, Desert, Neon City and Space bosses in sequence.</li>
  <li>After a boss is defeated, the next boss battle starts directly.</li>
  <li>Each boss battle begins with a fresh set of 3 lives.</li>
  <li>If all 3 lives are lost during any boss battle, the entire attempt resets to the Jungle Boss.</li>
  <li>Defeating all four bosses completes Boss Rush.</li>
</ul>

<h3>Boss Rush Completion Reward</h3>

<p>
  Completing Boss Rush unlocks the exclusive <strong>Rush Crown</strong>
  accessory and awards a one-time <strong>100 Player XP</strong> bonus
  per account.
</p>

<hr>

<h2>⭐ 16. Player XP and Level Progression</h2>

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
<tr><td>Complete Boss Rush for the first time</td><td>+100 bonus XP</td></tr>
</tbody>
</table>

<p>
  Practice runs do not award XP. The Boss Rush completion bonus
  is awarded only once per account.
</p>

<p>
  XP required for the next Player Level starts at 100 XP and increases
  by 50 XP for each subsequent level.
</p>

<p>
  Reaching <strong>Player Level 10</strong> unlocks the exclusive
  <strong>Golden Snake</strong> skin.
</p>

<hr>

<h2>🏅 17. Achievements, Medals and Cosmetic Rewards</h2>

<p>JDAKE includes nine achievements:</p>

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

<p>
  Survival medals, Daily Tasks and Secret Quests provide additional
  objectives and cosmetic rewards.
</p>

<h3>Snake Garage</h3>

<p>The Snake Garage allows players to unlock and equip snake styles:</p>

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

<h3>Accessories</h3>

<ul>
  <li>Crown</li>
  <li>Horns</li>
  <li>Helmet</li>
  <li>Antenna</li>
  <li>Halo</li>
  <li>Rush Crown</li>
</ul>

<hr>

<h2>👑 18. Player Titles System</h2>

<p>
  Player Titles are account-specific rewards introduced in V1.3 SZN-2.
  They are automatically unlocked when their requirements are met.
</p>

<p>
  Unlocking a new title does not automatically replace the currently
  equipped title. Players can manually equip and unequip titles
  through the title collection under Account Settings.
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
  The future SZN-2 ARCHNEMESIS title is reserved for V1.6 SZN-3.
</p>

<hr>

<h2>📅 19. Daily Tasks and Secret Quests</h2>

<p>
  Daily Tasks provide three objectives during a daily challenge cycle.
  Completing the tasks can award temporary cosmetic rewards.
</p>

<p>
  The Daily Tasks screen shows task progress and the remaining time
  until the next reset.
</p>

<p>
  Secret Quests provide additional objectives beyond regular achievements.
  Completing special challenges can unlock rewards such as the
  Phantom snake skin and cosmetic accessories.
</p>

<hr>

<h2>🔐 20. Account System</h2>

<p>
  JDAKE includes a local account system supporting up to
  <strong>6 player accounts</strong> on the device.
</p>

<ul>
  <li>Players can sign up for a new local account or log in to an existing account.</li>
  <li>Players can change their display name in Account Settings.</li>
  <li>Players can change their password in Account Settings.</li>
  <li>Each account maintains its own supported game progression and customization data.</li>
  <li>Player Titles are stored as account-specific unlocks.</li>
</ul>

<p>
  Accounts are stored locally. This is a local profile system,
  not an online account service or cloud synchronization system.
</p>

<hr>

<h2>📊 21. Statistics System</h2>

<p>
  The Statistics menu provides a view of gameplay records and progression.
</p>

<p>Tracked gameplay statistics include:</p>

<ul>
  <li>Lifetime foods collected</li>
  <li>Lifetime power-ups collected</li>
  <li>Total games played</li>
  <li>Best combo</li>
</ul>

<p>
  Ranked Statistics shows the current rank and icon, current JRP,
  Tournament round, progress toward the next rank, and relevant
  JRP Shield or Elo Decay status.
</p>

<hr>

<h2>💾 22. Save System Architecture</h2>

<h3>ESP32 Editions</h3>

<p>
  Both ESP32 editions use EEPROM-compatible non-volatile storage
  to preserve supported game data.
</p>

<p>
  ESP32 EEPROM emulation requires initialization and commit
  operations so that modified data is written to flash storage.
</p>

<h3>Legacy Arduino Mega Edition</h3>

<p>
  Earlier Mega versions use the Arduino Mega 2560's built-in EEPROM.
</p>

<h3>Supported Save Data</h3>

<ul>
  <li>Local account information and player progression.</li>
  <li>High scores and lifetime statistics.</li>
  <li>Achievement progress and difficulty clears.</li>
  <li>World and Secret Quest progression.</li>
  <li>Daily challenge progress.</li>
  <li>Selected snake styles, accessories and cosmetic unlocks.</li>
  <li>Player XP and Player Level.</li>
  <li>Player Titles and title selection.</li>
  <li>Champion Tournament rank, round and JRP.</li>
  <li>Ranked protection and supported seasonal progression data.</li>
  <li>Boss Rush completion reward status.</li>
  <li>OLED theme and supported display settings.</li>
</ul>

<p>
  Save data is stored locally on the board. It is not automatically
  synchronized to the cloud or transferred between hardware platforms
  and different editions.
</p>

<hr>

<h2>⚙️ 23. Performance and Optimization</h2>

<p>
  Since JDAKE runs on a microcontroller, efficient memory management,
  input processing and display updates are important.
</p>

<h3>ESP32 Optimization</h3>

<ul>
  <li>Manage display buffers and graphics memory carefully.</li>
  <li>Use efficient SPI communication for TFT rendering.</li>
  <li>Keep joystick input processing responsive.</li>
  <li>Avoid unnecessary EEPROM writes.</li>
  <li>Reuse gameplay and progression systems where practical.</li>
  <li>Keep each display edition's rendering system separate.</li>
</ul>

<h3>Legacy Mega Optimization</h3>

<p>
  The Arduino Mega 2560 has considerably less SRAM than the ESP32.
  Its older game versions require careful memory management.
</p>

<ul>
  <li>Keep global variables and arrays within available SRAM.</li>
  <li>Avoid unnecessary memory allocation.</li>
  <li>Keep OLED display updates efficient.</li>
  <li>Use EEPROM carefully to preserve stored progress.</li>
</ul>

<hr>

<h2>🚀 24. Development Philosophy</h2>

<p>
  JDAKE aims to turn the classic Snake game into a feature-rich arcade
  experience while remaining playable on compact hardware.
</p>

<p>
  The project has evolved from the original Arduino Mega 2560 platform
  to the ESP32, with two separate display implementations.
</p>

<p>
  The OLED Edition preserves the classic monochrome interface,
  while the TFT Edition introduces full-colour graphics and
  additional visual possibilities.
</p>

<p>
  Both editions continue to share the same overall JDAKE identity
  and progression concepts.
</p>

<hr>

<h2>🧾 25. Version Development</h2>

<h3>V1.1 ULTRA</h3>

<ul>
  <li>Major game feature collection.</li>
  <li>Multiple worlds and difficulty settings.</li>
  <li>Daily challenges and rewards.</li>
  <li>Up to six local accounts.</li>
  <li>Achievements, medals and secret quests.</li>
  <li>Snake customization.</li>
  <li>EEPROM save system improvements.</li>
</ul>

<h3>V1.2 ULTRA</h3>

<ul>
  <li>Ranked system improvements.</li>
  <li>New Boss Rush mode.</li>
  <li>OLED UI customization.</li>
  <li>Additional gameplay refinements and fixes.</li>
</ul>

<h3>V1.3 SZN-2 – December 6, 2026</h3>

<ul>
  <li>ESP32 platform support.</li>
  <li>Separate ESP32 OLED and TFT editions.</li>
  <li>Champion Tournament Season 2.</li>
  <li>Seasonal progression and legacy rewards.</li>
  <li>Player Titles system.</li>
  <li>ST7789 TFT colour interface.</li>
  <li>Colour-coded food and power-ups.</li>
  <li>World-specific colour environments.</li>
  <li>Shield-specific protective visual effect.</li>
  <li>Display-specific rendering and memory optimizations.</li>
</ul>

<hr>

<h2>❤️ Built with Passion</h2>

<p>
  JDAKE Snake Game is developed by
  <strong>Jaycharan Dheekshadh</strong>.
</p>

<p>
  From the original Arduino Mega hardware to the ESP32 OLED
  and TFT editions, every system contributes to the continuing
  evolution of JDAKE.
</p>

<h3>Play. Progress. Become a Champion.</h3>

<p><strong>One game. Two display editions. Endless challenges. 🐍</strong></p>
