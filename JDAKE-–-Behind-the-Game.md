<h1>🧪 JDAKE Snake Game – Behind the Game</h1>

<p>
  Ever wondered how JDAKE Snake Game works behind the scenes?
  This page explores the hardware, software architecture,
  gameplay systems, Enemy AI, Adaptive Boss AI, Wi-Fi Leaderboard,
  Ranked progression, Boss Rush, account storage,
  seasonal progression, world systems and display technologies
  powering <strong>JDAKE V1.4 ULTRA</strong>.
</p>

<p>
  <strong>Current Version: V1.4 ULTRA</strong><br>
  <strong>Version Date: December 10, 2026</strong>
</p>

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
  JDAKE combines classic Snake gameplay with four difficulty levels,
  eleven game modes, five themed worlds, Adaptive Boss AI battles,
  power-ups, an on-demand offline Wi-Fi leaderboard, player accounts,
  Ranked progression, cosmetic rewards and local save systems.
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
  <li>World, Enemy AI and Adaptive Boss AI systems.</li>
  <li>Ranked progression and player accounts.</li>
  <li>Non-volatile save operations with debounced flash commits.</li>
  <li>OLED or TFT display communication.</li>
  <li>On-demand Wi-Fi SoftAP and local HTTP web server hosting.</li>
  <li>Player XP and progression calculations.</li>
  <li>Startup animations and user interfaces.</li>
</ul>

<p>
  The ESP32 provides greater processing power, memory capacity and
  built-in Wi-Fi hardware compared with the legacy Arduino Mega 2560,
  making it suitable for JDAKE's expanded gameplay, colour graphics
  and local web leaderboard.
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
  It is not the target board for the V1.3+ / V1.4 ULTRA ESP32 editions.
</p>

<hr>

<h2>🖥️ 3. Display Architecture</h2>

<p>
  JDAKE V1.4 ULTRA supports two separate display technologies.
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
  <li>Native resolution: 170 × 320 pixels</li>
  <li>Landscape rendering: 320 × 170 pixels</li>
  <li>Communication: SPI</li>
  <li>Display supply: 3.3V</li>
  <li>SPI Clock: ESP32 GPIO 18</li>
  <li>SPI MOSI: ESP32 GPIO 23</li>
  <li>Reset: ESP32 GPIO 25</li>
  <li>Data/Command: ESP32 GPIO 14</li>
  <li>Chip Select: ESP32 GPIO 13</li>
  <li>Backlight: 3.3V</li>
  <li>Graphics: Full-colour RGB565 rendering</li>
  <li>Libraries: Adafruit ST7735/ST7789 and Adafruit GFX</li>
</ul>

<p>
  Game logic draws into a 128 × 64 logical RGB565 canvas (<code>JDAKETFTCanvas</code>)
  that is scaled up to 320 × 170 and streamed row-by-row through a
  <strong>640-byte scanline buffer</strong>. This avoids allocating a full
  108,800-byte physical framebuffer in ESP32 DRAM while preserving colour-coded
  gameplay elements, five world environments, coloured power-up indicators,
  enemy AI colour coding and infection visuals.
</p>

<p>
  The TFT uses SPI communication. Its SCL and SDA labels refer to
  SPI clock and MOSI signals, not I²C signals.
</p>

<h3>Display Edition Separation</h3>

<ul>
  <li><strong>OLED Edition:</strong> SSD1306 driver and OLED rendering functions.</li>
  <li><strong>TFT Edition:</strong> ST7789 driver and <code>JDAKETFTCanvas</code> RGB565 renderer.</li>
</ul>

<p>
  Shared gameplay concepts and progression systems are maintained
  across both editions, while display-specific rendering remains separate.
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
  The ESP32 sketch configures its analog-to-digital converter
  for 12-bit readings.
</p>

<p>
  The resulting reading range is 0–4095, allowing the joystick
  input system to use calibrated thresholds (1400 / 2600) for directional movement.
</p>

<p>Configuration used in the sketch:</p>

<pre><code>analogReadResolution(12);</code></pre>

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
  The legacy Mega version uses a 10-bit analog input range,
  from 0 to 1023.
</p>

<hr>

<h2>💻 5. Software Architecture</h2>

<p>
  JDAKE is written in Arduino C++ and uses libraries to handle
  hardware communication, display rendering, local web hosting
  and persistent storage.
</p>

<h3>Common Software Components</h3>

<ul>
  <li><strong>Arduino Core:</strong> GPIO, analog input, timing and program execution.</li>
  <li><strong>EEPROM (ESP32 Arduino Core):</strong> Non-volatile save-data emulation.</li>
  <li><strong>WiFi &amp; WebServer (ESP32 Arduino Core):</strong> On-demand SoftAP hotspot and local HTML leaderboard server.</li>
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
  <li><strong>JDAKETFTCanvas (Adafruit GFX subclass):</strong> Logical RGB565 canvas and scanline streaming renderer.</li>
</ul>

<p>
  The TFT renderer uses display-specific drawing operations to
  present the game in landscape orientation.
</p>

<h3>Core Gameplay Architecture</h3>

<p>
  The game is divided into functional systems that handle
  different responsibilities.
</p>

<ul>
  <li>Input processing</li>
  <li>Movement and collision detection</li>
  <li>Food generation and scoring</li>
  <li>Power-up generation and effects</li>
  <li>Combo and difficulty management</li>
  <li>World and Adaptive Boss AI management</li>
  <li>Enemy snake AI and wave management</li>
  <li>Special mode timers and visual overlays (Blackout, Infection, Last Seconds, Starvation)</li>
  <li>Ranked progression</li>
  <li>Account and player progression</li>
  <li>On-demand Wi-Fi Leaderboard web server</li>
  <li>Display rendering</li>
  <li>Debounced EEPROM-compatible saving</li>
</ul>

<h3>Storage Architecture</h3>

<p>
  The ESP32 editions use an EEPROM-compatible storage layer.
  Initialization and commit operations are handled by the ESP32
  Arduino core's EEPROM emulation.
</p>

<p>
  The current sketches allocate <strong>3072 bytes</strong>
  for the EEPROM-compatible storage area. Write wrappers
  (<code>jdakeEepromUpdate</code> and <code>jdakeEepromPut</code>)
  track real byte changes and debounce flash commits via
  <code>jdakeCommitEepromIfDue()</code> after a 1-second quiet period
  to reduce flash wear.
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

<h3>Examples of Game States</h3>

