<h1>🧪 JDAKE Snake Game – Behind the Game</h1>

<p>
  Ever wondered how JDAKE Snake Game works behind the scenes?
  This page explores the hardware, software architecture,
  gameplay systems, Ranked progression, Boss Rush, account storage
  and display technologies that power JDAKE V1.2 ULTRA.
</p>

<hr>

<h2>📌 1. Project Overview</h2>

<p>
  JDAKE Snake Game is an Arduino-based Snake game built
  using an Arduino Mega 2560, an SSD1306 OLED display
  and a joystick controller.
</p>

<p>
  The project combines classic Snake gameplay with multiple
  difficulties, Normal, World, Endless, Champion Tournament and Boss Rush modes,
  achievements, themed worlds, boss battles, power-ups, player accounts,
  Ranked progression, cosmetic rewards and local save systems.
</p>

<h2>🔌 2. Hardware Architecture</h2>

<h3>Arduino Mega 2560</h3>
<p>
  The Arduino Mega 2560 acts as the main controller.
  It processes joystick inputs, manages game logic and state
  transitions, handles EEPROM operations and controls the OLED display.
  The Mega is used as the target board for the project.
</p>

<h3>SSD1306 OLED Display</h3>
<ul>
  <li>Resolution: 128 × 64 pixels</li>
  <li>Communication: I2C</li>
  <li>I2C address: 0x3C</li>
  <li>OLED supply: 3.3V</li>
  <li>SCL: Arduino Mega pin 21</li>
  <li>SDA: Arduino Mega pin 20</li>
  <li>Library: Adafruit SSD1306</li>
  <li>Graphics support: Adafruit GFX</li>
</ul>

<h3>Joystick Module</h3>
<table>
  <thead>
    <tr><th>Joystick Connection</th><th>Arduino Mega Pin</th></tr>
  </thead>
  <tbody>
    <tr><td>GND</td><td>GND</td></tr>
    <tr><td>+5V</td><td>5V</td></tr>
    <tr><td>VRX</td><td>A0</td></tr>
    <tr><td>VRY</td><td>A1</td></tr>
    <tr><td>SW</td><td>D2</td></tr>
  </tbody>
</table>

<p>
  The analog joystick axes are read through A0 and A1, while
  the joystick switch is read through digital pin 2.
</p>

<h2>💻 3. Software Architecture</h2>

<p>
  JDAKE is written in Arduino C++ and uses libraries to handle
  hardware communication, display rendering and persistent storage.
</p>

<ul>
  <li><strong>Wire:</strong> I2C communication with the OLED display.</li>
  <li><strong>EEPROM:</strong> Local persistent data storage.</li>
  <li><strong>Adafruit GFX:</strong> Text, shapes and graphics drawing functions.</li>
  <li><strong>Adafruit SSD1306:</strong> SSD1306 OLED display control.</li>
  <li><strong>Arduino Core:</strong> GPIO, analog input, timing and program execution.</li>
</ul>

<p>
  The sketch organises gameplay into functions and state-based screens.
  This allows menus, active gameplay, results and progression systems
  to be handled as separate parts of the program.
</p>

<h2>🎮 4. Game State and Menu System</h2>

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

<h2>🐍 5. Snake Movement and Collision System</h2>

<p>
  The snake moves around the game board according to joystick direction
  inputs. The movement system updates the head position and manages
  the body segments as the snake grows.
</p>

<p>
  Collision detection checks relevant board boundaries, the snake's
  own body and active world obstacles. Food collection and other
  object interactions use their own collision checks.
</p>

<h2>🍎 6. Food Generation and Scoring</h2>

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

<h3>Ranked Food Restrictions</h3>
<p>
  Champion Tournament uses fixed scoring rules. Only the standard
  1-point apple can spawn in Ranked. The 5-point and 10-point apples
  are disabled, and power-ups do not spawn in Ranked matches.
  Each Tournament round requires 10 points to clear.
</p>

<h2>⚡ 7. Power-Up System</h2>

<p>JDAKE includes three main gameplay power-ups:</p>
<ul>
  <li><strong>Shield:</strong> Provides temporary protection.</li>
  <li><strong>Slow Motion:</strong> Temporarily slows gameplay.</li>
  <li><strong>Double Points:</strong> Doubles points earned from food while active.</li>
