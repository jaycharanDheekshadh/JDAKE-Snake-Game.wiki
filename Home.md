
<h1>🐍 JDAKE Snake Game Wiki</h1>

<p><strong>Welcome to the official JDAKE Snake Game Wiki!</strong></p>

<p>JDAKE is a hardware-based Snake game developed by <strong>Jaycharan Dheekshadh</strong>.</p>

<p>The project combines classic Snake gameplay with multiple game modes, accounts, achievements, seasonal progression, unlockable content and customizable displays.</p>

<p><strong>Latest Development Version: V1.3 SZN-2</strong><br>
 
  <a href="https://github.com/jaycharanDheekshadh/JDAKE-Snake-Game/releases/tag/V1.3">
    <img src="https://img.shields.io/badge/🐍%20V1.3%20SZN--2-LATEST%20RELEASE-blue?style=for-the-badge&logo=github" alt="JDAKE V1.3 SZN-2 Latest Release">
  </a><br>
</div>
</div>
<strong>Planned Release: December 6, 2026</strong></p>

<p><strong>Current Previous Stable Release: V1.2 ULTRA</strong></p>

<a href="https://github.com/jaycharanDheekshadh/JDAKE-Snake-Game/releases/tag/V1.2_ULTRA">
  <img src="https://img.shields.io/badge/V1.2%20ULTRA-Release%20Notes-blue?style=for-the-badge&logo=github" alt="V1.2 ULTRA Release Notes">
</a>

<hr>

<h2>🎮 About the Game</h2>

<p>JDAKE is more than just a classic Snake game. It includes multiple game modes, four unique worlds, boss battles, ranked competition, account management, unlockable rewards and extensive progression systems.</p>

<p>The game originally started on the Arduino Mega 2560 platform and later expanded to the ESP32 platform.</p>

<p>JDAKE V1.3 SZN-2 supports two separate ESP32 display editions: OLED Edition and TFT Edition.</p>

<h2>🖥️ Game Editions</h2>

<h3>1. OLED Edition</h3>

<ul>
<li>ESP32 Dev Module</li>
<li>128×64 SSD1306 OLED display</li>
<li>HW-504 joystick</li>
<li>Monochrome OLED interface</li>
<li>OLED-specific display rendering and themes</li>
</ul>

<h3>2. TFT Edition</h3>

<ul>
<li>ESP32 Dev Module</li>
<li>1.9-inch ST7789 TFT display</li>
<li>170×320 display resolution</li>
<li>HW-504 joystick</li>
<li>Full-colour graphics and interfaces</li>
<li>Colour-coded food, power-ups and world environments</li>
</ul>

<p><strong>Important:</strong> The OLED and TFT editions are maintained separately. Each edition has its own sketch, display driver, wiring configuration and interface.</p>

<h2>🌿 GitHub Development Branches</h2>

<p>JDAKE uses separate development branches for its display editions.</p>

<ul>
<li><strong>oled-edition:</strong> Contains the ESP32 OLED version.</li>
<li><strong>tft-edition:</strong> Contains the ESP32 TFT version.</li>
</ul>

<p>Display-specific changes are maintained in their respective branches to prevent the two editions from interfering with each other.</p>

<p>The main project repository is:</p>

<a href="https://github.com/jaycharanDheekshadh/JDAKE-Snake-Game">JDAKE Snake Game – GitHub Repository</a>

<h2>✨ Main Features</h2>

<ul>
<li>Multiple difficulty levels</li>
<li>Normal, World and Endless game modes</li>
<li>Champion Tournament (Ranked)</li>
<li>Boss Rush mode</li>
<li>Four unique game worlds</li>
<li>World boss battles</li>
<li>Multiple player accounts</li>
<li>Achievements and survival medals</li>
<li>Daily challenges and rewards</li>
<li>Secret quests</li>
<li>Snake skins and accessories</li>
<li>Player XP and level progression</li>
<li>Player Titles</li>
<li>Ranked protection and inactivity decay system</li>
<li>Statistics and progress tracking</li>
<li>EEPROM-based saving</li>
<li>Display customization</li>
<li>Tutorial and settings menus</li>
</ul>

<h2>🌍 Game Worlds</h2>