<ul>
  <li><strong>START:</strong> Main menu and entry point.</li>
  <li><strong>MODE_SELECT:</strong> Scrollable 11-mode selection screen.</li>
  <li><strong>SECRET_MENU:</strong> Secret menu and challenges.</li>
  <li><strong>PLAYING:</strong> Active Snake gameplay.</li>
  <li><strong>TUTORIAL:</strong> Gameplay instructions.</li>
  <li><strong>PAUSED:</strong> Suspended gameplay.</li>
  <li><strong>GAMEOVER:</strong> Game-over result screen.</li>
  <li><strong>VICTORY:</strong> Victory result screen.</li>
  <li><strong>SETTINGS:</strong> 8-page game, account and display settings.</li>
  <li><strong>DIFFICULTY_MENU:</strong> Difficulty selection.</li>
  <li><strong>ACHIEVEMENTS_MENU:</strong> Achievement progress.</li>
  <li><strong>STATISTICS_MENU:</strong> Gameplay and Ranked statistics.</li>
  <li><strong>SNAKE_STYLE_MENU:</strong> Snake skins and accessories.</li>
  <li><strong>WORLD_MENU:</strong> World selection and progression.</li>
  <li><strong>DAILY_MENU:</strong> Daily tasks.</li>
  <li><strong>MEDALS_MENU:</strong> Medal collection.</li>
  <li><strong>RANKED_RECORD_BOOK:</strong> Seasonal competitive records.</li>
  <li><strong>HARDWARE_DIAGNOSTICS:</strong> Hardware testing menu.</li>
  <li><strong>STARTUP_CUSTOMIZATION:</strong> Custom startup screen selector.</li>
  <li><strong>PLAYER_SHOWCASE:</strong> Player profile overview.</li>
  <li><strong>RUN_RECAP:</strong> Last run's recorded results.</li>
  <li><strong>WIFI_LEADERBOARD:</strong> On-demand local Wi-Fi SoftAP leaderboard screen.</li>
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
  and manages the body segments as the snake grows (or shrinks in
  Starvation Mode).
</p>

<h3>Snake Data Structure</h3>

<ul>
  <li>Separate horizontal and vertical position arrays.</li>
  <li>Maximum snake length: 50 segments.</li>
  <li>Snake segment size: 4 pixels.</li>
  <li>Separate current and next movement directions.</li>
</ul>

<p>
  Collision detection checks the board boundaries, the snake's
  own body, world obstacles, active boss attacks, Space meteor hazards
  and AI enemy snake bodies.
</p>

<p>
  Food collection and power-up interactions use their own
  collision checks.
</p>

<p>
  Both display editions use the same fundamental Snake gameplay
  concept while rendering their graphics differently.
</p>

<hr>

<h2>🍎 9. Food Generation and Scoring</h2>

<p>JDAKE uses three food types during eligible non-Ranked gameplay.</p>

<table>
<thead>
<tr><th>Food Type</th><th>Visual</th><th>TFT Colour</th><th>Points</th></tr>
</thead>
<tbody>
<tr><td>Standard Apple</td><td>Small dot</td><td>Red</td><td>1</td></tr>
<tr><td>Mid Apple</td><td>Plus mark</td><td>Orange</td><td>5</td></tr>
<tr><td>Premium Apple</td><td>Star</td><td>Yellow</td><td>10</td></tr>
</tbody>
</table>

<p>
  Food is generated on the game board. Collecting it increases
  the run score and updates relevant progression counters.
</p>

<h3>Food Generation and Combo Influence</h3>

<p>
  Combo progression affects the probability of receiving valuable
  food and power-ups.
</p>

<p>
  Food collection also contributes to Player XP, daily challenge
  progress, lifetime food statistics, achievement requirements,
  Last Seconds time bonuses and Starvation hunger resets.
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

<p>JDAKE includes three main gameplay power-ups.</p>

<ul>
  <li><strong>Shield:</strong> Provides temporary collision protection.</li>
  <li><strong>Slow Motion:</strong> Temporarily slows gameplay.</li>
  <li><strong>Double Points:</strong> Doubles points earned from food.</li>
</ul>

<h3>Power-Up Timing</h3>

<table>
<thead>
<tr><th>Power-Up Property</th><th>Duration</th></tr>
</thead>
<tbody>
<tr><td>Power-up object on the board</td><td>9 seconds</td></tr>
<tr><td>Collected power-up effect</td><td>8 seconds</td></tr>
</tbody>
</table>

<h3>TFT Power-Up Visuals</h3>

<ul>
  <li><strong>Shield:</strong> Cyan visual indicator and protective barrier around the snake's head.</li>
  <li><strong>Slow Motion:</strong> Yellow visual indicator.</li>
  <li><strong>Double Points:</strong> Magenta visual indicator.</li>
</ul>

<p>
  Only the Shield power-up activates the protective barrier.
  The barrier disappears when Shield expires.
</p>

<p>
  Power-ups are disabled in Champion Tournament to maintain
  consistent Ranked scoring.
</p>

<hr>

<h2>🔥 11. Combo and Difficulty Systems</h2>

<p>
  Collecting food in succession builds combos. Higher combo tiers
  improve opportunities to receive valuable food and power-ups,
  making continued successful play more rewarding.
</p>

<p>
  JDAKE has four difficulty settings:
</p>

<ul>
  <li><strong>Easy:</strong> A relaxed experience for beginners.</li>
  <li><strong>Normal:</strong> A balanced challenge.</li>
  <li><strong>Hard:</strong> Faster gameplay for experienced players.</li>
  <li><strong>Extreme:</strong> The toughest difficulty.</li>
</ul>

<h3>Difficulty Timing Architecture</h3>

<table>
<thead>
<tr><th>Difficulty</th><th>Base Interval</th><th>Minimum Interval</th></tr>
</thead>
<tbody>
<tr><td>Easy</td><td>320 ms</td><td>220 ms</td></tr>
<tr><td>Normal</td><td>250 ms</td><td>130 ms</td></tr>
<tr><td>Hard</td><td>180 ms</td><td>90 ms</td></tr>
<tr><td>Extreme</td><td>150 ms</td><td>90 ms</td></tr>
</tbody>
</table>

<p>
  Movement intervals control how frequently the snake moves.
  Lower intervals result in faster gameplay.
</p>

<hr>

<h2>🌍 12. World Mode System</h2>

<p>
  World Mode is a progression-focused game mode where the player
  selects one of five themed worlds and works toward defeating
  that world's Adaptive Boss AI encounter.
</p>

<h3>World Count</h3>

<p>
  JDAKE V1.4 ULTRA contains five worlds:
</p>

