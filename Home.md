<h1>🐍 JDAKE Snake Game Wiki</h1>

<p><strong>Welcome to the official JDAKE Snake Game Wiki!</strong></p>

<p>JDAKE is a hardware-based Snake game developed by <strong>Jaycharan Dheekshadh</strong>.</p>

<p>The project combines classic Snake gameplay with 11 game modes, five unique worlds, adaptive boss battles, an offline Wi-Fi leaderboard, player accounts, achievements, seasonal progression, unlockable content and customizable displays.</p>

<p><strong>Latest Version: V1.4 ULTRA</strong></p>

<p>
  <a href="https://github.com/jaycharanDheekshadh/JDAKE-Snake-Game/releases/tag/V1.4_ULTRA">
    <img src="https://img.shields.io/badge/%F0%9F%90%8D%20V1.4%20ULTRA-LATEST%20RELEASE-blue?style=for-the-badge&amp;logo=github" alt="JDAKE V1.4 ULTRA Latest Release">
  </a>
</p>

<p><strong>Previous Stable Release: V1.3 SZN-2</strong></p>

<p>
  <a href="https://github.com/jaycharanDheekshadh/JDAKE-Snake-Game/releases/tag/V1.3">
    <img src="https://img.shields.io/badge/V1.3%20SZN--2-RELEASE%20NOTES-blue?style=for-the-badge&amp;logo=github" alt="V1.3 SZN-2 Release Notes">
  </a>
</p>

<hr>

<h2>🎮 About the Game</h2>

<p>JDAKE is more than just a classic Snake game. It includes 11 game modes, five unique worlds, adaptive boss battles, ranked competition, an on-demand Wi-Fi leaderboard, account management, unlockable rewards and extensive progression systems.</p>

<p>The game originally started on the Arduino Mega 2560 platform and later expanded to the ESP32 platform.</p>

<p>JDAKE V1.4 ULTRA supports two separately maintained ESP32 display editions: <strong>OLED Edition</strong> and <strong>TFT Edition</strong>.</p>

<hr>

<h2>🖥️ Game Editions</h2>

<h3>1. OLED Edition</h3>

<ul>
  <li>ESP32 Dev Module / ESP32-WROOM</li>
  <li>128×64 SSD1306 OLED display</li>
  <li>HW-504 joystick</li>
  <li>Monochrome OLED interface</li>
  <li>OLED-specific display rendering and themes</li>
  <li>Custom startup screens</li>
  <li>Hardware diagnostics</li>
</ul>

<h3>2. TFT Edition</h3>

<ul>
  <li>ESP32 Dev Module / ESP32-WROOM</li>
  <li>1.9-inch ST7789 TFT display</li>
  <li>170×320 native resolution</li>
  <li>Landscape runtime: 320×170 (streamed via a 640-byte scanline buffer)</li>
  <li>HW-504 joystick</li>
  <li>Full-colour RGB565 graphics and interfaces</li>
  <li>Colour-coded standard, mid and premium food</li>
  <li>Distinct power-up colours</li>
  <li>World-specific visual environments</li>
  <li>Shield-specific protective barrier around the snake's head</li>
  <li>TFT-specific display rendering</li>
</ul>

<p><strong>Important:</strong> The OLED and TFT editions are maintained separately. Each edition has its own sketch, display driver, wiring configuration and interface.</p>

<hr>

<h2>🌿 GitHub Development Branches</h2>

<p>JDAKE uses separate development branches for its display editions.</p>

<ul>
  <li><strong>oled-edition:</strong> Contains the ESP32 OLED version.</li>
  <li><strong>tft-edition:</strong> Contains the ESP32 TFT version.</li>
</ul>

<p>Display-specific changes are maintained in their respective branches to keep both editions independent.</p>

<p><strong>Main Project Repository:</strong></p>

<p>
  <a href="https://github.com/jaycharanDheekshadh/JDAKE-Snake-Game">JDAKE Snake Game – GitHub Repository</a>
</p>

<hr>

<h2>✨ Main Features</h2>