<p>JDAKE features four unique worlds:</p>

<ol>
<li><strong>Jungle Ruins</strong> – Explore ancient jungle environments.</li>
<li><strong>Desert</strong> – Survive the scorching desert.</li>
<li><strong>Neon City</strong> – Enter a futuristic neon environment.</li>
<li><strong>Space</strong> – Take the snake beyond Earth!</li>
</ol>

<p>Each world features its own environment, obstacles and boss encounters.</p>

<h2>⚔️ Game Modes</h2>

<ul>
<li><strong>Normal Mode:</strong> Classic Snake gameplay.</li>
<li><strong>World Mode:</strong> Explore worlds, overcome obstacles and defeat bosses.</li>
<li><strong>Endless Mode:</strong> Continue playing and aim for a high score.</li>
<li><strong>Champion Tournament:</strong> Compete through the ranked system and progress through different ranks.</li>
<li><strong>Boss Rush:</strong> Challenge all four world bosses in a continuous sequence.</li>
</ul>

<h2>🏆 Ranked System</h2>

<p>Champion Tournament features a competitive progression system using JRP (JDAKE Ranked Points).</p>

<ul>
<li>20 ranked levels</li>
<li>Rank promotion and demotion</li>
<li>Rank-specific animations and icons</li>
<li>JRP Shield protection</li>
<li>Ranked inactivity and Elo decay</li>
<li>Seasonal progression</li>
</ul>

<h2>🎖️ Achievements, Titles & Rewards</h2>

<p>Players can complete achievements, secret quests and special challenges to earn rewards.</p>

<p>The Player Titles system allows players to unlock and equip titles based on their accomplishments.</p>

<p>Other progression rewards include:</p>

<ul>
<li>Achievement rewards</li>
<li>Survival medals</li>
<li>Unlockable snake skins</li>
<li>Accessories</li>
<li>Daily rewards</li>
<li>Season-specific rewards</li>
</ul>

<h2>🐍 Snake Garage</h2>

<p>The Snake Garage allows players to customize their snake using available skins and accessories.</p>

<p>Some cosmetic items are connected to achievements, progression requirements and limited-time daily challenges.</p>

<h2>📅 Daily Challenges</h2>

<p>Daily challenges provide new objectives for players to complete.</p>

<p>Completing daily tasks can unlock temporary cosmetic rewards and special skins.</p>

<h2>👤 Account System</h2>

<p>JDAKE supports up to six local player accounts.</p>

<ul>
<li>Sign up and log in</li>
<li>Display name management</li>
<li>Password management</li>
<li>Individual player progression</li>
<li>Saved XP, achievements and cosmetics</li>
<li>Account-specific Player Titles</li>
</ul>

<h2>🔧 Current Hardware Requirements – ESP32 Editions</h2>

<ul>
<li>ESP32 Dev Module</li>
<li>SSD1306 OLED or ST7789 TFT display</li>
<li>HW-504 joystick module</li>
<li>Suitable jumper wires</li>
<li>USB data cable</li>
</ul>

<h2>🔌 ESP32 OLED Edition Connections</h2>

<h3>SSD1306 OLED – GM009605V4.3</h3>

<table>
<tr><th>OLED Pin</th><th>ESP32 Pin</th></tr>
<tr><td>GND</td><td>GND</td></tr>
<tr><td>VDD</td><td>3.3V</td></tr>
<tr><td>SCK (SCL)</td><td>GPIO 21</td></tr>
<tr><td>SDA</td><td>GPIO 23</td></tr>
</table>

<h3>HW-504 Joystick</h3>

<table>
<tr><th>Joystick Pin</th><th>ESP32 Pin</th></tr>
<tr><td>GND</td><td>GND</td></tr>
<tr><td>VCC</td><td>3.3V</td></tr>
<tr><td>VRX</td><td>GPIO 34</td></tr>
<tr><td>VRY</td><td>GPIO 35</td></tr>
<tr><td>SW</td><td>GPIO 27</td></tr>
</table>

<p><strong>I²C initialization:</strong></p>

<pre><code>Wire.begin(23, 21); // SDA, SCL</code></pre>