<ol>
  <li>Jungle Ruins</li>
  <li>Desert</li>
  <li>Neon City</li>
  <li>Space</li>
  <li>Abyssal Depths</li>
</ol>

<h3>World Unlock Architecture</h3>

<table>
<thead>
<tr><th>World</th><th>Unlock Requirement</th></tr>
</thead>
<tbody>
<tr><td>Jungle Ruins</td><td>Available by default</td></tr>
<tr><td>Desert</td><td>100 lifetime foods, or previous saved completion</td></tr>
<tr><td>Neon City</td><td>Normal difficulty clear or qualifying saved score</td></tr>
<tr><td>Space</td><td>Hard difficulty clear or qualifying saved score</td></tr>
<tr><td>Abyssal Depths</td><td>Complete the original four worlds</td></tr>
</tbody>
</table>

<h3>World Environment Architecture</h3>

<p>
  Each world has its own obstacle positions and visual treatment.
  The implementation uses four fixed obstacle locations for
  each world, with the obstacle design changing according to
  the selected environment.
</p>

<ul>
  <li><strong>Jungle Ruins:</strong> Ancient jungle-themed structures.</li>
  <li><strong>Desert:</strong> Sand and rocky formations.</li>
  <li><strong>Neon City:</strong> Futuristic geometric obstacles.</li>
  <li><strong>Space:</strong> Cosmic obstacle designs and meteor hazards.</li>
  <li><strong>Abyssal Depths:</strong> Coral formations, bubbles and pressure-vent visuals.</li>
</ul>

<h3>Space Meteor Shower</h3>

<p>
  Space includes a meteor shower system.
  Meteor events use separate warning, falling and impact phases.
</p>

<ul>
  <li>A warning phase precedes a falling meteor.</li>
  <li>The meteor travels through the play area.</li>
  <li>The impact creates a collision hazard.</li>
  <li>The meteor system is paused or reset when its environment is inactive.</li>
</ul>

<h3>World Boss Encounter</h3>

<ul>
  <li>World bosses begin appearing when the World Mode run reaches Level 5.</li>
  <li>The original four world bosses have 8 HP each.</li>
  <li>The Abyssal Leviathan has 20 HP.</li>
  <li>Bosses use V1.4 ULTRA's Adaptive Boss AI to counter player movement habits.</li>
  <li>Collecting food while a boss is active damages its remaining health.</li>
  <li>Defeating a World boss awards 20 Player XP.</li>
  <li>World completion is saved separately for each account.</li>
</ul>

<h3>World Completion Architecture</h3>

<p>
  The five-world completion system uses a five-bit progression mask.
  The first four bits track the original core worlds, while the
  fifth bit tracks Abyssal Depths.
</p>

<p>
  Clearing the first four worlds unlocks Abyssal Depths and Boss Rush.
  Clearing all five worlds unlocks the World Master skin and satisfies
  the all-world completion condition.
</p>

<hr>

<h2>🌊 13. World 5 – Abyssal Depths</h2>

<p>
  Abyssal Depths is the fifth world in the expanded world system.
</p>

<h3>Environmental Architecture</h3>

<ul>
  <li>Underwater-themed visual environment.</li>
  <li>Bubble effects.</li>
  <li>Coral branches.</li>
  <li>Pressure-vent structures.</li>
  <li>Coral and mine-style obstacle visuals.</li>
</ul>

<h3>Abyssal Leviathan</h3>

<p>
  Abyssal Leviathan is the boss of the fifth world and the final
  opponent in the five-stage Boss Rush.
</p>

<ul>
  <li>Boss health: 20 HP.</li>
  <li>Adaptive Boss AI attack patterns.</li>
  <li>Escalating attack phases.</li>
  <li>Distinct underwater-themed encounter.</li>
</ul>

<p>
  The Abyssal Leviathan has more than twice the starting health
  of each of the four original world bosses.
</p>

<hr>

<h2>♾️ 14. Endless Mode System</h2>

<p>
  Endless Mode is a score-focused survival mode. The player keeps
  playing for as long as possible and tries to set a new high score.
</p>

<h3>Endless Gameplay</h3>

<ul>
  <li>Endless Mode uses the currently selected difficulty setting.</li>
  <li>There is no fixed score target or world boss encounter.</li>
  <li>Regular food types, combo scoring, level-up bonuses and gameplay power-ups remain available.</li>
  <li>Movement speed increases as the score rises, down to the selected difficulty's minimum interval.</li>
  <li>The Endless in-run level is capped at 9,999.</li>
</ul>

<h3>Endless Records</h3>

<ul>
  <li>High scores are recorded separately for each difficulty.</li>
  <li>Records are saved using the local storage system.</li>
  <li>Reaching 150 points completes the score requirement for the Endless Survivor Secret Quest.</li>
  <li>Eligible Endless gameplay can earn Player XP.</li>
</ul>

<hr>

<h2>⚡ 15. V1.4 ULTRA Special Modes &amp; Enemy AI Architecture</h2>

<p>
  JDAKE V1.4 ULTRA introduces six dedicated special modes alongside
  a lightweight enemy snake AI engine and a shared pause-safe
  special-mode clock (<code>specialModeClockLastTickMs</code>).
</p>

<h3>Enemy Snake AI Engine (Rival Snake &amp; Enemy Wave)</h3>

<ul>
  <li>Supports up to <strong>3 simultaneous AI snakes</strong> (<code>MAX_ENEMY_SNAKES = 3</code>), each up to 14 segments long.</li>
  <li><strong>Safe Spawning:</strong> Enemy spawn routines check arena bounds, world obstacles, player segments and other enemy segments before placing a new snake.</li>
  <li><strong>Three AI Archetypes:</strong>
    <ul>
      <li><strong>Scout:</strong> Targets the active food with slight route randomness (green on TFT; yellow in Rival Snake).</li>
      <li><strong>Hunter:</strong> Directly pursues the player's head position (red on TFT).</li>
      <li><strong>Blocker:</strong> Targets two cells ahead of the player's trajectory to pressure routes without hard-locking movement (blue outlined segments on TFT).</li>
    </ul>
  </li>
  <li><strong>Fair Pacing:</strong> AI movement intervals remain slower than the player's current interval (with slight speed scaling from Wave 7 onward), and enemies are eliminated immediately upon hitting walls, obstacles, the player's body or another enemy.</li>
  <li><strong>Rival Snake Win/Loss Rules:</strong> One AI rival competes for food; first to <strong>50 points</strong> wins, or the player wins immediately if the rival crashes.</li>
  <li><strong>Enemy Wave Progression:</strong> 10 waves scaling from 1 enemy (Waves 1–2) to 2 enemies (Waves 3–5) and 3 enemies (Waves 6–10) with increasingly aggressive archetypes.</li>