<ul>
  <li>4 difficulty levels: Easy, Normal, Hard and Extreme</li>
  <li>11 game modes (including 6 new V1.4 ULTRA special modes)</li>
  <li>5 unique game worlds</li>
  <li>World-specific obstacles and environments</li>
  <li>Adaptive Boss AI encounters</li>
  <li>Five-stage Boss Rush</li>
  <li>Champion Tournament (Ranked)</li>
  <li>20 ranked levels</li>
  <li>Season-based Ranked progression</li>
  <li>Ranked Record Book and season archive</li>
  <li>On-demand Wi-Fi Local Account Leaderboard (<code>JDAKE-ARCADE</code> hotspot)</li>
  <li>Player accounts (up to 6 accounts)</li>
  <li>9 achievements</li>
  <li>Survival medals</li>
  <li>Daily challenges and rewards</li>
  <li>Secret quests</li>
  <li>Snake skins and accessories</li>
  <li>Player XP and level progression</li>
  <li>Player Titles</li>
  <li>Player Showcase</li>
  <li>Save &amp; Resume</li>
  <li>Run Recap</li>
  <li>Hardware Diagnostics</li>
  <li>5 Custom Startup Screens</li>
  <li>Ranked protection and 2-hour active inactivity decay</li>
  <li>Statistics and progress tracking</li>
  <li>EEPROM-compatible save system</li>
  <li>Display customization</li>
  <li>Tutorial and settings menus</li>
</ul>

<hr>

<h2>🌍 Game Worlds</h2>

<p>JDAKE features <strong>five unique worlds</strong>.</p>

<ol>
  <li><strong>Jungle Ruins</strong> – Explore ancient jungle environments.</li>
  <li><strong>Desert</strong> – Survive the scorching desert.</li>
  <li><strong>Neon City</strong> – Enter a futuristic neon environment.</li>
  <li><strong>Space</strong> – Take the snake beyond Earth!</li>
  <li><strong>Abyssal Depths</strong> – Explore a mysterious underwater environment.</li>
</ol>

<p>Each world features its own environment, obstacles and Adaptive Boss AI encounter.</p>

<h3>World Unlock Progression</h3>

<table>
  <thead>
    <tr>
      <th>World</th>
      <th>Unlock Requirement</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Jungle Ruins</td>
      <td>Always available</td>
    </tr>
    <tr>
      <td>Desert</td>
      <td>Collect 100 lifetime foods</td>
    </tr>
    <tr>
      <td>Neon City</td>
      <td>Clear Normal difficulty</td>
    </tr>
    <tr>
      <td>Space</td>
      <td>Clear Hard difficulty</td>
    </tr>
    <tr>
      <td>Abyssal Depths</td>
      <td>Clear all four original worlds</td>
    </tr>
  </tbody>
</table>

<h3>🌊 World 5 – Abyssal Depths</h3>

<p>Abyssal Depths is the fifth world in the expanded world progression system.</p>

<p>Features include:</p>

<ul>
  <li>Underwater-themed environment</li>
  <li>Bubbles and coral structures</li>
  <li>Pressure vents</li>
  <li>Abyssal obstacles and hazards</li>
  <li>Distinct environmental visuals</li>
  <li>Abyssal Leviathan boss encounter</li>
</ul>

<p><strong>Abyssal Leviathan has 20 HP</strong>, whereas the original four world bosses have 8 HP each.</p>

<hr>

<h2>⚔️ Game Modes</h2>

<p>JDAKE V1.4 ULTRA includes <strong>11 game modes</strong>.</p>

<h3>Core Modes</h3>

<ul>
  <li><strong>Normal Mode:</strong> Classic Snake gameplay.</li>
  <li><strong>World Mode:</strong> Explore all five worlds, overcome obstacles and defeat bosses.</li>
  <li><strong>Endless Mode:</strong> Continue playing and aim for a high score.</li>
  <li><strong>Champion Tournament:</strong> Compete through the Ranked system and progress through different ranks.</li>
  <li><strong>Boss Rush:</strong> Challenge all five world bosses in one continuous sequence.</li>
</ul>

<h3>V1.4 ULTRA Special Modes</h3>