</ul>

<p>
  Power-up effects last approximately <strong>8 seconds</strong> after collection.
  Power-ups are part of eligible regular gameplay and are disabled in
  Champion Tournament to keep Ranked rounds consistent.
</p>

<h2>🔥 8. Combo and Difficulty Systems</h2>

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

<h2>🌍 9. World Mode System</h2>

<p>
  World Mode is a progression-focused game mode where the player selects
  one of four themed worlds and works toward defeating that world's boss.
  Each world has its own visual environment and obstacle layout.
</p>

<h3>World Selection and Unlock Requirements</h3>
<p>
  Worlds are selected from the World menu. The initial unlock requirements
  are shown below; a world that has already been cleared remains available
  for replay.
</p>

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
  <li>World obstacles are collision hazards and must be avoided while steering the snake.</li>
  <li>Space includes a meteor shower event. A warning appears before a meteor falls and creates an impact hazard.</li>
  <li>The selected world's environment is used during World Mode; these world obstacles and meteor events are not part of Endless Mode or the standalone Boss Rush arena.</li>
</ul>

<h3>World Boss Encounter</h3>
<ul>
  <li>The world boss encounter begins when the run reaches <strong>Level 5</strong>.</li>
  <li>The boss starts with <strong>8 HP</strong> and uses a timed horizontal attack that has a warning phase before it strikes.</li>
  <li>Collecting food while the boss is active reduces its remaining HP.</li>
  <li>Defeating the boss clears the selected world, saves its completion progress and awards <strong>20 Player XP</strong>.</li>
  <li>Completing all four worlds unlocks the <strong>World Master</strong> snake skin and makes Boss Rush available.</li>
</ul>

<h2>♾️ 10. Endless Mode System</h2>

<p>
  Endless Mode is a score-focused survival mode. Instead of progressing
  through a selected world or a set of Tournament rounds, the player keeps
  playing for as long as possible and tries to set a new high score.
</p>

<h3>Endless Gameplay</h3>
<ul>
  <li>Endless Mode uses the currently selected difficulty setting.</li>
  <li>There is no fixed round target or world boss to defeat. The run continues until a gameplay collision ends it.</li>
  <li>Regular food types, combo scoring, level-up bonuses and gameplay power-ups remain available.</li>
  <li>The snake's movement speed increases as the score rises, down to the selected difficulty's minimum movement interval.</li>
  <li>The in-run level continues increasing as food is collected, with an Endless Mode level cap of 9,999.</li>
</ul>

<h3>Endless Records and Challenge Progress</h3>
<ul>
  <li>Endless high scores are tracked separately for each difficulty.</li>
  <li>A new best score is saved to the Arduino Mega 2560 EEPROM and the result screen announces an Endless record.</li>
  <li>Reaching <strong>150 points</strong> completes the score requirement for the <strong>Endless Survivor</strong> Secret Quest.</li>
  <li>Eligible Endless gameplay can earn Player XP through food collection, power-up collection and run completion. Practice runs do not award XP.</li>
</ul>

<h2>🏆 11. Champion Tournament – Ranked System</h2>

<p>
  Champion Tournament is JDAKE's offline, single-player Ranked mode.
  It does not use online matchmaking or multiplayer opponents.
  Player progression is measured using <strong>JDAKE Ranking Points (JRP)</strong>.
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
  They are used in Ranked displays and the Ranked Statistics view.
  When a player is promoted, a rank-up animation announces the new rank.
  Reaching <strong>ARCHNEMESIS</strong> triggers a separate special promotion animation.
</p>

<h3>Ranked Statistics</h3>
<p>
  The Ranked Statistics display provides a dedicated summary of
  Tournament progression, including the current rank and icon,
  current JRP, current round and progress toward the next rank.
  Relevant JRP Shield or Elo Decay information is also displayed
  when applicable.
</p>

<h3>JRP Shield</h3>
<p>
  The JRP Shield is a Ranked protection system and is separate from
  the regular gameplay Shield power-up.