</ul>

<h3>Blackout Mode Architecture</h3>

<ul>
  <li>Renders the normal gameplay frame first, then applies a post-pass circular visibility mask (<code>drawBlackoutMask()</code>) centred on the snake's head with an <strong>18-pixel radius</strong>.</li>
  <li>Pixels outside the visibility circle below the 10-pixel HUD strip are cleared in 2 × 2 blocks so the HUD remains readable while the arena stays dark.</li>
</ul>

<h3>Timed Survival Modes (Infection, Last Seconds &amp; Starvation)</h3>

<p>
  All three timed special modes advance via unsigned <code>millis()</code>
  deltas only while <code>state == PLAYING</code>, ensuring timers pause
  cleanly whenever the player enters the pause menu.
</p>

<table>
<thead>
<tr><th>Mode</th><th>Core Rule</th><th>Technical Parameters</th></tr>
</thead>
<tbody>
<tr><td>Infection Mode</td><td>Eat 8 foods before infection reaches the head</td><td>60,000 ms spread duration; infected tail segments scale proportionally (highlighted in magenta on TFT)</td></tr>
<tr><td>Last Seconds</td><td>Beat the countdown clock by collecting food</td><td>30,000 ms start, +2,000 ms per food, capped at 45,000 ms</td></tr>
<tr><td>Starvation Mode</td><td>Eat before your snake shrinks to zero segments</td><td>Starts at 6 segments; loses 1 tail segment every 4,000 ms without eating</td></tr>
</tbody>
</table>

<hr>

<h2>🧠 16. Adaptive Boss AI Architecture</h2>

<p>
  In V1.4 ULTRA, both World Mode and Boss Rush bosses use an
  <strong>Adaptive Boss AI</strong> system that observes the player's
  recent steering habits instead of relying purely on fixed attack cycles.
</p>

<ul>
  <li><strong>Movement Ring Buffer:</strong> <code>recordBossPlayerMovement()</code> logs each movement step into an 8-entry circular buffer (<code>bossDirectionHistory[8]</code>) and counts consecutive moves in the same direction (<code>bossSameDirectionRun</code>).</li>
  <li><strong>Counter-Attack Selection:</strong> Once at least 4 moves are recorded, <code>chooseAdaptiveBossAttack()</code> evaluates player tendencies:
    <ul>
      <li>Holding a single direction for 4+ consecutive steps triggers a <strong>predicted targeted burst</strong> two cells ahead of the player.</li>
      <li>A strong horizontal travel bias triggers a <strong>vertical beam</strong> aligned with the player's X coordinate.</li>
      <li>A strong vertical travel bias triggers a <strong>horizontal beam</strong> aligned with the player's Y coordinate.</li>
    </ul>
  </li>
  <li><strong>Escalating Phases:</strong> Warning windows and cooldowns continue to tighten as boss HP drops below two-thirds and one-third health.</li>
</ul>

<hr>

<h2>📶 17. Wi-Fi Local Account Leaderboard Architecture</h2>

<p>
  JDAKE V1.4 ULTRA adds an on-demand offline web leaderboard powered
  by the ESP32's built-in Wi-Fi radio and <code>WebServer</code> library.
</p>

<ul>
  <li><strong>Zero-Internet SoftAP Mode:</strong> Opening <strong>Settings → WiFi Leaderboard</strong> switches Wi-Fi to <code>WIFI_AP</code>, starts an access point named <code>JDAKE-ARCADE</code> and launches an HTTP server on port 80 at <code>http://192.168.4.1</code>.</li>
  <li><strong>Dynamic EEPROM Aggregation:</strong> On each HTTP request, <code>loadAllLeaderboardEntries()</code> scans all 6 local account slots directly from EEPROM—reading display names, Champion Tournament rank/round/JRP and all four difficulty high scores.</li>
  <li><strong>Sorted HTML Tables:</strong> The ESP32 generates a mobile-friendly dark-themed HTML page sorting all local accounts by Champion Tournament JRP as well as Best Easy, Normal, Hard and Extreme scores.</li>
  <li><strong>Clean Radio Shutdown:</strong> Pressing the joystick button calls <code>stopWifiLeaderboard()</code>, stopping the web server, disconnecting the SoftAP and setting <code>WiFi.mode(WIFI_OFF)</code> so normal gameplay runs with zero Wi-Fi overhead.</li>
</ul>

<hr>

<h2>🏆 18. Champion Tournament – Ranked System</h2>

<p>
  Champion Tournament is JDAKE's offline, single-player Ranked mode.
  It does not use online matchmaking or multiplayer opponents.
  Progression is measured using <strong>JDAKE Ranked Points (JRP)</strong>.
</p>

<h3>Rank Progression Architecture</h3>

<p>
  The Tournament contains 20 ranks. Their thresholds are stored
  separately from the Tournament round counter.
</p>

<table>
<thead>
<tr><th>Rank</th><th>Minimum JRP</th></tr>
</thead>
<tbody>
<tr><td>Bronze I</td><td>0</td></tr>
<tr><td>Bronze II</td><td>200</td></tr>
<tr><td>Bronze III</td><td>400</td></tr>
<tr><td>Silver I</td><td>600</td></tr>
<tr><td>Silver II</td><td>800</td></tr>
<tr><td>Silver III</td><td>1,000</td></tr>
<tr><td>Gold I</td><td>1,200</td></tr>
<tr><td>Gold II</td><td>1,400</td></tr>
<tr><td>Gold III</td><td>1,600</td></tr>
<tr><td>Platinum I</td><td>1,800</td></tr>
<tr><td>Platinum II</td><td>2,000</td></tr>
<tr><td>Platinum III</td><td>2,200</td></tr>
<tr><td>Diamond I</td><td>2,400</td></tr>
<tr><td>Diamond II</td><td>2,600</td></tr>
<tr><td>Diamond III</td><td>2,800</td></tr>
<tr><td>Iron I</td><td>3,000</td></tr>
<tr><td>Iron II</td><td>3,200</td></tr>
<tr><td>Iron III</td><td>3,400</td></tr>
<tr><td>Nemesis</td><td>3,600</td></tr>
<tr><td>ARCHNEMESIS</td><td>4,000</td></tr>
</tbody>
</table>

<h3>Round and JRP Processing</h3>