<ul>
  <li><strong>Rival Snake:</strong> Race an AI rival snake to 50 points for the same food, or force it to crash.</li>
  <li><strong>Blackout Mode:</strong> Navigate the arena with only a small circular light radius around the snake's head.</li>
  <li><strong>Enemy Wave:</strong> Survive 10 escalating waves of up to 3 AI enemy snakes (<strong>Scout</strong>, <strong>Hunter</strong>, and <strong>Blocker</strong>).</li>
  <li><strong>Infection Mode:</strong> Collect 8 foods within 60 seconds before the infection spreads from tail to head.</li>
  <li><strong>Last Seconds:</strong> Start with 30 seconds on the clock; each food adds +2 seconds (capped at 45 seconds).</li>
  <li><strong>Starvation Mode:</strong> Start at 6 segments and lose 1 tail segment every 4 seconds unless you eat to reset the hunger timer.</li>
</ul>

<h3>🏆 Boss Rush – Five Stages</h3>

<p>Boss Rush includes all five worlds with <strong>Adaptive Boss AI</strong> that tracks your recent movement patterns to counter dominant routes.</p>

<table>
  <thead>
    <tr>
      <th>Stage</th>
      <th>Boss</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1/5</td>
      <td>Jungle Boss</td>
    </tr>
    <tr>
      <td>2/5</td>
      <td>Desert Boss</td>
    </tr>
    <tr>
      <td>3/5</td>
      <td>Neon Boss</td>
    </tr>
    <tr>
      <td>4/5</td>
      <td>Space Boss</td>
    </tr>
    <tr>
      <td>5/5</td>
      <td>Abyssal Leviathan</td>
    </tr>
  </tbody>
</table>

<h3>Boss Rush Features</h3>

<ul>
  <li>Five consecutive boss battles</li>
  <li>3 starting lives</li>
  <li>Adaptive boss attack patterns</li>
  <li>Horizontal beam attacks</li>
  <li>Vertical beam attacks</li>
  <li>Targeted-area attacks</li>
  <li>Increasing attack intensity as boss health decreases</li>
  <li>Original four bosses with 8 HP each</li>
  <li>Final Abyssal Leviathan with 20 HP</li>
  <li>Exclusive RUSH CROWN reward for the first successful completion</li>
  <li>100 Player XP for the first Boss Rush completion</li>
</ul>

<p><strong>Unlock Requirement:</strong> Complete all four original core worlds to access Boss Rush.</p>

<p>Boss Rush is separate from World Mode. Abyssal Depths can also be played independently through World Mode.</p>

<hr>

<h2>📶 Wi-Fi Local Account Leaderboard</h2>

<p>JDAKE V1.4 ULTRA introduces an on-demand <strong>ESP32 SoftAP Web Leaderboard</strong> that runs completely offline without a router or internet connection.</p>

<ul>
  <li>Open <strong>Settings → WiFi Leaderboard</strong> to start the hotspot.</li>
  <li>Connect any phone or computer to the Wi-Fi network <code>JDAKE-ARCADE</code>.</li>
  <li>Open <code>http://192.168.4.1</code> in a web browser.</li>
  <li>View live sorted tables for <strong>Champion Tournament (JRP, Rank, Round)</strong> and <strong>Best Easy, Normal, Hard, and Extreme</strong> scores across all local accounts.</li>
  <li>Press the joystick button to stop the web server and turn Wi-Fi off.</li>
  <li>If you didn't connect to the <code>JDAKE-ARCADE</code> network then the page may not load.</li>
  <li>Inorder to get the network visible, click the <strong>WIFI Leaderboard</strong> option in settings page 7</li>
</ul>

<hr>

<h2>🏆 Ranked System</h2>

<p>Champion Tournament features a competitive progression system using JRP (JDAKE Ranked Points).</p>

<ul>
  <li>20 ranked levels</li>
  <li>Rank promotion and demotion</li>
  <li>Rank-specific animations and icons</li>
  <li>JRP Shield protection (below Gold I)</li>
  <li>Ranked inactivity and Elo decay (2-hour active timer with a 15-minute warning for Gold I and above)</li>
  <li>Seasonal progression and rewards</li>
  <li>Season 2 peak-rank tracking</li>
  <li>Ranked Record Book</li>
</ul>

<h3>Ranked Record Book</h3>

<p>The Ranked Record Book tracks competitive statistics for the active account.</p>

<p>Recorded statistics include:</p>

<ul>
  <li>Season peak JRP</li>
  <li>Total Ranked wins</li>
  <li>Best win streak</li>
  <li>Current win streak</li>
  <li>Ranked failures</li>
</ul>