<h2>🔌 ESP32 TFT Edition Connections</h2>

<h3>1.9-inch ST7789 TFT – 170×320</h3>

<table>
<tr><th>TFT Pin</th><th>ESP32 Pin</th></tr>
<tr><td>GND</td><td>GND</td></tr>
<tr><td>VCC</td><td>3.3V</td></tr>
<tr><td>SCL (SPI Clock)</td><td>GPIO 18</td></tr>
<tr><td>SDA (SPI MOSI)</td><td>GPIO 23</td></tr>
<tr><td>RES</td><td>GPIO 25</td></tr>
<tr><td>DC</td><td>GPIO 14</td></tr>
<tr><td>CS</td><td>GPIO 13</td></tr>
<tr><td>BLK</td><td>3.3V</td></tr>
</table>

<p>The TFT uses SPI communication, not I²C.</p>

<h3>HW-504 Joystick</h3>

<p>The joystick uses the same ESP32 connections as the OLED Edition:</p>

<table>
<tr><th>Joystick Pin</th><th>ESP32 Pin</th></tr>
<tr><td>GND</td><td>GND</td></tr>
<tr><td>VCC</td><td>3.3V</td></tr>
<tr><td>VRX</td><td>GPIO 34</td></tr>
<tr><td>VRY</td><td>GPIO 35</td></tr>
<tr><td>SW</td><td>GPIO 27</td></tr>
</table>

<h2>🕹️ Legacy Hardware – Arduino Mega 2560</h2>

<p><strong>Important:</strong> The Arduino Mega 2560 was used by earlier JDAKE versions, including the original OLED-based hardware release. It is documented here for users of the older version.</p>

<p>The Mega 2560 is not the target board for the V1.3 SZN-2 ESP32 editions.</p>

<h3>Legacy OLED Connections</h3>

<table>
<tr><th>OLED Pin</th><th>Arduino Mega 2560</th></tr>
<tr><td>GND</td><td>GND</td></tr>
<tr><td>VDD</td><td>3.3V</td></tr>
<tr><td>SCK (SCL)</td><td>Pin 21</td></tr>
<tr><td>SDA</td><td>Pin 20</td></tr>
</table>

<h3>Legacy Joystick Connections</h3>

<table>
<tr><th>Joystick Pin</th><th>Arduino Mega 2560</th></tr>
<tr><td>GND</td><td>GND</td></tr>
<tr><td>VCC</td><td>5V</td></tr>
<tr><td>VRX</td><td>A0</td></tr>
<tr><td>VRY</td><td>A1</td></tr>
<tr><td>SW</td><td>Pin 2</td></tr>
</table>

<h2>💾 Save System</h2>

<p>JDAKE uses non-volatile storage to preserve supported player progress and settings.</p>

<ul>
<li>Player accounts</li>
<li>XP and progression</li>
<li>Achievements and rewards</li>
<li>Snake skins and accessories</li>
<li>Ranked progress and protection</li>
<li>Display settings and themes</li>
</ul>

<p>The ESP32 editions use EEPROM-compatible storage, while older Mega versions use the Arduino Mega's built-in EEPROM.</p>

<p><strong>Note:</strong> Progress is not automatically transferred between different hardware versions or editions. Back up important data before changing platforms or save layouts.</p>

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

<h3>V1.3 SZN-2 – Planned December 7, 2026</h3>

<ul>
<li>ESP32 platform support.</li>
<li>Separate OLED and TFT editions.</li>
<li>Champion Tournament Season 2.</li>
<li>Seasonal progression and rewards.</li>
<li>Player Titles system.</li>
<li>ST7789 TFT colour interface.</li>
<li>Colour-coded food and power-ups.</li>
<li>Distinct world environments.</li>
<li>Display-specific rendering improvements.</li>
</ul>

<h2>👨‍💻 Developer</h2>

<p><strong>Jaycharan Dheekshadh</strong></p>

<h2>❤️ Thank You!</h2>

<p>Thank you for visiting the official JDAKE Snake Game Wiki!</p>

<p>Have fun playing, exploring the worlds, completing challenges and climbing the ranked ladder.</p>

<p><strong>One game. Two display editions. Endless challenges. 🐍</strong></p>