<ul>
  <li>Each round requires 10 points to clear.</li>
  <li>A successfully cleared round awards +10 JRP.</li>
  <li>There are 10 rounds in each cycle.</li>
  <li>After Round 10, the counter returns to Round 1.</li>
  <li>Rank promotions occur when the total JRP reaches the next rank threshold.</li>
  <li>JRP carries forward when a player ranks up.</li>
  <li>The round counter progresses independently from rank promotions.</li>
</ul>

<h3>Ranked Match Restrictions</h3>

<ul>
  <li>Only standard 1-point food appears.</li>
  <li>5-point and 10-point food are disabled.</li>
  <li>Power-ups cannot spawn or be collected.</li>
  <li>Each round requires exactly 10 points to clear.</li>
  <li>The regular level-up scoring bonus is disabled in Ranked.</li>
</ul>

<h3>Rank Icons and Promotion Animations</h3>

<ul>
  <li>Each of the 20 Tournament ranks has a corresponding rank icon.</li>
  <li>Rank icons appear with relevant Ranked information.</li>
  <li>Promotions trigger rank-up animations and announce the new rank.</li>
  <li>ARCHNEMESIS receives its own special promotion animation.</li>
</ul>

<h3>JRP Shield Architecture</h3>

<p>
  The JRP Shield is a Ranked protection feature. It is separate
  from the regular in-game Shield power-up.
</p>

<ul>
  <li>It can block one JRP deduction caused by a failed Tournament round.</li>
  <li>It is available below Gold I.</li>
  <li>Only one charge can be stored at a time.</li>
  <li>A used charge recharges after 2 hours (<code>7,200,000 ms</code>) of powered-on time.</li>
  <li>It does not protect against Elo Decay.</li>
</ul>

<h3>Elo Decay Architecture</h3>

<ul>
  <li>Decay applies at Gold I and above.</li>
  <li>After every 2 hours (<code>7,200,000 ms</code> / 120 minutes) of Ranked inactivity, 100 JRP is deducted.</li>
  <li>A warning appears 15 minutes before the next deduction (at <code>6,300,000 ms</code>).</li>
  <li>Playing a Ranked round resets the inactivity timer.</li>
  <li>JRP cannot fall below zero.</li>
  <li>Only powered-on time contributes to the inactivity timer (designed for non-RTC ESP32 hardware).</li>
  <li><strong>Safe EEPROM Migration on Boot:</strong> If a saved idle value from an older 24-hour build exceeds the 2-hour interval on startup, <code>loadRankedProtection()</code> resets it to <code>0</code> rather than triggering an immediate decay penalty.</li>
</ul>

<hr>

<h2>📘 19. Ranked Record Book</h2>

<p>
  The Ranked Record Book records competitive statistics separately
  for each active account.
</p>

<h3>Recorded Statistics</h3>

<ul>
  <li>Season peak JRP.</li>
  <li>Total Ranked wins.</li>
  <li>Best win streak.</li>
  <li>Current win streak.</li>
  <li>Ranked failures.</li>
</ul>

<p>
  The Record Book uses its own EEPROM-compatible record area
  and checksum validation.
</p>

<p>
  A separate archive record preserves Season 2 information
  for future seasonal progression and legacy reward handling.
</p>

<hr>

<h2>📅 20. Season 2 – Seasonal Progression</h2>

<p>
  Season 2 of the Champion Tournament continues in JDAKE V1.4 ULTRA.
</p>

<h3>Season Migration Architecture</h3>

<ul>
  <li>Eligible accounts undergo the Season 2 rank reset once.</li>
  <li>A two-stage prepared/complete marker prevents repeated migration and protects against power loss mid-reset.</li>
  <li>The previous rank is recorded as a Season 1 snapshot.</li>
  <li>Permanent titles and unrelated game progression remain stored separately.</li>
  <li>Season 2 peak-rank information is retained for future rewards.</li>
</ul>

<h3>Season 1 Legacy Reward</h3>

<p>
  Accounts whose saved Season 1 rank snapshot reached ARCHNEMESIS
  qualify for the special permanent legacy reward.
</p>

<p>
  The corresponding title is <strong>SEASON 1 ARCHNEMESIS</strong>,
  accompanied by the Season Crown accessory.
</p>

<h3>Future Season Reward</h3>

<p>
  The SZN-2 ARCHNEMESIS title is deliberately reserved for
  <strong>V1.6 SZN-3</strong>. It is not yet unlockable.
</p>

<hr>

<h2>⭐ 21. Player XP and Level Architecture</h2>

<p>
  Player XP is a separate progression system from the in-run
  game level and Tournament JRP.
</p>

<h3>XP Award Processing</h3>

<table>
<thead>
<tr><th>Eligible Action</th><th>XP</th></tr>
</thead>
<tbody>
<tr><td>Collect food</td><td>+2 XP</td></tr>
<tr><td>Collect a power-up</td><td>+3 XP</td></tr>
<tr><td>Defeat a World boss</td><td>+20 XP</td></tr>
<tr><td>Defeat a Boss Rush boss</td><td>+20 XP</td></tr>
<tr><td>Complete an eligible run</td><td>+5 XP</td></tr>
<tr><td>First successful Boss Rush completion</td><td>+100 bonus XP</td></tr>
</tbody>
</table>

<p>
  The Boss Rush completion bonus is granted only once per account.
  Practice runs do not award Player XP.
</p>

<h3>Player Level Calculation</h3>

<p>
  Player XP is accumulated and used to calculate the permanent
  Player Level.
</p>

<p>
  The XP required for the next level starts at 100 XP and increases
  by 50 XP for each subsequent level.
</p>

<table>
<thead>
<tr><th>Level Progression</th><th>Required XP</th></tr>
</thead>
<tbody>
<tr><td>Level 1 → Level 2</td><td>100 XP</td></tr>
<tr><td>Level 2 → Level 3</td><td>150 XP</td></tr>
<tr><td>Level 3 → Level 4</td><td>200 XP</td></tr>
<tr><td>Level 4 → Level 5</td><td>250 XP</td></tr>
<tr><td>Level 5 → Level 6</td><td>300 XP</td></tr>
<tr><td>Level 9 → Level 10</td><td>500 XP</td></tr>
</tbody>
</table>

<p>
  Reach Player Level 10 to unlock the exclusive <strong>Golden Snake</strong> skin.
</p>

<hr>

<h2>👑 22. Player Titles Architecture</h2>

<p>
  Player Titles are collectible account-specific rewards.
</p>

<p>
  The title system uses a dedicated per-account EEPROM record,
  a 16-bit unlock mask and a separately stored equipped title.
</p>

<h3>Active Titles</h3>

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
  Fourteen titles are active. The fifteenth title slot is reserved
  for the future SZN-2 ARCHNEMESIS reward in V1.6 SZN-3.