<p>Players can compete to reach the highest rank: <strong>ARCHNEMESIS</strong>.</p>

<hr>

<h2>🎖️ Achievements, Titles &amp; Rewards</h2>

<p>Players can complete achievements, secret quests and special challenges to earn rewards.</p>

<h3>Achievements</h3>

<p>JDAKE includes nine achievements covering different aspects of gameplay and progression.</p>

<h3>Player Titles</h3>

<p>The Player Titles system allows players to unlock and equip titles based on their accomplishments.</p>

<p>Titles are unlocked automatically when their requirements are met.</p>

<p>Players can manage their collection and equip or unequip available titles through Account Settings.</p>

<p>Special seasonal titles are also part of the progression system.</p>

<h3>Other Rewards</h3>

<ul>
  <li>Achievement rewards</li>
  <li>Survival medals</li>
  <li>Unlockable snake skins</li>
  <li>Accessories</li>
  <li>Daily rewards</li>
  <li>Seasonal rewards</li>
  <li>Boss Rush rewards</li>
  <li>World completion rewards</li>
</ul>

<hr>

<h2>🐍 Snake Garage</h2>

<p>The Snake Garage allows players to customize their snake using available skins and accessories.</p>

<p>Customization includes:</p>

<ul>
  <li>Classic and alternative snake styles</li>
  <li>Special cosmetic skins</li>
  <li>World-related rewards</li>
  <li>Daily challenge skins</li>
  <li>Achievement-based skins</li>
  <li>Accessories and cosmetic equipment</li>
</ul>

<p>Some cosmetic items are connected to achievements, player progression, secret quests and daily challenges.</p>

<hr>

<h2>📅 Daily Challenges</h2>

<p>Daily challenges provide new objectives for players to complete.</p>

<p>Objectives include:</p>

<ul>
  <li>Food collection</li>
  <li>Power-up collection</li>
  <li>Combo-related challenges</li>
</ul>

<p>Completing daily tasks can unlock temporary cosmetic rewards and special skins.</p>

<hr>

<h2>👤 Account System</h2>

<p>JDAKE supports up to <strong>six local player accounts</strong>.</p>

<p>Each account has its own supported progression and saved data.</p>

<p>Account features include:</p>

<ul>
  <li>Sign up and log in</li>
  <li>Display name management</li>
  <li>Password management</li>
  <li>Individual player progression</li>
  <li>Saved XP and achievements</li>
  <li>Account-specific cosmetics</li>
  <li>Individual Ranked progression</li>
  <li>Account-specific Player Titles</li>
  <li>Saved startup screen preferences</li>
</ul>

<hr>

<h2>🧑 Player Showcase</h2>

<p>The Player Showcase provides an overview of the active player's profile.</p>

<p>It displays information such as:</p>

<ul>
  <li>Player identity</li>
  <li>Display name</li>
  <li>Player level and XP</li>
  <li>Equipped title</li>
  <li>Equipped snake skin</li>
  <li>Equipped accessory</li>
  <li>Achievement progress</li>
  <li>Completed worlds</li>
</ul>

<p>This system provides a dedicated place to view player progression.</p>

<hr>

<h2>💾 Save &amp; Resume</h2>

<p>JDAKE includes a Save &amp; Resume system for eligible game modes.</p>

<p><strong>Supported modes:</strong></p>

<ul>
  <li>Normal Mode</li>
  <li>Endless Mode</li>
</ul>

<p>Players can pause an eligible run and select <strong>SAVE &amp; QUIT</strong>.</p>

<p>A saved run can subsequently be restored through <strong>CONTINUE RUN</strong>.</p>

<p>Saved run information includes:</p>

<ul>
  <li>Snake positions and length</li>
  <li>Score and level</li>
  <li>Food position</li>
  <li>Difficulty</li>
  <li>Combo information</li>
  <li>Power-ups collected</li>
  <li>Active play time</li>
</ul>

<p>Suspended runs are account-specific and checksum-verified.</p>

<p><strong>Restrictions:</strong></p>

<ul>
  <li>Practice runs cannot be saved.</li>
  <li>Ranked runs cannot be saved.</li>
  <li>World Mode runs cannot be saved.</li>
  <li>Boss Rush runs cannot be saved.</li>
  <li>V1.4 special mode runs cannot be saved.</li>
</ul>