</p>
<ul>
  <li>It can block one JRP deduction caused by a failed Tournament round.</li>
  <li>It is available below <strong>Gold I</strong>.</li>
  <li>Only one charge can be stored at a time; charges do not stack.</li>
  <li>After a charge is used, it recharges after 2 hours of powered-on time.</li>
  <li>It does not protect against Elo Decay.</li>
</ul>

<h3>Elo Decay</h3>
<ul>
  <li>Elo Decay applies at <strong>Gold I and above</strong>.</li>
  <li>After every 2 hours of Ranked inactivity, 100 JRP is deducted.</li>
  <li>A warning appears 15 minutes before the next deduction.</li>
  <li>Playing a Ranked round resets the inactivity timer.</li>
  <li>JRP cannot fall below zero.</li>
  <li>The timer counts powered-on time; time while the Arduino is switched off is not counted.</li>
</ul>

<h3>Season Progression</h3>
<p>
  Reaching ARCHNEMESIS is the top-rank milestone. A special reward
  is planned for qualifying Archnemesis players in Season 2.
</p>

<h2>👑 12. Boss Rush System</h2>

<p>
  Boss Rush is an endgame challenge that unlocks after the player has
  defeated the bosses in all four worlds. It focuses on consecutive
  boss battles rather than replaying normal world exploration.
</p>

<ul>
  <li>The player fights the Jungle, Desert, Neon City and Space bosses in sequence.</li>
  <li>After a boss is defeated, the next boss battle starts directly.</li>
  <li>Each boss battle begins with a fresh set of 3 lives.</li>
  <li>If all 3 lives are lost during any boss battle, the entire attempt resets to the Jungle Boss.</li>
  <li>Defeating all four bosses completes the Boss Rush run.</li>
</ul>

<h3>Boss Rush Completion Reward</h3>
<p>
  Completing Boss Rush unlocks the exclusive <strong>Rush Crown</strong>
  accessory and awards a one-time <strong>100 Player XP</strong> bonus
  per account. The Rush Crown remains permanently unlocked for that account.
</p>

<h2>⭐ 13. Player XP and Level Progression</h2>

<p>
  Player XP is a separate progression system from the in-run game level
  and Tournament JRP. Eligible gameplay actions award XP, which contributes
  to the player's overall Player Level.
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
  Practice runs do not award XP. The Boss Rush completion bonus is
  awarded only once per account.
</p>

<p>
  XP required for the next Player Level starts at 100 XP and increases
  by 50 XP for each subsequent level:
</p>
<ul>
  <li>Level 1 to Level 2: 100 XP.</li>
  <li>Level 2 to Level 3: 150 XP.</li>
  <li>Level 3 to Level 4: 200 XP.</li>
  <li>Level 9 to Level 10: 500 XP.</li>
</ul>

<p>
  Reaching <strong>Player Level 10</strong> unlocks the exclusive
  <strong>Golden Snake</strong> skin. Player XP and level progression
  are stored separately for each account.
</p>

<h2>🎨 14. OLED Graphics and Theme Customization</h2>

<p>
  The 128 × 64 SSD1306 OLED displays the game interface, including menus,
  gameplay, animations, scores, status information and result screens.
  The Adafruit GFX library provides drawing functions for text, shapes
  and game graphics.
</p>

<h3>Available OLED Themes</h3>
<ul>
  <li><strong>Classic:</strong> The standard JDAKE interface style.</li>
  <li><strong>Neon:</strong> A sharper, arcade-inspired interface style.</li>
  <li><strong>Minimal:</strong> A simpler, cleaner interface style.</li>
  <li><strong>Retro:</strong> A pixel-inspired interface style.</li>
</ul>

<h3>Display Customization Options</h3>
<ul>
  <li>Preview a theme before saving it.</li>
  <li>Adjust OLED contrast.</li>
  <li>Save and exit to keep changes.</li>
  <li>Cancel to leave without applying unsaved changes.</li>
  <li>Restore the default theme settings.</li>
</ul>

<p>
  The SSD1306 is a monochrome display. Themes change the interface's
  visual presentation through supported graphics and contrast settings;
  they do not turn the OLED into a colour display or change gameplay rules.
</p>

<h2>🏅 15. Achievements, Medals and Cosmetic Rewards</h2>

<p>
  Achievements track milestones such as collecting food, reaching score
  targets, using power-ups, building combos and completing the game.
  JDAKE includes nine achievements:
</p>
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
<p>The Snake Garage is used to browse, unlock and equip snake styles:</p>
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
  <li>Golden Snake — unlock at Player Level 10</li>
</ul>

<h3>Accessories</h3>
<p>Available accessory types include:</p>
<ul>
  <li>Crown</li>
  <li>Horns</li>
  <li>Helmet</li>
  <li>Antenna</li>
  <li>Halo</li>
  <li>Rush Crown — awarded for completing Boss Rush</li>
</ul>

<h2>📅 16. Daily Tasks and Secret Quests</h2>

<p>
  Daily Tasks provide three objectives during a daily challenge cycle.
  Completing the tasks can award temporary cosmetic rewards.
  The Daily Tasks screen shows task progress and the remaining time
  until the next reset.
</p>

<p>
  Secret Quests provide additional objectives beyond the regular
  achievement list. Completing special challenges can unlock rewards
  such as the Phantom snake skin and cosmetic accessories.
</p>

<h2>🔐 17. Account System</h2>

<p>
  JDAKE includes a local account system that supports up to
  <strong>6 player accounts</strong> on the device.
</p>

<ul>
  <li>Players can sign up for a new local account or log in to an existing account.</li>
  <li>Players can change their display name in Account Settings.</li>
  <li>Players can change their password in Account Settings.</li>
  <li>Each account maintains its own supported game progression and customisation data.</li>
</ul>

<p>
  Accounts are stored locally on the Arduino device. This is a local
  profile system, not an online account service or cloud synchronisation system.
</p>

<h2>💾 18. EEPROM Save System</h2>

<p>
  JDAKE uses the Arduino Mega 2560's EEPROM to preserve supported
  player data across restarts and power cycles.
</p>

<p>Saved information includes supported data such as:</p>
<ul>
  <li>Local account information and player progression.</li>
  <li>High scores and lifetime statistics.</li>
  <li>Achievement progress and difficulty clears.</li>
  <li>World and Secret Quest progression.</li>
  <li>Daily Challenge progress.</li>
  <li>Selected snake styles, accessories and cosmetic unlocks.</li>
  <li>Player XP and Player Level.</li>
  <li>Champion Tournament rank, round and JRP progression.</li>
  <li>Boss Rush completion reward status.</li>
  <li>OLED theme and display customization settings.</li>
</ul>

<p>
  Progress is stored locally on the Arduino board. It is not automatically
  synchronised to the cloud or transferred to another board. Account-specific
  data is maintained separately where supported by the save system.
</p>

<h2>📊 19. Statistics System</h2>

<p>
  The Statistics menu provides a view of gameplay records and progression.
  Tracked gameplay statistics include lifetime foods collected, lifetime
  power-ups collected, total games played and best combo.
</p>

<p>
  A dedicated Ranked Statistics display shows the current rank and icon,
  current JRP, current Tournament round, progress toward the next rank,
  and relevant JRP Shield or Elo Decay status when applicable.
</p>

<h2>⚙️ 20. Performance and Optimization</h2>

<p>
  Since JDAKE runs on a microcontroller with limited memory and processing
  resources, efficient code and display updates are important.
</p>
<ul>
  <li>Use non-blocking timing for gameplay events where appropriate.</li>
  <li>Keep joystick input processing responsive.</li>
  <li>Manage OLED display updates efficiently.</li>
  <li>Avoid unnecessary EEPROM writes.</li>
  <li>Keep game data structures within available memory.</li>
  <li>Reuse existing gameplay and progression systems where practical.</li>
</ul>

<h2>🚀 21. Development Philosophy</h2>

<p>
  JDAKE aims to turn the classic Snake game into a feature-rich arcade
  experience while remaining playable on compact Arduino hardware.
  The project combines gameplay, Ranked competition, boss challenges,
  customization, account-based progression and persistent storage
  in one standalone device.
</p>

<hr>

<h2>❤️ Built with Passion</h2>

<p>
  JDAKE Snake Game is developed by
  <strong>Jaycharan Dheekshadh</strong>.
</p>

<p>
  From hardware connections and joystick input to the gameplay engine,
  Ranked systems, OLED interface and EEPROM save architecture,
  every system contributes to the JDAKE experience.
</p>