</p>

<h3>Title Equipment</h3>

<p>
  Unlocking a title does not automatically change the currently
  equipped title. Players can manually equip or unequip available
  titles through Account Settings.
</p>

<hr>

<h2>🐍 23. Snake Garage and Cosmetic Architecture</h2>

<p>
  The Snake Garage stores and manages snake styles and accessories.
</p>

<h3>Snake Skins</h3>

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
  <li>None</li>
  <li>Crown</li>
  <li>Horns</li>
  <li>Helmet</li>
  <li>Antenna</li>
  <li>Halo</li>
  <li>Season Crown</li>
  <li>Rush Crown</li>
</ul>

<p>
  Cosmetic unlocks are linked to achievements, daily challenges,
  Secret Quests, Player Level, world completion and Boss Rush rewards.
</p>

<h3>Cosmetic Persistence</h3>

<p>
  Equipped snake styles and accessories are stored separately
  from temporary in-run effects, with redundant backup and check bytes
  for snake style reliability.
</p>

<p>
  Account-specific save records allow the player to retain
  available customization after restarting the board.
</p>

<hr>

<h2>📅 24. Daily Challenge Architecture</h2>

<p>
  The Daily Challenge system provides three objectives per
  challenge cycle.
</p>

<table>
<thead>
<tr><th>Task</th><th>Progress Requirement</th></tr>
</thead>
<tbody>
<tr><td>Food Collection</td><td>20 foods</td></tr>
<tr><td>Power-Up Collection</td><td>3 power-ups</td></tr>
<tr><td>Combo Progress</td><td>Reach combo multiplier tier 3</td></tr>
</tbody>
</table>

<p>
  Each completed task sets its own completion flag and can unlock
  its corresponding temporary cosmetic reward.
</p>

<h3>Daily Timer Architecture</h3>

<ul>
  <li>Daily challenge period: 86,400,000 milliseconds.</li>
  <li>Progress is maintained separately for each local account.</li>
  <li>Challenge progress is periodically saved.</li>
  <li>Completed task flags are stored independently.</li>
  <li>The challenge clock uses powered-on runtime, rather than an external online clock.</li>
</ul>

<hr>

<h2>👤 25. Account Architecture</h2>

<p>
  JDAKE supports up to <strong>six local player accounts</strong>.
</p>

<p>
  Each account maintains supported progression, Ranked data,
  customization and display preferences.
</p>

<h3>Account Features</h3>

<ul>
  <li>Sign up and log in.</li>
  <li>Display name management.</li>
  <li>Password management.</li>
  <li>Account switching.</li>
  <li>Individual Player XP and Level.</li>
  <li>Achievements and secret progression.</li>
  <li>Ranked progression.</li>
  <li>Player Titles.</li>
  <li>Snake skins and accessories.</li>
  <li>Startup screen preferences.</li>
  <li>Inclusion in the local Wi-Fi Account Leaderboard.</li>
</ul>

<h3>Account Storage</h3>

<p>
  Account records use separate slots in the local EEPROM-compatible
  storage system.
</p>

<p>
  The account implementation hashes passwords using FNV-1a salted
  with the account's Player ID rather than storing passwords as plain text.
</p>

<p>
  Accounts are local to the board. They are not online accounts
  and do not provide cloud synchronization.
</p>

<hr>

<h2>🧑 26. Player Showcase</h2>

<p>
  The Player Showcase is a dedicated profile screen that displays
  the active account's identity and progression.
</p>

<h3>Page 1 – Player Identity</h3>

<ul>
  <li>Player display name.</li>
  <li>Username.</li>
  <li>Player Level.</li>
  <li>XP progress within the current level.</li>
  <li>Player ID.</li>
</ul>

<h3>Page 2 – Player Collection</h3>

<ul>
  <li>Equipped Player Title.</li>
  <li>Equipped snake skin.</li>
  <li>Equipped accessory.</li>
  <li>Achievement completion count out of 9.</li>
  <li>World completion count out of 5.</li>
</ul>

<p>
  The Player Showcase reads the current account's saved progression
  and equipped cosmetic information.
</p>

<hr>

<h2>💾 27. Save &amp; Resume Architecture</h2>

<p>
  JDAKE includes an account-specific Save &amp; Resume system
  for eligible game modes.
</p>

<h3>Eligible Modes</h3>

<ul>
  <li>Normal Mode.</li>
  <li>Endless Mode.</li>
</ul>

<p>
  Players can pause an eligible run and select
  <strong>SAVE &amp; QUIT</strong>.
  The main menu subsequently displays <strong>CONTINUE RUN</strong>
  when a valid suspended run exists.
</p>

<h3>Suspended Run Data</h3>

<ul>
  <li>Game mode and difficulty.</li>
  <li>Snake length and segment positions (stored compactly divided by 4).</li>
  <li>Selected world information.</li>
  <li>Current score and in-run level.</li>
  <li>Food type and position.</li>
  <li>Current and next movement direction.</li>
  <li>Combo count, multiplier and best combo.</li>
  <li>Power-ups collected.</li>
  <li>Active play time.</li>
  <li>XP at the start of the run.</li>
</ul>

<h3>Save Restrictions</h3>

<ul>
  <li>Practice runs cannot be checkpointed.</li>
  <li>Ranked runs cannot be checkpointed.</li>
  <li>World Mode runs cannot be checkpointed.</li>
  <li>Boss Rush runs cannot be checkpointed.</li>
  <li>V1.4 special mode runs cannot be checkpointed.</li>
</ul>

<h3>Data Integrity</h3>

<p>
  Suspended-run records use a magic value, version number and
  checksum to validate stored data.
</p>

<p>
  A successful resume consumes the checkpoint so the same
  suspended run cannot be restored repeatedly.
</p>

<p>
  Active power-up effects and on-board power-up objects are cleared
  when the saved run is restored.
</p>

<h3>Storage Allocation</h3>

<p>
  Suspended-run records use a separate EEPROM area starting
  at address 1400, with 144 bytes reserved per account.
</p>

<p>
  This allocation is separate from the older account, Ranked,
  Season 2 and startup-screen records.
</p>

<hr>

<h2>📊 28. Run Recap Architecture</h2>

<p>
  Run Recap records information from the player's latest run
  across all 11 game modes.
</p>

<h3>Recorded Data</h3>

<ul>
  <li>Game mode.</li>
  <li>Difficulty.</li>
  <li>Final score.</li>
  <li>Food collected.</li>
  <li>Best combo.</li>
  <li>Power-ups collected.</li>
  <li>Elapsed active time.</li>
  <li>XP earned.</li>