<p>Active power-up effects and on-board power-up objects are cleared when a saved run is restored.</p>

<p>The checkpoint is consumed after a successful resume to prevent repeatedly restoring the same saved run.</p>

<hr>

<h2>📊 Run Recap</h2>

<p>The Run Recap system records information about the player's last completed run.</p>

<p>It includes:</p>

<ul>
  <li>Game mode</li>
  <li>Difficulty</li>
  <li>Final score</li>
  <li>Food collected</li>
  <li>Best combo</li>
  <li>Power-ups collected</li>
  <li>Active play time</li>
  <li>XP earned</li>
</ul>

<p>The latest run recap is saved for the active local account.</p>

<hr>

<h2>🧪 Hardware Diagnostics</h2>

<p>JDAKE includes a dedicated Hardware Diagnostics menu.</p>

<p>It contains four tests:</p>

<ol>
  <li><strong>Joystick Test</strong> – Checks VRX, VRY and joystick button input.</li>
  <li><strong>Display Test</strong> – Tests the connected display using edition-specific visual patterns.</li>
  <li><strong>Storage Check</strong> – Checks EEPROM readiness and read access without intentionally changing player save data.</li>
  <li><strong>Memory Status</strong> – Displays ESP32 heap information.</li>
</ol>

<p>The diagnostics system helps identify hardware and storage-related issues.</p>

<hr>

<h2>🚀 Custom Startup Screens</h2>

<p>Players can customize their startup experience using five available designs.</p>

<table>
  <thead>
    <tr>
      <th>Startup Screen</th>
      <th>Unlock Requirement</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>JDAKE Classic</td>
      <td>Available by default</td>
    </tr>
    <tr>
      <td>Neon Arcade</td>
      <td>Reach Player Level 3</td>
    </tr>
    <tr>
      <td>Retro Pixel</td>
      <td>Unlock 5 achievements</td>
    </tr>
    <tr>
      <td>Cosmic</td>
      <td>Clear all 5 worlds</td>
    </tr>
    <tr>
      <td>SZN-2 Special</td>
      <td>Reach Season 2 ARCHNEMESIS</td>
    </tr>
  </tbody>
</table>

<p>Startup screen selections and unlock progress are stored separately for each account.</p>

<hr>

<h2>🔧 Current Hardware Requirements – ESP32 Editions</h2>

<ul>
  <li>ESP32 Dev Module / ESP32-WROOM</li>
  <li>SSD1306 OLED or ST7789 TFT display</li>
  <li>HW-504 joystick module</li>
  <li>Suitable jumper wires</li>
  <li>USB data cable</li>
</ul>

<hr>

<h2>🔌 ESP32 OLED Edition Connections</h2>

<h3>SSD1306 OLED – GM009605V4.3</h3>

<table>
  <thead>
    <tr>
      <th>OLED Pin</th>
      <th>ESP32 Pin</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>GND</td><td>GND</td></tr>
    <tr><td>VDD</td><td>3.3V</td></tr>
    <tr><td>SCK (SCL)</td><td>GPIO 21</td></tr>
    <tr><td>SDA</td><td>GPIO 23</td></tr>
  </tbody>
</table>

<h3>HW-504 Joystick</h3>

<table>
  <thead>
    <tr>
      <th>Joystick Pin</th>
      <th>ESP32 Pin</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>GND</td><td>GND</td></tr>
    <tr><td>VCC</td><td>3.3V</td></tr>
    <tr><td>VRX</td><td>GPIO 34</td></tr>
    <tr><td>VRY</td><td>GPIO 35</td></tr>
    <tr><td>SW</td><td>GPIO 27</td></tr>
  </tbody>
</table>

<p><strong>I²C Initialization</strong></p>

<pre><code>Wire.begin(23, 21); // SDA, SCL</code></pre>

<hr>

<h2>🔌 ESP32 TFT Edition Connections</h2>

<h3>1.9-inch ST7789 TFT – 170×320</h3>

<table>
  <thead>
    <tr>
      <th>TFT Pin</th>
      <th>ESP32 Pin</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>GND</td><td>GND</td></tr>
    <tr><td>VCC</td><td>3.3V</td></tr>
    <tr><td>SCL (SPI Clock)</td><td>GPIO 18</td></tr>
    <tr><td>SDA (SPI MOSI)</td><td>GPIO 23</td></tr>
    <tr><td>RES</td><td>GPIO 25</td></tr>
    <tr><td>DC</td><td>GPIO 14</td></tr>
    <tr><td>CS</td><td>GPIO 13</td></tr>
    <tr><td>BLK</td><td>3.3V</td></tr>
  </tbody>
