
<h1>🧪 JDAKE Snake Game – Behind the Game</h1>

<p>
  Ever wondered how JDAKE Snake Game works behind the scenes?
  This page explores the hardware, software architecture,
  gameplay systems and technologies that power JDAKE.
</p>

<hr>

<h2>📌 1. Project Overview</h2>

<p>
  JDAKE Snake Game is an Arduino-based Snake game built
  using an Arduino Mega 2560, an SSD1306 OLED display
  and a joystick controller.
</p>

<p>
  The project combines classic Snake gameplay with
  modern features such as multiple difficulties,
  achievements, worlds, power-ups and save systems.
</p>

<h2>🔌 2. Hardware Architecture</h2>

<h3>Arduino Mega 2560</h3>
<p>
  The Arduino Mega 2560 acts as the main controller.
  It processes joystick inputs, manages game logic,
  updates game states and controls the OLED display.
</p>

<h3>SSD1306 OLED Display</h3>
<ul>
  <li>Resolution: 128 × 64 pixels</li>
  <li>Communication: I2C</li>
  <li>Address used: 0x3C</li>
  <li>Library: Adafruit SSD1306</li>
  <li>Graphics support: Adafruit GFX</li>
</ul>

<h3>Joystick Module</h3>
<table>
  <tr>
    <th>Connection</th>
    <th>Arduino Pin</th>
  </tr>
  <tr>
    <td>VRX</td>
    <td>A0</td>
  </tr>
  <tr>
    <td>VRY</td>
    <td>A1</td>
  </tr>
  <tr>
    <td>SW</td>
    <td>D2</td>
  </tr>
</table>

<h2>💻 3. Software Architecture</h2>

<p>
  JDAKE is written in Arduino C++ and uses several
  libraries to handle its hardware and game systems.
</p>

<ul>
  <li><b>Wire:</b> I2C communication.</li>
  <li><b>EEPROM:</b> Persistent data storage.</li>
  <li><b>Adafruit GFX:</b> Graphics drawing functions.</li>
  <li><b>Adafruit SSD1306:</b> OLED display control.</li>
</ul>

<h2>🎮 4. Game State System</h2>

<p>
  The game uses different states to manage its screens
  and gameplay.
</p>

<ul>
  <li>START – Main menu.</li>
  <li>PLAYING – Active gameplay.</li>
  <li>TUTORIAL – Gameplay instructions.</li>
  <li>PAUSED – Suspended gameplay.</li>
  <li>GAMEOVER – Game over screen.</li>
  <li>VICTORY – Victory screen.</li>
  <li>SETTINGS – Game configuration.</li>
  <li>DIFFICULTY_MENU – Difficulty selection.</li>
  <li>ACHIEVEMENTS_MENU – Achievement list.</li>
  <li>STATISTICS_MENU – Player statistics.</li>
  <li>SNAKE_STYLE_MENU – Snake customization.</li>
  <li>WORLD_MENU – World selection.</li>
  <li>DAILY_MENU – Daily tasks.</li>
</ul>

<h2>🐍 5. Snake Movement System</h2>

<p>
  The snake moves around the game board based on
  joystick direction inputs.
</p>

<p>
  The movement system manages the snake's direction,
  body segments and position updates. Collision
  detection is used to determine when the snake
  hits an obstacle or itself.
</p>

<h2>🍎 6. Food Generation System</h2>

<p>
  Food items are generated on the game board.
  Different food types provide different rewards.
</p>

<ul>
  <li>Standard Apple</li>
  <li>5-Point Apple</li>
  <li>Premium Star Apple</li>
</ul>

<p>
  Food collection updates the player's score
  and progression.
</p>

<h2>⚡ 7. Power-Up System</h2>

<p>JDAKE includes three main power-ups:</p>

<ul>
  <li><b>Shield:</b> Temporary protection.</li>
  <li><b>Slow Motion:</b> Temporarily slows gameplay.</li>
  <li><b>Double Points:</b> Temporarily increases scoring.</li>
</ul>

<h2>📈 8. Difficulty and Scoring</h2>

<p>
  The game includes four difficulty settings:
  Easy, Normal, Hard and Extreme.
</p>

<p>
  Each difficulty has its own gameplay speed settings
  and progression challenges.
</p>

<p>
  Scores, food collection, combos and achievements
  contribute to player progression.
</p>

<h2>💾 9. EEPROM Save System</h2>

<p>
  JDAKE uses the Arduino Mega 2560's EEPROM to
  preserve supported player data when the device
  is restarted or powered off.
</p>

<p>Stored data includes:</p>

<ul>
  <li>High scores for different difficulties.</li>
  <li>Achievement progress.</li>
  <li>Lifetime statistics.</li>
  <li>Best combo records.</li>
  <li>Snake style selection.</li>
  <li>World progression.</li>
  <li>Daily task progress.</li>
</ul>

<h2>🖥️ 10. OLED Graphics and Interface</h2>

<p>
  The 128 × 64 OLED is used to display the entire
  game interface, including menus, gameplay,
  animations, scores and result screens.
</p>

<p>
  The Adafruit GFX library provides drawing
  functions for text, shapes and game graphics.
</p>

<h2>⚙️ 11. Performance and Optimisation</h2>

<p>
  Since the game runs on a microcontroller with
  limited memory and processing resources,
  efficient code and display updates are important.
</p>

<ul>
  <li>Use non-blocking timing for gameplay events.</li>
  <li>Keep input processing responsive.</li>
  <li>Manage display updates efficiently.</li>
  <li>Avoid unnecessary EEPROM writes.</li>
  <li>Keep game data structures within available memory.</li>
</ul>

<h2>🚀 12. Development Philosophy</h2>

<p>
  JDAKE aims to turn the classic Snake game into
  a feature-rich arcade experience while remaining
  playable on compact Arduino hardware.
</p>

<p>
  The project combines gameplay, customisation,
  progression and persistent storage in one
  standalone device.
</p>

<hr>

<h2>❤️ Built with Passion</h2>

<p>
  JDAKE Snake Game is developed by
  <b>Jaycharan Dheekshadh</b>.
</p>

<p>
  From hardware connections to gameplay mechanics,
  every system contributes to the JDAKE experience.
</p>