</ul>

<p>
  The latest recap is stored separately for each account.
  Its record includes a magic value, version and checksum.
</p>

<p>
  Run Recap records start at EEPROM address 2300,
  with 24 bytes reserved per account.
</p>

<hr>

<h2>🧪 29. Hardware Diagnostics Architecture</h2>

<p>
  JDAKE includes a dedicated Hardware Diagnostics menu
  with four diagnostic tests.
</p>

<h3>1. Joystick Test</h3>

<p>
  Displays live VRX and VRY analog values and the current
  joystick button state.
</p>

<h3>2. Display Test</h3>

<p>
  Uses different drawing patterns according to the connected
  display edition.
</p>

<ul>
  <li><strong>OLED:</strong> Monochrome geometric and pixel tests.</li>
  <li><strong>TFT:</strong> Red, green, blue and white colour tests.</li>
</ul>

<h3>3. Storage Check</h3>

<p>
  Checks whether EEPROM initialization succeeded and performs
  a read-access check.
</p>

<p>
  This diagnostic is intentionally non-destructive and does not
  write to player save records.
</p>

<h3>4. Memory Status</h3>

<p>
  Displays ESP32 memory information, including:
</p>

<ul>
  <li>Free heap.</li>
  <li>Total heap.</li>
  <li>Calculated heap usage percentage.</li>
</ul>

<p>
  The diagnostic system is designed to help identify hardware,
  display, input, storage and memory-related problems.
</p>

<hr>

<h2>🚀 30. Custom Startup Screen Architecture</h2>

<p>
  JDAKE includes five customizable startup screens.
</p>

<table>
<thead>
<tr><th>Startup Screen</th><th>Unlock Requirement</th></tr>
</thead>
<tbody>
<tr><td>JDAKE Classic</td><td>Available by default</td></tr>
<tr><td>Neon Arcade</td><td>Reach Player Level 3</td></tr>
<tr><td>Retro Pixel</td><td>Unlock 5 achievements</td></tr>
<tr><td>Cosmic</td><td>Complete all five worlds</td></tr>
<tr><td>SZN-2 Special</td><td>Reach Season 2 ARCHNEMESIS peak rank</td></tr>
</tbody>
</table>

<h3>Startup Screen Storage</h3>

<p>
  Each account stores its own startup-screen selection and
  permanent unlock mask.
</p>

<p>
  Startup-screen records use a magic value and checksum to
  validate saved preferences.
</p>

<h3>Startup Rendering</h3>

<p>
  Each screen uses its own visual palette and rendering style.
  The selected startup screen is displayed during the launch
  sequence before the main game interface appears.
</p>

<hr>

<h2>🎨 31. Display Customization Architecture</h2>

<h3>OLED Theme Customization</h3>

<p>
  The OLED Edition maintains a monochrome theme system.
</p>

<h4>Available Themes</h4>

<ul>
  <li>Classic.</li>
  <li>Neon.</li>
  <li>Minimal.</li>
  <li>Retro.</li>
</ul>

<p>
  Theme settings control the appearance of menus, labels,
  borders and interface elements, alongside hardware SSD1306 contrast control.
</p>

<h3>TFT Colour Rendering</h3>

<p>
  The TFT Edition uses the ST7789 colour display to provide
  a full-colour game interface with selectable RGB565 accent themes
  (Classic cyan, Neon magenta, Minimal silver, Retro amber) and
  adjustable colour intensity.
</p>

<ul>
  <li>Colour-coded food identification.</li>
  <li>Distinct power-up indicators.</li>
  <li>World-specific colour environments and backdrops.</li>
  <li>Enemy AI role colour coding and magenta Infection highlights.</li>
  <li>Boss attack visual effects.</li>
  <li>Shield-specific protective graphics.</li>
  <li>Custom colour palettes for startup screens.</li>
</ul>

<p>
  The TFT display system is maintained separately from the
  OLED theme system.
</p>

<hr>

<h2>📊 32. Statistics Architecture</h2>

<p>
  The Statistics system provides an overview of gameplay
  records and player progression.
</p>

<h3>Gameplay Statistics</h3>

<ul>
  <li>Lifetime foods collected.</li>
  <li>Lifetime power-ups collected.</li>
  <li>Total games played.</li>
  <li>Best combo.</li>
  <li>Difficulty high scores.</li>
  <li>Endless high scores.</li>
</ul>

<h3>Progression Statistics</h3>

<ul>
  <li>Achievement progress.</li>
  <li>World completion.</li>
  <li>Secret Quest progress.</li>
  <li>Player XP and Level.</li>
  <li>Survival medal progression.</li>
</ul>

<h3>Ranked Statistics</h3>

<ul>
  <li>Current rank and rank icon.</li>
  <li>Current JRP.</li>
  <li>Current Tournament round.</li>
  <li>Progress toward the next rank.</li>
  <li>Ranked wins and failures.</li>
  <li>Best and current win streak.</li>
  <li>JRP Shield and 2-hour Elo Decay information.</li>
</ul>

<hr>

<h2>⚙️ 33. EEPROM and Save-Data Architecture</h2>

<p>
  The ESP32 editions use a 3072-byte EEPROM-compatible allocation.
  Existing records are organized into dedicated areas to prevent
  newer systems from overwriting unrelated progression data.
</p>

<h3>Important Record Areas</h3>

<table>
<thead>
<tr><th>System</th><th>EEPROM Area</th></tr>
</thead>
<tbody>
<tr><td>Account Save Slots (6 × 64 bytes)</td><td>0–383</td></tr>
<tr><td>Last Account &amp; Directory Magic</td><td>510–511</td></tr>
<tr><td>Account Metadata &amp; Player XP (6 × 32 bytes)</td><td>512 onward</td></tr>
<tr><td>Ranked Shield &amp; Decay Records</td><td>704 onward</td></tr>
<tr><td>Display Theme &amp; Contrast Preferences</td><td>800 onward</td></tr>
<tr><td>Season 2 Records</td><td>900 onward</td></tr>
<tr><td>Player Titles</td><td>1000 onward</td></tr>
<tr><td>Ranked Record Book</td><td>1100 onward</td></tr>
<tr><td>Season 2 Archive</td><td>1200 onward</td></tr>
<tr><td>Startup Screen Preferences</td><td>1300 onward</td></tr>
<tr><td>Suspended Runs</td><td>1400 onward</td></tr>
<tr><td>Run Recaps</td><td>2300 onward</td></tr>
<tr><td>V1.4 ULTRA Completion Records &amp; Init Stamp</td><td>2480–2499</td></tr>
</tbody>
</table>