</table>

<p>The TFT uses SPI communication, not I²C.</p>

<h3>HW-504 Joystick</h3>

<p>The joystick uses the same ESP32 connections as the OLED Edition.</p>

<table>
  <thead>
    <tr>
      <th>Joystick Pin</th>
      <th>ESP32 Pin</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>GND</td><td>GND</td></tr>
    <tr><td>VCC</td><td>3.3V</td></tr>
    <tr><td>VRX</td><td>GPIO 34</td></tr>
    <tr><td>VRY</td><td>GPIO 35</td></tr>
    <tr><td>SW</td><td>GPIO 27</td></tr>
  </tbody>
</table>

<p><strong>Electrical Warning:</strong> ESP32 GPIO pins operate at 3.3V. Never apply 5V directly to an ESP32 GPIO pin.</p>

<hr>

<h2>📚 Software Libraries</h2>

<h3>OLED Edition</h3>

<ul>
  <li>Wire</li>
  <li>EEPROM (ESP32 Arduino core)</li>
  <li>WiFi (ESP32 Arduino core)</li>
  <li>WebServer (ESP32 Arduino core)</li>
  <li>Adafruit GFX Library</li>
  <li>Adafruit SSD1306</li>
</ul>

<h3>TFT Edition</h3>

<ul>
  <li>SPI</li>
  <li>EEPROM (ESP32 Arduino core)</li>
  <li>WiFi (ESP32 Arduino core)</li>
  <li>WebServer (ESP32 Arduino core)</li>
  <li>Adafruit GFX Library</li>
  <li>Adafruit ST7735 and ST7789 Library</li>
</ul>

<hr>

<h2>🕹️ Legacy Hardware – Arduino Mega 2560</h2>

<p>The Arduino Mega 2560 was used by earlier JDAKE versions, including the original OLED-based hardware release.</p>

<p>It remains documented for users of older versions.</p>

<p><strong>The Mega 2560 is not the target board for the V1.3+ ESP32 editions.</strong></p>

<h3>Legacy OLED Connections</h3>

<table>
  <thead>
    <tr>
      <th>OLED Pin</th>
      <th>Arduino Mega 2560</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>GND</td><td>GND</td></tr>
    <tr><td>VDD</td><td>3.3V</td></tr>
    <tr><td>SCK (SCL)</td><td>Pin 21</td></tr>
    <tr><td>SDA</td><td>Pin 20</td></tr>
  </tbody>
</table>

<h3>Legacy Joystick Connections</h3>

<table>
  <thead>
    <tr>
      <th>Joystick Pin</th>
      <th>Arduino Mega 2560</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>GND</td><td>GND</td></tr>
    <tr><td>VCC</td><td>5V</td></tr>
    <tr><td>VRX</td><td>A0</td></tr>
    <tr><td>VRY</td><td>A1</td></tr>
    <tr><td>SW</td><td>Pin 2</td></tr>
  </tbody>
</table>

<hr>

<h2>💾 Save System</h2>

<p>JDAKE uses non-volatile storage to preserve supported player progress and settings.</p>

<p>Saved information includes:</p>

<ul>
  <li>Player accounts</li>
  <li>XP and progression</li>
  <li>Achievements and rewards</li>
  <li>Snake skins and accessories</li>
  <li>Ranked progress and protection</li>
  <li>Ranked records and Season 2 information</li>
  <li>Startup screen preferences</li>
  <li>Eligible suspended runs</li>
  <li>Run Recap information</li>
</ul>

<p>The ESP32 editions use EEPROM-compatible storage (3072 bytes), while older Mega versions use the Arduino Mega's built-in EEPROM.</p>

<p>The OLED and TFT editions use compatible account and progression save layouts.</p>

<p><strong>Important:</strong> Progress is not automatically transferred between different hardware versions or different ESP32 boards. Back up important data before changing platforms or save layouts.</p>

<hr>

<h2>📦 Version History</h2>

<h3>V1.1 ULTRA</h3>