<p>
  Account-specific records use separate slots and validation
  information where applicable.
</p>

<h3>Save Integrity</h3>

<p>
  Newer save systems use magic values, version numbers
  and checksums to identify valid records and detect corrupted data.
</p>

<p>
  EEPROM-compatible storage is local to the ESP32 board.
  It does not automatically synchronize between separate boards.
</p>

<p>
  The OLED and TFT editions share the intended account and
  progression layout, allowing the same board's saved progress
  to be used with either compatible edition.
</p>

<hr>

<h2>🧠 34. Performance and Optimization</h2>

<p>
  Since JDAKE runs on a microcontroller, efficient memory management,
  input processing and display updates are important.
</p>

<h3>ESP32 Optimization</h3>

<ul>
  <li><strong>Scanline Streaming (TFT):</strong> Streams scaled 320 × 170 rows from a 128 × 64 logical canvas via a 640-byte line buffer instead of allocating a 108,800-byte full framebuffer in DRAM.</li>
  <li><strong>SPI Display Bus:</strong> Uses hardware SPI transactions (<code>startWrite</code> / <code>writePixels</code> / <code>endWrite</code>) for fast TFT refreshes.</li>
  <li><strong>Debounced Flash Commits:</strong> Batches EEPROM writes after a 1-second quiet period to minimize flash wear and avoid per-frame commit stalls.</li>
  <li><strong>On-Demand Wi-Fi:</strong> Keeps the Wi-Fi radio powered off (<code>WIFI_OFF</code>) during normal gameplay, enabling SoftAP and HTTP serving only inside the Wi-Fi Leaderboard screen.</li>
  <li>Keep joystick input processing responsive and reuse shared gameplay logic across editions.</li>
  <li>Monitor heap usage live through Hardware Diagnostics.</li>
</ul>

<h3>Legacy Mega Optimization</h3>

<p>
  The Arduino Mega 2560 has considerably less SRAM than the ESP32.
  Its older game versions require careful memory management.
</p>

<ul>
  <li>Keep global arrays within available SRAM.</li>
  <li>Avoid unnecessary memory allocation.</li>
  <li>Keep OLED display updates efficient.</li>
  <li>Use EEPROM carefully to preserve stored progress.</li>
</ul>

<hr>

<h2>🔒 35. Account and Progression Separation</h2>

<p>
  JDAKE separates persistent player progression from temporary
  gameplay state.
</p>

<h3>Permanent Account Data</h3>

<ul>
  <li>Account identity.</li>
  <li>Player XP and Level.</li>
  <li>Achievements.</li>
  <li>Unlocked skins and accessories.</li>
  <li>Player Titles.</li>
  <li>Ranked progression.</li>
  <li>World completion flags.</li>
  <li>Seasonal records.</li>
  <li>V1.4 ULTRA completion flags.</li>
</ul>

<h3>Temporary Run Data</h3>

<ul>
  <li>Current snake positions.</li>
  <li>Current food position.</li>
  <li>Current score.</li>
  <li>Current combo.</li>
  <li>Active power-up effects.</li>
  <li>Current boss attack state and Adaptive Boss AI direction history.</li>
  <li>Active enemy snake states and wave counters.</li>
  <li>Current run and special-mode timers.</li>
</ul>

<p>
  Eligible Normal and Endless runs can be checkpointed through
  Save &amp; Resume. Other temporary run states are not treated
  as permanent progression records.
</p>

<hr>

<h2>🧾 36. Version Development</h2>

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
  <li>Five unique game worlds.</li>
  <li>World 5 – Abyssal Depths.</li>
  <li>Abyssal Leviathan with 20 HP.</li>
  <li>Five-stage Boss Rush.</li>
  <li>Champion Tournament Season 2.</li>
  <li>Seasonal progression and legacy rewards.</li>
  <li>Player Titles system.</li>
  <li>Ranked Record Book and season archive.</li>
  <li>Boss attack variants and escalating attack patterns.</li>
  <li>Player Showcase.</li>
  <li>Save &amp; Resume.</li>
  <li>Run Recap.</li>
  <li>Hardware Diagnostics.</li>
  <li>Five Custom Startup Screens.</li>
  <li>ST7789 TFT colour interface.</li>
  <li>Colour-coded food and power-ups.</li>
  <li>Five distinct world environments.</li>
  <li>Shield-specific visual effects.</li>
  <li>Display-specific rendering improvements.</li>
</ul>

<h3>V1.4 ULTRA – December 10, 2026</h3>

<ul>
  <li>Six new game modes: Rival Snake, Blackout Mode, Enemy Wave (10 waves with Scout, Hunter and Blocker AI), Infection Mode, Last Seconds and Starvation Mode.</li>
  <li>Adaptive Boss AI using an 8-move player history ring buffer to counter dominant movement routes.</li>
  <li>On-demand Wi-Fi Local Account Leaderboard (<code>JDAKE-ARCADE</code> SoftAP at <code>http://192.168.4.1</code>) reading all 6 local EEPROM accounts.</li>
  <li>Updated Ranked JRP decay timer to 2 hours (120 minutes) with a 15-minute warning for non-RTC ESP32 builds and safe EEPROM migration on boot.</li>
  <li>Dedicated V1.4 completion EEPROM records (addresses 2480–2499).</li>
</ul>

<hr>

<h2>🚀 37. Development Philosophy</h2>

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
  Both editions continue to share the same overall JDAKE identity,
  gameplay concepts and progression systems.
</p>

<hr>

<h2>🐛 38. Development and Bug Reporting</h2>

<p>
  JDAKE development uses separate OLED and TFT branches so that
  display-specific changes can be reviewed independently.
</p>

<p>
  Bug reports should identify the affected edition and include
  the hardware configuration, problem description and reproduction
  steps.
</p>

<p>
  Bug reporting is handled through the repository's GitHub Issues section.
</p>

<p>
  <a href="https://github.com/jaycharanDheekshadh/JDAKE-Snake-Game/issues">
    <img src="https://img.shields.io/badge/%F0%9F%90%9B%20REPORT%20A%20BUG-GITHUB%20ISSUES-red?style=for-the-badge&amp;logo=github" alt="Report a JDAKE Bug">
  </a>
</p>

<hr>

<h2>❤️ 39. Built with Passion</h2>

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

<p>
  <strong>One game. Two display editions. Five worlds.
  Eleven modes. Endless challenges. 🐍</strong>
</p>

<h2>🐍 Welcome to JDAKE!</h2>