<ul>
  <li>Major game feature collection.</li>
  <li>Multiple worlds and difficulty settings.</li>
  <li>Daily challenges and rewards.</li>
  <li>Up to six player accounts.</li>
  <li>Achievements, medals and secret quests.</li>
  <li>Snake customization.</li>
  <li>EEPROM save system improvements.</li>
</ul>

<h3>V1.2 ULTRA</h3>

<ul>
  <li>Ranked system improvements.</li>
  <li>New Boss Rush mode.</li>
  <li>OLED UI customization.</li>
  <li>Additional game refinements and fixes.</li>
</ul>

<h3>V1.3 SZN-2</h3>

<ul>
  <li>ESP32 platform support.</li>
  <li>Separate OLED and TFT editions.</li>
  <li>Five unique game worlds.</li>
  <li>World 5 – Abyssal Depths.</li>
  <li>Abyssal Leviathan with 20 HP.</li>
  <li>Five-stage Boss Rush.</li>
  <li>Champion Tournament Season 2.</li>
  <li>Seasonal progression and rewards.</li>
  <li>Player Titles system.</li>
  <li>Ranked Record Book and archive support.</li>
  <li>Boss attack variants and escalating attack patterns.</li>
  <li>Player Showcase.</li>
  <li>Save &amp; Resume.</li>
  <li>Run Recap.</li>
  <li>Hardware Diagnostics.</li>
  <li>Five Custom Startup Screens.</li>
  <li>1.9-inch ST7789 TFT colour interface.</li>
  <li>Colour-coded food and power-ups.</li>
  <li>Distinct world environments.</li>
  <li>Shield-specific visual effects.</li>
  <li>Display-specific rendering improvements.</li>
</ul>

<h3>V1.4 ULTRA</h3>

<ul>
  <li>Six new game modes: Rival Snake, Blackout Mode, Enemy Wave (10 waves with Scout, Hunter, and Blocker AI), Infection Mode, Last Seconds, and Starvation Mode.</li>
  <li>Adaptive Boss AI that tracks player movement tendencies and counters dominant routes.</li>
  <li>On-demand Wi-Fi Local Account Leaderboard (<code>JDAKE-ARCADE</code> hotspot at <code>http://192.168.4.1</code>).</li>
  <li>Updated Ranked JRP decay timer to 2 hours (120 minutes) with a 15-minute warning for non-RTC ESP32 builds and safe EEPROM migration on boot.</li>
</ul>

<hr>

<h2>🐛 Bug Reporting</h2>

<p>Found a bug or unexpected behaviour?</p>

<p>Please report it through the repository's <strong>Issues</strong> section.</p>

<p>Include:</p>

<ul>
  <li>Edition (OLED or TFT).</li>
  <li>Hardware used.</li>
  <li>Description of the problem.</li>
  <li>Steps to reproduce the issue.</li>
  <li>Screenshots or photos when applicable.</li>
</ul>

<p>Clear bug reports help improve JDAKE.</p>

<p>
  <a href="https://github.com/jaycharanDheekshadh/JDAKE-Snake-Game/issues">
    <img src="https://img.shields.io/badge/🐛%20REPORT%20A%20BUG-GitHub%20Issues-red?style=for-the-badge&amp;logo=github" alt="Report a JDAKE Bug">
  </a>
</p>

<hr>

<h2>🏆 JDAKE Community Hall of Fame</h2>

<h3>🐛 Bug Hunters</h3>

<p><em>No verified contributors yet.</em></p>

<h3>💡 Idea Creators</h3>

<p><em>No verified contributors yet.</em></p>

<h3>🤝 Community Helpers</h3>

<p><em>Recognized by the JDAKE developer.</em></p>

<hr>

<h2>👨‍💻 Developer</h2>

<p><strong>Jaycharan Dheekshadh</strong></p>

<hr>

<h2>❤️ Thank You!</h2>

<p>Thank you for visiting the official JDAKE Snake Game Wiki!</p>

<p>Have fun playing, exploring all five worlds, conquering all 11 game modes, defeating all five Boss Rush bosses and climbing the Ranked ladder.</p>

<p><strong>One game. Two display editions. Five worlds. Eleven modes. Endless challenges.</strong></p>

<h3>🐍 Welcome to JDAKE!</h3>