
<h1>🛠️ JDAKE Snake Game – Troubleshooting & FAQ</h1>

<p>
  Welcome to the official <strong>JDAKE V1.3 SZN-2 Troubleshooting Guide!</strong>
  This page covers common issues, possible causes and solutions for
  both ESP32 display editions and the legacy Arduino Mega 2560 edition.
</p>

<p>
  Topics include hardware connections, OLED and TFT displays,
  joystick input, USB drivers, Arduino IDE, gameplay, World Mode,
  Boss Rush, Ranked progression, accounts, saving, diagnostics
  and the new V1.3 systems.
</p>

<p>
  <strong>Current Version: V1.3 SZN-2</strong><br>
  <strong>Version Date: December 6, 2026</strong>
</p>

<hr>

<h2>🖥️ 1. Display Problems</h2>

<h3>OLED Edition – SSD1306</h3>

<h4>Q: My OLED screen is completely blank. What should I do?</h4>

<ul>
  <li>Check that OLED GND is connected to ESP32 GND.</li>
  <li>Check that OLED VDD is connected to 3.3V.</li>
  <li>Check SDA is connected to GPIO 23 and SCL to GPIO 21.</li>
  <li>Verify that the display address is <code>0x3C</code>.</li>
  <li>Make sure the display dimensions are set to 128 × 64.</li>
  <li>Make sure the Adafruit SSD1306 and Adafruit GFX libraries are installed.</li>
  <li>Confirm that the display initializes successfully in the sketch.</li>
  <li>Inspect the jumper wires and OLED connections for loose contacts.</li>
</ul>

<p>Check that I²C is initialized correctly:</p>

<pre><code>Wire.begin(23, 21); // SDA, SCL</code></pre>

<h4>Q: My OLED displays strange graphics or text.</h4>

<ul>
  <li>Check the display initialization code and I²C connections.</li>
  <li>Verify the display dimensions are 128 × 64.</li>
  <li>Check for incorrect drawing coordinates or text positions.</li>
  <li>Make sure the correct graphics libraries are installed.</li>
  <li>Check whether the sketch is using the correct display driver.</li>
  <li>Check whether a display buffer is being updated correctly.</li>
</ul>

<h4>Q: My OLED theme does not look different.</h4>

<ul>
  <li>Open Settings and check the selected OLED theme.</li>
  <li>Use the theme preview before saving your selection.</li>
  <li>Check OLED contrast if the display looks too faint or too dark.</li>
  <li>Remember that SSD1306 is a monochrome display. Themes change interface styling and contrast, not the display into a colour screen.</li>
  <li>Use Save and Exit to keep your changes.</li>
  <li>Cancel leaves unsaved changes unapplied.</li>
</ul>

<h4>Q: My OLED stops displaying anything after uploading a new sketch.</h4>

<ul>
  <li>Check whether the correct OLED edition was uploaded.</li>
  <li>Verify the ESP32 board and COM port selections.</li>
  <li>Check whether EEPROM initialization is succeeding.</li>
  <li>Verify that the display initialization occurs after EEPROM initialization.</li>
  <li>Check the Arduino IDE compilation and upload messages.</li>
</ul>

<hr>

<h3>TFT Edition – ST7789</h3>

<h4>Q: My TFT screen is completely blank.</h4>

<ul>
  <li>Check that TFT GND is connected to ESP32 GND.</li>
  <li>Check that TFT VCC is connected to 3.3V.</li>
  <li>Verify SPI SCL is connected to GPIO 18.</li>
  <li>Verify SPI SDA (MOSI) is connected to GPIO 23.</li>
  <li>Check RES is connected to GPIO 25.</li>
  <li>Check DC is connected to GPIO 14.</li>
  <li>Check CS is connected to GPIO 13.</li>
  <li>Check BLK is connected to 3.3V.</li>
  <li>Make sure the Adafruit ST7735/ST7789 and Adafruit GFX libraries are installed.</li>
  <li>Verify that the display is initialized using the correct dimensions.</li>
  <li>Check that the SPI communication settings match the TFT wiring.</li>
</ul>

<h4>Q: My TFT displays the wrong orientation or a cramped layout.</h4>

<ul>
  <li>Check that the display's native resolution is 170 × 320.</li>
  <li>Check the display rotation setting.</li>
  <li>The JDAKE TFT runtime uses landscape orientation at 320 × 170.</li>
  <li>Check text positions and drawing coordinates.</li>
  <li>Check whether any menu elements extend beyond the visible area.</li>
  <li>Report overlapping menus, clipped text or cramped screens as bugs.</li>
</ul>

<h4>Q: My TFT displays incorrect colours.</h4>

<ul>
  <li>Verify that the correct ST7789 driver is being used.</li>
  <li>Check the RGB565 colour definitions.</li>
  <li>Check whether the display initialization and rotation settings are correct.</li>
  <li>Run the TFT colour test to check the display's colour rendering.</li>
  <li>Inspect the display wiring and SPI communication.</li>
</ul>

<h4>Q: My TFT power-up visuals are incorrect.</h4>

<ul>
  <li><strong>Shield:</strong> Cyan visual indicator and protective barrier around the snake's head.</li>
  <li><strong>Slow Motion:</strong> Yellow visual indicator without a head barrier.</li>
  <li><strong>Double Points:</strong> Magenta visual indicator without a head barrier.</li>
  <li>Only Shield should display the protective barrier.</li>
  <li>The barrier should disappear when the Shield effect expires.</li>
  <li>If these behaviours are incorrect, report the issue with a screenshot or video.</li>
</ul>

<h4>Q: Can I connect the OLED and TFT simultaneously?</h4>

<p>
  The current OLED and TFT pin configurations are designed for
  separate editions. Both use GPIO 23 for different display
  communication signals. Do not connect both displays using the
  current wiring configurations without redesigning the connections
  and display initialization.
</p>

<hr>

<h2>🕹️ 2. Joystick Problems</h2>

<h3>Q: My joystick is not responding.</h3>

<h4>ESP32 OLED and TFT Editions</h4>

<ul>
  <li>Check VRX is connected to GPIO 34.</li>
  <li>Check VRY is connected to GPIO 35.</li>
  <li>Check the joystick button is connected to GPIO 27.</li>
  <li>Make sure joystick VCC is connected to 3.3V, not 5V.</li>
  <li>Verify that the joystick button uses <code>INPUT_PULLUP</code>.</li>
  <li>Inspect the joystick module and jumper wires for loose connections.</li>
  <li>Open Hardware Diagnostics and select Joystick Test.</li>
</ul>

<h4>Legacy Arduino Mega 2560 Edition</h4>

<ul>
  <li>Check VRX is connected to A0.</li>
  <li>Check VRY is connected to A1.</li>
  <li>Check the joystick button is connected to digital pin 2.</li>
  <li>Check joystick VCC is connected to 5V.</li>
  <li>Inspect the joystick module and jumper wires for loose connections.</li>
</ul>

<h3>Q: My snake moves in the wrong direction.</h3>

<ul>
  <li>Check the joystick direction mapping in the sketch.</li>
  <li>Verify the analog input readings.</li>
  <li>Check the direction thresholds and confirm that joystick axes are mapped correctly.</li>
  <li>The ESP32 sketch uses 12-bit analog readings from 0 to 4095.</li>
  <li>The Arduino Mega 2560 uses 10-bit analog readings from 0 to 1023.</li>
  <li>Adjust the direction mapping if the joystick feels inverted.</li>
</ul>

<h3>Q: What are the default ESP32 joystick thresholds?</h3>

<p>The V1.3 ESP32 sketches use these thresholds:</p>

<pre><code>#define JOYSTICK_LOW 1400
#define JOYSTICK_HIGH 2600</code></pre>

<p>
  Values below or above these thresholds determine the directional
  input. Values between the thresholds represent the joystick's
  neutral region.
</p>

<h3>Q: My joystick moves without touching it.</h3>

<ul>
  <li>Check the joystick's resting analog values.</li>
  <li>Inspect the joystick's mechanical centering.</li>
  <li>Check the ground and 3.3V connections.</li>
  <li>Use Hardware Diagnostics to observe VRX and VRY values.</li>
  <li>Check whether the analog thresholds need calibration.</li>
</ul>

<hr>

<h2>🔌 3. ESP32 USB and Driver Problems</h2>

<h3>Q: Arduino IDE shows no ports discovered.</h3>

<ul>
  <li>Check that the ESP32 is connected using a working USB data cable.</li>
  <li>Try another USB port on the computer.</li>
  <li>Open Windows Device Manager and check whether a new device appears when the ESP32 is connected.</li>
  <li>Look under Ports (COM &amp; LPT) and Other devices.</li>
  <li>Check whether the board requires a USB-to-serial driver.</li>
  <li>Identify the USB-to-serial chip before installing its driver.</li>
</ul>

<h3>Q: Which USB driver does my ESP32 need?</h3>

<p>
  The required driver depends on the USB-to-serial chip fitted
  to the particular development board.
</p>

<ul>
  <li><strong>CP210x:</strong> Use the Silicon Labs CP210x USB-to-UART driver.</li>
  <li><strong>CH340:</strong> Use the WCH CH340 USB serial driver.</li>
</ul>

<p>
  Not every ESP32 board uses the same USB-to-serial chip.
  Check the chip marking or Windows Hardware IDs before installing
  a driver.
</p>

<p>Common Windows hardware identifiers:</p>

<ul>
  <li><code>VID_10C4</code> – commonly identifies CP210x devices.</li>
  <li><code>VID_1A86</code> – commonly identifies CH340 devices.</li>
</ul>

<p>
  Download drivers from the official Silicon Labs or WCH websites.
  Avoid installing unrelated or unverified driver packages.
</p>

<h3>Q: My ESP32 is connected, but no COM port appears.</h3>

<ul>
  <li>Check the USB data cable.</li>
  <li>Check the correct USB-to-serial driver.</li>
  <li>Disconnect and reconnect the ESP32 after driver installation.</li>
  <li>Restart Windows if required by the driver installer.</li>
  <li>Recheck Device Manager for a new COM port.</li>
  <li>Close other programs that may be using the serial port.</li>
</ul>

<h3>Q: Arduino IDE cannot upload to my ESP32.</h3>

<ul>
  <li>Select <strong>ESP32 Dev Module</strong> in the Arduino IDE board menu.</li>
  <li>Select the correct COM port.</li>
  <li>Check the USB data cable and USB-to-serial driver.</li>
  <li>Make sure the ESP32 board package by Espressif Systems is installed.</li>
  <li>Check the upload speed and other board settings.</li>
  <li>Read the upload log for the exact error message.</li>
</ul>

<h3>Q: The upload gets stuck while connecting.</h3>

<ul>
  <li>Make sure the correct COM port is selected.</li>
  <li>Disconnect other devices that may interfere with the serial connection.</li>
  <li>Try another USB data cable.</li>
  <li>Try holding the ESP32 BOOT button while the IDE attempts to connect, if your development board requires manual boot mode.</li>
  <li>Release BOOT when the upload begins.</li>
  <li>Inspect the exact esptool error message.</li>
</ul>

<hr>

<h2>💾 4. EEPROM, Accounts and Saving Problems</h2>

<h3>Q: My high scores or progress are not saving.</h3>

<ul>
  <li>Check the EEPROM read and write functions.</li>
  <li>Verify that EEPROM addresses do not overlap.</li>
  <li>Check whether the relevant save function is called after data changes.</li>
  <li>Make sure the board is not being reset or powered off while a save operation is taking place.</li>
  <li>Confirm that the correct account is active.</li>
  <li>Check whether EEPROM initialization succeeds.</li>
  <li>Verify that ESP32 modifications are committed to flash.</li>
</ul>

<h3>Q: Does ESP32 use the same EEPROM system as Arduino Mega?</h3>

<p>
  No. The Arduino Mega 2560 has built-in EEPROM, while ESP32
  uses EEPROM-compatible storage emulation in flash memory.
</p>

<p>ESP32 EEPROM initialization uses:</p>

<pre><code>EEPROM.begin(3072);</code></pre>

<p>
  After modifying data, the application must commit the changes
  to flash storage using:
</p>

<pre><code>EEPROM.commit();</code></pre>

<p>
  JDAKE uses EEPROM helper functions to track modified data
  and manage commits.
</p>

<h3>Q: My Hardware Diagnostics Storage Check shows 2048 bytes. Is that the actual storage size?</h3>

<p>
  There is a known display-label mismatch in the current V1.3
  diagnostic screen.
</p>

<ul>
  <li>The actual EEPROM-compatible allocation in the sketch is <strong>3072 bytes</strong>.</li>
  <li>The Storage Check screen currently displays <code>SIZE: 2048 BYTES</code>.</li>
  <li>The displayed 2048-byte label is outdated and does not represent the configured allocation.</li>
  <li>The Storage Check performs a read-access check and does not intentionally modify player save data.</li>
</ul>

<p>
  This is a diagnostic text issue, not evidence that the storage
  allocation is only 2048 bytes. The label should be corrected
  in a future firmware update.
</p>

<h3>Q: My selected snake skin or accessory resets after restarting.</h3>

<ul>
  <li>Check whether the selected skin or accessory is written to persistent storage.</li>
  <li>Verify that the same account data address is used when saving and loading.</li>
  <li>Check that the selected style value is within the valid range supported by the sketch.</li>
  <li>For ESP32, verify that the save operation is committed.</li>
  <li>Check whether the selected cosmetic is permanent or a temporary Daily Task reward.</li>
</ul>

<h3>Q: My progress appears to have reset or I cannot see another account's progress.</h3>

<ul>
  <li>Confirm that you are logged into the correct local account.</li>
  <li>JDAKE supports up to six local accounts with separate supported progression.</li>
  <li>Check the storage initialization and validation logic if saved data is missing.</li>
  <li>Avoid uploading sketches that intentionally reset saved data.</li>
  <li>Back up important progress before changing versions or storage layouts.</li>
  <li>Progress is stored locally. It is not automatically synchronized to the cloud.</li>
</ul>

<h3>Q: Will my Arduino Mega progress automatically transfer to ESP32?</h3>

<p>
  No. Progress is not automatically transferred between the
  legacy Arduino Mega edition and the ESP32 editions. Their storage
  implementations and save layouts are different.
</p>

<hr>

<h2>🎮 5. Gameplay and Game Mode Problems</h2>

<h3>Q: My game freezes during gameplay.</h3>

<ul>
  <li>Check for blocking delays in the game loop.</li>
  <li>Inspect joystick input processing.</li>
  <li>Check array boundaries and snake length limits.</li>
  <li>Review memory usage and avoid unnecessary dynamic memory allocation.</li>
  <li>Check display rendering operations for excessive blocking updates.</li>
  <li>Use Hardware Diagnostics to inspect joystick and memory status.</li>
</ul>

<h3>Q: Food does not appear correctly.</h3>

<ul>
  <li>Check the food spawning function.</li>
  <li>Verify that food coordinates are inside the game board.</li>
  <li>Check whether food spawning avoids occupied snake positions and obstacles.</li>
  <li>For the TFT Edition, check food colour and shape rendering.</li>
  <li>Verify that the food type is within its supported range.</li>
</ul>

<h3>Q: Power-ups are not working.</h3>

<ul>
  <li>Check power-up spawning conditions in modes where power-ups are allowed.</li>
  <li>Verify pickup collision detection.</li>
  <li>Check effect duration and expiration logic.</li>
  <li>Remember that power-ups are disabled in Champion Tournament Ranked matches.</li>
  <li>For TFT, verify that each power-up displays its correct indicator.</li>
</ul>

<h3>Q: My Power-Up disappears before I collect it.</h3>

<p>
  Power-up objects remain on the game board for approximately
  <strong>9 seconds</strong> before disappearing.
</p>

<p>
  Once collected, the active effect lasts approximately
  <strong>8 seconds</strong>.
</p>

<h3>Q: The Shield barrier does not appear correctly.</h3>

<ul>
  <li>Verify that the regular Shield power-up is active.</li>
  <li>Only Shield should display the protective barrier around the snake's head.</li>
  <li>Slow Motion and Double Points must not display the barrier.</li>
  <li>Check that the barrier disappears when Shield expires.</li>
  <li>If the problem continues, report it with a screenshot or video.</li>
</ul>

<h3>Q: What should I check if World Mode is not progressing?</h3>

<ul>
  <li>Check the unlock requirement for the selected world.</li>
  <li>Confirm that the required difficulty progress has been saved.</li>
  <li>Check whether the active account has the required world completion data.</li>
  <li>Explore the selected world and overcome its obstacles.</li>
  <li>Reach the boss encounter and defeat the boss.</li>
  <li>Confirm that the victory screen appears after defeating the boss.</li>
</ul>

<h3>Q: Endless Mode does not seem to have an ending. Is this a bug?</h3>

<p>
  No. Endless Mode is designed for continued survival and
  score improvement rather than normal world-by-world progression.
  Try to beat your own high score.
</p>

<hr>

<h2>🌍 6. World Mode and World Unlock Problems</h2>

<h3>Q: Why is Desert locked?</h3>

<p>
  Desert unlocks after collecting <strong>100 lifetime foods</strong>.
  Previously saved Desert completion also counts toward its unlock state.
</p>

<h3>Q: Why is Neon City locked?</h3>

<p>
  Neon City requires a Normal difficulty clear or an eligible saved
  Normal high score of at least 100.
</p>

<h3>Q: Why is Space locked?</h3>

<p>
  Space requires a Hard difficulty clear or an eligible saved
  Hard high score of at least 100.
</p>

<h3>Q: Why is Abyssal Depths locked?</h3>

<p>
  Abyssal Depths is World 5. It unlocks after completing all
  four original core worlds.
</p>

<p>The original four worlds are:</p>

<ol>
  <li>Jungle Ruins</li>
  <li>Desert</li>
  <li>Neon City</li>
  <li>Space</li>
</ol>

<p>
  Simply unlocking the original worlds is not enough.
  You must defeat their bosses and save all four completion records.
</p>

<h3>Q: My world shows as cleared, but the next world remains locked.</h3>

<ul>
  <li>Check that the boss victory screen appeared.</li>
  <li>Confirm that the correct local account is active.</li>
  <li>Check whether the world completion flag was successfully saved.</li>
  <li>Reopen World Mode and review the completed-world counter.</li>
  <li>If the world remains locked, report the issue with the affected world and account details.</li>
</ul>

<h3>Q: How many worlds does JDAKE V1.3 SZN-2 have?</h3>

<p>JDAKE contains five worlds:</p>

<table>
<thead>
<tr><th>World</th><th>Environment</th></tr>
</thead>
<tbody>
<tr><td>1. Jungle Ruins</td><td>Ancient jungle</td></tr>
<tr><td>2. Desert</td><td>Scorching desert</td></tr>
<tr><td>3. Neon City</td><td>Futuristic neon city</td></tr>
<tr><td>4. Space</td><td>Cosmic environment</td></tr>
<tr><td>5. Abyssal Depths</td><td>Underwater environment</td></tr>
</tbody>
</table>

<hr>

<h2>🌊 7. Abyssal Depths and Leviathan Problems</h2>

<h3>Q: Why is World 5 not appearing?</h3>

<ul>
  <li>Check whether all four original worlds have been completed.</li>
  <li>Check the World Completion counter.</li>
  <li>Make sure the active account has saved all four completion flags.</li>
  <li>Check that the correct five-world sketch has been uploaded.</li>
  <li>Restart the game and check World Mode again.</li>
</ul>

<h3>Q: Why does Abyssal Leviathan have more health than the other bosses?</h3>

<p>
  This is intentional. The original four world bosses have
  <strong>8 HP</strong> each, while Abyssal Leviathan has
  <strong>20 HP</strong>.
</p>

<h3>Q: Abyssal Leviathan is appearing with only 8 HP. Is that correct?</h3>

<p>
  No. In the V1.3 five-world implementation, Abyssal Leviathan
  should have 20 HP in both World Mode and Boss Rush.
</p>

<ul>
  <li>Check that World 5 is selected correctly.</li>
  <li>Check that the correct V1.3 sketch is uploaded.</li>
  <li>Verify that the fifth Boss Rush stage uses the Abyssal boss configuration.</li>
  <li>Report the issue if its health remains incorrect.</li>
</ul>

<h3>Q: The Abyssal Depths environment does not look different.</h3>

<ul>
  <li>Check that World 5 is actually selected.</li>
  <li>Check the TFT world palette and environment-rendering functions.</li>
  <li>Check the OLED environment drawing functions if using the monochrome edition.</li>
  <li>Inspect whether the environment effects are being drawn behind the game objects.</li>
  <li>Report missing coral, bubbles, pressure-vent or background visuals as bugs.</li>
</ul>

<hr>

<h2>⚔️ 8. Boss Rush Problems</h2>

<h3>Q: Why is Boss Rush locked?</h3>

<p>
  Boss Rush unlocks after defeating the bosses in all four original
  worlds: Jungle Ruins, Desert, Neon City and Space.
</p>

<p>
  Unlocking or entering the worlds alone is not enough.
  Their boss encounters must be completed and their progression saved.
</p>

<h3>Q: How many stages should Boss Rush have?</h3>

<p>
  The corrected JDAKE V1.3 SZN-2 Boss Rush implementation
  contains <strong>five stages</strong>.
</p>

<table>
<thead>
<tr><th>Stage</th><th>Boss</th><th>Health</th></tr>
</thead>
<tbody>
<tr><td>1/5</td><td>Jungle Boss</td><td>8 HP</td></tr>
<tr><td>2/5</td><td>Desert Boss</td><td>8 HP</td></tr>
<tr><td>3/5</td><td>Neon Boss</td><td>8 HP</td></tr>
<tr><td>4/5</td><td>Space Boss</td><td>8 HP</td></tr>
<tr><td>5/5</td><td>Abyssal Leviathan</td><td>20 HP</td></tr>
</tbody>
</table>

<h3>Q: My Boss Rush only shows four stages. Where is the fifth boss?</h3>

<p>
  Check which sketch you uploaded.
</p>

<p>
  The earlier <code>ALL_FEATURES</code> baseline sketches have
  a four-stage Boss Rush configuration. The corrected
  <code>FIVE_STAGE_BOSS_RUSH</code> sketches contain the fifth stage.
</p>

<p><strong>Corrected OLED Edition:</strong></p>

<pre><code>JDAKE_V1.3_SZN2_ESP32_OLED_FIVE_STAGE_BOSS_RUSH.ino</code></pre>

<p><strong>Corrected TFT Edition:</strong></p>

<pre><code>JDAKE_V1.3_SZN2_ESP32_TFT_FIVE_STAGE_BOSS_RUSH.ino</code></pre>

<p>
  To verify the configuration, check that the sketch contains:
</p>

<pre><code>const byte BOSS_RUSH_STAGE_COUNT = 5;</code></pre>

<p>
  Also verify that the boss array contains five entries,
  ending with <code>LEVIATHAN</code>.
</p>

<h3>Q: Why does Boss Rush start with the Jungle Boss?</h3>

<p>
  Boss Rush always starts at Stage 1. The Jungle Boss is the first
  encounter in the continuous five-stage sequence.
</p>

<h3>Q: Why does the next boss appear immediately after defeating the previous boss?</h3>

<p>
  This is intentional. Boss Rush is a standalone sequence.
  After each boss is defeated, JDAKE resets the boss encounter
  and starts the next stage without repeating normal world exploration.
</p>

<h3>Q: Why do I get three lives for every boss?</h3>

<p>
  Each Boss Rush stage begins with three lives.
  After defeating a boss, the next encounter starts with another
  set of three lives.
</p>

<h3>Q: Why did my Boss Rush attempt restart?</h3>

<ul>
  <li>Each boss encounter starts with three lives.</li>
  <li>If all three lives are lost during a boss encounter, the full Boss Rush attempt resets.</li>
  <li>The next attempt begins again at Stage 1 with the Jungle Boss.</li>
  <li>Previously defeated bosses do not remain cleared after a failed attempt.</li>
  <li>Boss Rush attempt progress is intentionally not stored as a suspended run.</li>
</ul>

<h3>Q: Why does the final Boss Rush stage have more HP?</h3>

<p>
  The final encounter is Abyssal Leviathan. It has 20 HP,
  while the original four Boss Rush bosses each have 8 HP.
</p>

<h3>Q: Why are boss attacks becoming more aggressive?</h3>

<p>
  Boss attack intensity increases as the boss loses health.
  Attack phases are selected according to the remaining boss health.
</p>

<p>Attack variants include:</p>

<ul>
  <li>Horizontal beam attacks.</li>
  <li>Vertical beam attacks.</li>
  <li>Targeted-area attacks.</li>
</ul>

<p>
  Warning indicators appear before attack impact. Watch the
  danger area and move away before the attack reaches the snake.
</p>

<h3>Q: I defeated all five Boss Rush bosses, but I did not receive the reward.</h3>

<ul>
  <li>Complete all five boss encounters in one successful attempt.</li>
  <li>Check that the final victory screen appears.</li>
  <li>Confirm that you are using the account that completed the challenge.</li>
  <li>Check the accessory collection for RUSH CROWN.</li>
  <li>The first successful completion awards 100 bonus Player XP per account.</li>
  <li>The 100 XP bonus is not awarded repeatedly on later completions.</li>
</ul>

<hr>

<h2>🏆 9. Champion Tournament Ranked Problems</h2>

<h3>Q: Why do only 1-point apples appear in Ranked?</h3>

<p>
  This is intentional. Champion Tournament uses fixed restrictions:
  only standard 1-point apples can spawn. The 5-point and 10-point
  apples are disabled, and power-ups do not spawn in Ranked.
</p>

<h3>Q: Why does a Ranked round require 10 points?</h3>

<p>
  Each Ranked round requires <strong>10 points</strong> to clear.
  With only standard 1-point apples available, the player must
  collect ten points to complete the round.
</p>

<h3>Q: What happens when I fail a Ranked round?</h3>

<ul>
  <li>The Tournament round counter returns to Round 1.</li>
  <li>A JRP penalty is determined by the current rank.</li>
  <li>The JRP Shield may block one failed-round JRP deduction if an eligible charge is available.</li>
  <li>JRP cannot fall below zero.</li>
  <li>The rank is recalculated after a penalty.</li>
</ul>

<h3>Q: Why can I not use my JRP Shield?</h3>

<ul>
  <li>The JRP Shield is available below Gold I.</li>
  <li>Only one charge can be stored at a time.</li>
  <li>After a charge is used, it recharges after two hours of powered-on time.</li>
  <li>The JRP Shield protects against one failed-round JRP deduction.</li>
  <li>It does not protect against Elo Decay.</li>
</ul>

<h3>Q: Why did my JRP decrease while I was inactive?</h3>

<ul>
  <li>Elo Decay applies at Gold I and above.</li>
  <li>After every two hours of Ranked inactivity, 100 JRP is deducted.</li>
  <li>A warning appears 15 minutes before the next deduction.</li>
  <li>Playing a Ranked round resets the inactivity timer.</li>
  <li>The timer counts powered-on time. Time while the board is switched off is not counted.</li>
  <li>JRP cannot fall below zero.</li>
</ul>

<h3>Q: My rank icon or rank-up animation did not appear.</h3>

<ul>
  <li>Check that your JRP reached the next rank requirement.</li>
  <li>Check the Ranked Results screen.</li>
  <li>Check the Ranked Statistics display.</li>
  <li>ARCHNEMESIS has its own special promotion animation.</li>
  <li>For TFT, check that the rank icon and colour rendering are displaying correctly.</li>
  <li>If the issue continues, report your rank, JRP total and the visible behaviour.</li>
</ul>

<h3>Q: Where can I see my Ranked records?</h3>

<p>
  Open the Ranked Record Book through Settings.
  It records Season peak JRP, total wins, best win streak,
  current win streak and Ranked failures.
</p>

<h3>Q: My Ranked Record Book is empty.</h3>

<ul>
  <li>Check that you are using the correct account.</li>
  <li>Make sure the ESP32 EEPROM system initialized successfully.</li>
  <li>Check the Ranked record magic value and checksum validation.</li>
  <li>Verify the latest Ranked Record Book implementation has been uploaded.</li>
</ul>

<hr>

<h2>📅 10. Season 2 and Player Titles Problems</h2>

<h3>Q: Why did my rank reset to Bronze I?</h3>

<p>
  Season 2 introduces a new Ranked progression cycle.
  Eligible accounts are reset to Bronze I at the beginning
  of Season 2. The migration is intended to happen only once
  per account.
</p>

<h3>Q: Why did I not receive the Season 1 legacy title?</h3>

<ul>
  <li>The legacy reward is for accounts that reached ARCHNEMESIS during Season 1.</li>
  <li>Eligibility must have been recorded before the Season 2 reset.</li>
  <li>Confirm that you are using the eligible account.</li>
  <li>The reward is awarded only once per eligible account.</li>
</ul>

<h3>Q: Why did a newly unlocked Player Title not automatically appear as equipped?</h3>

<p>
  This is intentional. Unlocking a Player Title does not automatically
  replace the currently equipped title. Open Account Settings and
  manually equip the available title.
</p>

<h3>Q: Why is SZN-2 ARCHNEMESIS not available?</h3>

<p>
  The SZN-2 ARCHNEMESIS title is reserved for a future version,
  V1.6 SZN-3. It is not an available V1.3 SZN-2 title.
</p>

<h3>Q: Why does my Season 2 peak rank not match my current rank?</h3>

<p>
  The Season 2 peak rank tracks the highest rank reached during
  the current season. It is a historical record and does not
  have to match the player's current rank.
</p>

<hr>

<h2>👤 11. Account System Problems</h2>

<h3>Q: I cannot create another account.</h3>

<p>
  JDAKE supports a maximum of six local player accounts.
  If all six account slots are occupied, another account
  cannot be created until an available slot exists.
</p>

<h3>Q: I cannot log into my account.</h3>

<ul>
  <li>Check the username entered during login.</li>
  <li>Check the password.</li>
  <li>Confirm that the account exists on the same ESP32 board.</li>
  <li>Check whether the account directory and EEPROM records are valid.</li>
  <li>Do not upload an account-resetting sketch when trying to recover a login issue.</li>
</ul>

<h3>Q: Can I change my account display name?</h3>

<p>
  Yes. Open Account Settings and use the display-name management option.
</p>

<h3>Q: Can I change my account password?</h3>

<p>
  Yes. Open Account Settings and use the password management option.
</p>

<h3>Q: Are my accounts online?</h3>

<p>
  No. JDAKE uses local accounts stored on the ESP32.
  They do not provide online authentication or automatic cloud backup.
</p>

<hr>

<h2>⭐ 12. Player XP and Level Problems</h2>

<h3>Q: Why am I not earning Player XP?</h3>

<ul>
  <li>Practice runs do not award Player XP.</li>
  <li>Collecting food awards +2 XP.</li>
  <li>Collecting a power-up awards +3 XP.</li>
  <li>Defeating a World boss awards +20 XP.</li>
  <li>Defeating a Boss Rush boss awards +20 XP.</li>
  <li>Completing an eligible run awards +5 XP.</li>
  <li>The first successful Boss Rush completion awards an additional 100 XP bonus per account.</li>
  <li>Check that you are using the account whose XP progress you expect to increase.</li>
</ul>

<h3>Q: Why is Golden Snake still locked?</h3>

<p>
  Golden Snake unlocks at <strong>Player Level 10</strong>.
  This is the permanent Player Level progression system,
  not the in-run game level or Champion Tournament rank.
</p>

<h3>Q: Why does my Player Level or XP look different on another account?</h3>

<p>
  Player XP and Player Level are saved separately for each local account.
  Log into the account whose progression you want to view.
</p>

<hr>

<h2>🧑 13. Player Showcase Problems</h2>

<h3>Q: What is the Player Showcase?</h3>

<p>
  Player Showcase is a profile screen for the active local account.
  It displays player identity, Player Level, XP progress,
  equipped cosmetics, achievements and completed worlds.
</p>

<h3>Q: Why is my Player Showcase showing different information?</h3>

<ul>
  <li>Check that the correct account is active.</li>
  <li>Check whether Player XP has been saved.</li>
  <li>Check whether the selected snake skin and accessory were saved.</li>
  <li>Check whether achievements and world completion flags were loaded correctly.</li>
</ul>

<h3>Q: How do I change Showcase pages?</h3>

<p>
  Use the joystick's horizontal direction to switch between
  the two Player Showcase pages. Press the joystick button
  to return to the previous menu.
</p>

<hr>

<h2>💾 14. Save &amp; Resume Problems</h2>

<h3>Q: Why is CONTINUE RUN not appearing?</h3>

<ul>
  <li>Make sure you are logged into the same account that saved the run.</li>
  <li>Save &amp; Resume supports eligible Normal and Endless runs only.</li>
  <li>Practice runs cannot be saved.</li>
  <li>Ranked runs cannot be saved.</li>
  <li>World Mode runs cannot be saved.</li>
  <li>Boss Rush runs cannot be saved.</li>
  <li>Check whether a valid suspended-run record exists.</li>
  <li>Check that EEPROM initialization was successful.</li>
</ul>

<h3>Q: Why did my saved run disappear?</h3>

<p>
  Starting a new game clears the previous suspended-run checkpoint.
  A successfully restored checkpoint is also consumed to prevent
  repeatedly loading the same saved run.
</p>

<ul>
  <li>Check whether you started a new run after saving.</li>
  <li>Check whether you have changed accounts.</li>
  <li>Check whether the suspended-run record passed its checksum validation.</li>
  <li>Check whether an incompatible sketch version was uploaded.</li>
</ul>

<h3>Q: My Save &amp; Quit operation failed.</h3>

<ul>
  <li>Verify that the selected mode is Normal or Endless.</li>
  <li>Confirm that Practice Mode is disabled.</li>
  <li>Check EEPROM initialization.</li>
  <li>Check whether enough storage space is available within the configured EEPROM allocation.</li>
  <li>Inspect the serial and compilation logs if the problem continues.</li>
</ul>

<h3>Q: Why does the restored run have no active Shield or other power-up effect?</h3>

<p>
  This is intentional. Active power-up effects and on-board
  power-up objects are cleared when a suspended run is restored.
  Core run information, including snake positions, score and
  combo values, is restored separately.
</p>

<h3>Q: Why can I not save Boss Rush progress?</h3>

<p>
  Boss Rush is intentionally excluded from Save &amp; Resume.
  The entire five-stage sequence must be completed in one attempt.
  A failed Boss Rush attempt starts again at Stage 1.
</p>

<hr>

<h2>📊 15. Run Recap Problems</h2>

<h3>Q: What is Run Recap?</h3>

<p>
  Run Recap stores information about the player's latest recorded run.
</p>

<p>It includes:</p>

<ul>
  <li>Game mode</li>
  <li>Difficulty</li>
  <li>Final score</li>
  <li>Food collected</li>
  <li>Best combo</li>
  <li>Power-ups collected</li>
  <li>Elapsed active time</li>
  <li>XP earned</li>
</ul>

<h3>Q: My Run Recap says NO COMPLETED RUN.</h3>

<ul>
  <li>Play and complete an eligible run first.</li>
  <li>Check that the active account is correct.</li>
  <li>Check whether the EEPROM Run Recap record is valid.</li>
  <li>Check that the current sketch includes the Run Recap feature.</li>
</ul>

<h3>Q: My Run Recap has the wrong statistics.</h3>

<ul>
  <li>Check that the previous run was completed correctly.</li>
  <li>Confirm that you are viewing the same account.</li>
  <li>Check the Run Recap capture and save functions.</li>
  <li>Verify that the stored record passed its checksum validation.</li>
</ul>

<h3>Q: How many Run Recap pages are available?</h3>

<p>There are three pages:</p>

<ol>
  <li><strong>Page 1:</strong> Mode, score and food collected.</li>
  <li><strong>Page 2:</strong> Best combo, power-ups collected and elapsed time.</li>
  <li><strong>Page 3:</strong> XP earned, difficulty and saved progression information.</li>
</ol>

<p>
  Use the joystick horizontally to switch pages and press
  the joystick button to return.
</p>

<hr>

<h2>🧪 16. Hardware Diagnostics Problems</h2>

<p>
  V1.3 SZN-2 includes a dedicated Hardware Diagnostics menu.
  It provides four diagnostic tests.
</p>

<h3>1. Joystick Test</h3>

<p>
  Displays live joystick input information:
</p>

<ul>
  <li>VRX analog reading.</li>
  <li>VRY analog reading.</li>
  <li>Joystick button state.</li>
</ul>

<p>
  The button state is displayed as PRESSED or OPEN.
</p>

<h4>Q: The joystick readings are not changing.</h4>

<ul>
  <li>Check the joystick wiring.</li>
  <li>Check GPIO 34 and GPIO 35.</li>
  <li>Check that joystick power is 3.3V.</li>
  <li>Inspect the analog values using the diagnostic screen.</li>
</ul>

<h3>2. Display Test</h3>

<p><strong>OLED Edition:</strong></p>

<ul>
  <li>Monochrome rectangular patterns.</li>
  <li>Lines and geometric shapes.</li>
  <li>SSD1306 pixel rendering checks.</li>
</ul>

<p><strong>TFT Edition:</strong></p>

<ul>
  <li>Red colour test.</li>
  <li>Green colour test.</li>
  <li>Blue colour test.</li>
  <li>White colour test.</li>
</ul>

<h4>Q: My display test is incorrect.</h4>

<ul>
  <li>Verify that the correct edition was uploaded.</li>
  <li>Check the display wiring.</li>
  <li>Check the display driver.</li>
  <li>Check the TFT rotation or OLED initialization settings.</li>
  <li>Report missing colours or graphics with a photograph.</li>
</ul>

<h3>3. Storage Check</h3>

<p>
  The Storage Check verifies EEPROM initialization status
  and performs a read-access check.
</p>

<p>
  It is designed to be non-destructive and does not intentionally
  change player save data.
</p>

<h4>Q: Storage Check shows EEPROM ERROR.</h4>

<ul>
  <li>Check that the ESP32 EEPROM initialization succeeds.</li>
  <li>Verify that the board has sufficient flash storage.</li>
  <li>Check that the selected board and partition settings are appropriate.</li>
  <li>Check whether the sketch has been uploaded correctly.</li>
</ul>

<h4>Q: Storage Check says READ ACCESS: OK, but my progress is not saving.</h4>

<p>
  The diagnostic performs a read-access check. It does not perform
  a destructive write test. Therefore, READ ACCESS: OK alone does
  not guarantee that every save operation is succeeding.
</p>

<p>
  Check the relevant save functions and EEPROM commit operations.
</p>

<h4>Q: Why does Storage Check say 2048 BYTES?</h4>

<p>
  The current diagnostic display contains an outdated size label.
  The actual V1.3 sketch initializes EEPROM-compatible storage
  with <strong>3072 bytes</strong>. The displayed 2048-byte
  label should be corrected in a later firmware revision.
</p>

<h3>4. Memory Status</h3>

<p>
  Memory Status displays ESP32 heap information, including:
</p>

<ul>
  <li>Free heap.</li>
  <li>Total heap.</li>
  <li>Calculated heap usage percentage.</li>
</ul>

<h4>Q: My free heap is low.</h4>

<ul>
  <li>Check large global arrays and static buffers.</li>
  <li>Inspect display rendering buffers.</li>
  <li>Avoid unnecessary memory allocation.</li>
  <li>Check for memory fragmentation.</li>
  <li>Review repeated string and graphics allocations.</li>
  <li>Use efficient drawing operations.</li>
</ul>

<hr>

<h2>🚀 17. Custom Startup Screen Problems</h2>

<h3>Q: Why can I only select JDAKE Classic?</h3>

<p>
  The other startup screens require specific account progression
  before they become available.
</p>

<table>
<thead>
<tr><th>Startup Screen</th><th>Unlock Requirement</th></tr>
</thead>
<tbody>
<tr><td>JDAKE Classic</td><td>Available by default</td></tr>
<tr><td>Neon Arcade</td><td>Reach Player Level 3</td></tr>
<tr><td>Retro Pixel</td><td>Unlock 5 achievements</td></tr>
<tr><td>Cosmic</td><td>Complete all 5 worlds</td></tr>
<tr><td>SZN-2 Special</td><td>Reach Season 2 ARCHNEMESIS peak rank</td></tr>
</tbody>
</table>

<h3>Q: Why does a startup screen still show LOCKED?</h3>

<ul>
  <li>Check the relevant Player Level, achievements, world completion or Ranked peak requirement.</li>
  <li>Confirm that the correct account is active.</li>
  <li>Check whether progression has been saved.</li>
  <li>Reopen Startup Screen settings after completing the requirement.</li>
  <li>Verify the startup unlock mask and record validation if the screen remains locked.</li>
</ul>

<h3>Q: My selected startup screen resets to Classic.</h3>

<ul>
  <li>Check that the selected startup screen is unlocked.</li>
  <li>Use Save and Exit after selecting the screen.</li>
  <li>Check the account-specific startup preferences.</li>
  <li>Check EEPROM initialization and commit operations.</li>
  <li>Verify the startup-screen record checksum.</li>
</ul>

<hr>

<h2>📅 18. Daily Challenge Problems</h2>

<h3>Q: My daily tasks are not progressing.</h3>

<ul>
  <li>Make sure the correct local account is active.</li>
  <li>Check the task requirements.</li>
  <li>Collect food for food-related tasks.</li>
  <li>Collect power-ups for power-up tasks.</li>
  <li>Reach the required combo tier for the combo task.</li>
  <li>Check whether the task is already marked as complete.</li>
</ul>

<h3>Q: Why did my Daily Tasks reset?</h3>

<p>
  Daily challenges use a period of <strong>86,400,000 milliseconds</strong>,
  equivalent to 24 hours of powered-on runtime.
</p>

<p>
  The timer uses the ESP32's runtime clock, not an external
  online clock or real-time clock module.
</p>

<ul>
  <li>Daily challenge progress is saved locally.</li>
  <li>Challenge progress is reset when the saved daily period expires.</li>
  <li>Time while the board is powered off is not accumulated.</li>
  <li>Task completion flags are saved separately.</li>
</ul>

<h3>Q: Why did my temporary Daily Task skin disappear?</h3>

<p>
  Flame, Frost and Toxic are connected to the Daily Task reward
  cycle. Their availability is temporary and depends on the
  current challenge progression.
</p>

<hr>

<h2>🎨 19. Display Customization Problems</h2>

<h3>Q: Which themes are available in the OLED Edition?</h3>

<p>The OLED Edition includes:</p>

<ul>
  <li>Classic.</li>
  <li>Neon.</li>
  <li>Minimal.</li>
  <li>Retro.</li>
</ul>

<h3>Q: How do I keep my OLED theme changes?</h3>

<ul>
  <li>Open OLED Theme settings and select a theme.</li>
  <li>Use the preview to check the appearance.</li>
  <li>Adjust contrast if needed.</li>
  <li>Select Save and Exit to keep the changes.</li>
  <li>Select Cancel to leave without applying unsaved changes.</li>
  <li>Use Restore Default to return to default settings.</li>
</ul>

<h3>Q: Why does my OLED theme not show colours?</h3>

<p>
  The SSD1306 used by JDAKE is a monochrome display.
  Theme customization changes interface styling and contrast;
  it does not add colour capability to the hardware.
</p>

<h3>Q: Does the TFT Edition use the same OLED themes?</h3>

<p>
  No. The TFT Edition uses a separate colour-rendering system
  designed for the ST7789 display. Its configuration and rendering
  are maintained independently from the OLED Edition.
</p>

<hr>

<h2>💻 20. Arduino IDE, Compilation and Upload Problems</h2>

<h3>Q: My sketch does not compile.</h3>

<ul>
  <li>Read the first error message shown in Arduino IDE and check the indicated line.</li>
  <li>Check for missing semicolons, braces and parentheses.</li>
  <li>Make sure the required libraries for the selected edition are installed.</li>
  <li>Check that the correct board is selected.</li>
  <li>Make sure the sketch is complete and has not been accidentally truncated while copying.</li>
  <li>Check whether the compiler error is related to memory, libraries or a syntax problem.</li>
</ul>

<h3>Q: Which libraries are required?</h3>

<p><strong>OLED Edition:</strong></p>

<ul>
  <li>Wire</li>
  <li>EEPROM (ESP32 Arduino core)</li>
  <li>Adafruit GFX Library</li>
  <li>Adafruit SSD1306</li>
</ul>

<p><strong>TFT Edition:</strong></p>

<ul>
  <li>SPI</li>
  <li>EEPROM (ESP32 Arduino core)</li>
  <li>Adafruit GFX Library</li>
  <li>Adafruit ST7735 and ST7789 Library</li>
</ul>

<h3>Q: Which board should I select?</h3>

<ul>
  <li><strong>ESP32 OLED Edition:</strong> ESP32 Dev Module.</li>
  <li><strong>ESP32 TFT Edition:</strong> ESP32 Dev Module.</li>
  <li><strong>Legacy Mega Edition:</strong> Arduino Mega or Mega 2560.</li>
</ul>

<h3>Q: Why does the first compilation take so long?</h3>

<p>
  ESP32 compilation can take longer during the first build because
  the board core and required libraries need to be compiled.
  Subsequent builds may be faster when the Arduino build cache
  is available.
</p>

<h3>Q: My compilation reports a DRAM memory overflow.</h3>

<p>
  An error such as
  <code>.dram0.bss will not fit in region dram0_0_seg</code>
  indicates that the sketch's statically allocated data exceeds
  the available internal DRAM.
</p>

<ul>
  <li>Check global variable and static buffer sizes.</li>
  <li>Inspect large display framebuffers and graphics arrays.</li>
  <li>Avoid unnecessary large global buffers.</li>
  <li>Consider smaller rendering buffers or row-by-row display updates.</li>
  <li>Review memory usage after making changes.</li>
  <li>Do not remove important game features without first identifying the actual memory problem.</li>
</ul>

<h3>Q: My ESP32 uploads quickly, but compilation takes longer. Is something wrong?</h3>

<p>
  No. Compilation converts source code into firmware, while
  uploading transfers the compiled firmware to the board.
  They are separate processes and can take different amounts of time.
</p>

<h3>Q: I cannot upload the legacy Arduino Mega sketch.</h3>

<ul>
  <li>Connect the Arduino Mega 2560 using a working USB data cable.</li>
  <li>Select Arduino Mega or Mega 2560 in the board menu.</li>
  <li>Select the correct serial port.</li>
  <li>Close other programs using the serial port.</li>
  <li>Check the USB connection and driver if the board does not appear.</li>
</ul>

<hr>

<h2>📊 21. Statistics and Progression Problems</h2>

<h3>Q: My lifetime statistics appear incorrect.</h3>

<ul>
  <li>Check that the correct account is active.</li>
  <li>Check whether lifetime statistics were successfully saved.</li>
  <li>Verify that the EEPROM initialization and loading functions completed successfully.</li>
  <li>Check the relevant statistics fields and address definitions.</li>
</ul>

<h3>Q: My achievement did not unlock.</h3>

<ul>
  <li>Check the exact achievement requirement.</li>
  <li>Confirm that the required action happened in an eligible game mode.</li>
  <li>Check the active account.</li>
  <li>Verify that the achievement completion flag was saved.</li>
  <li>Check whether the achievement requires a run completion or difficulty clear.</li>
</ul>

<h3>Q: My World Master skin did not unlock.</h3>

<p>
  World Master requires completion of all five worlds.
  Defeating the four original world bosses alone does not
  complete the fifth-world requirement.
</p>

<h3>Q: My Phantom skin did not unlock.</h3>

<p>
  Phantom is connected to completion of all three Secret Quests.
  Check each quest's completion status and verify the relevant
  account progression.
</p>

<hr>

<h2>❓ 22. Frequently Asked Questions</h2>

<h3>Q: What board does the latest JDAKE version use?</h3>

<p>
  JDAKE V1.3 SZN-2 uses the ESP32 Dev Module for both
  its OLED and TFT editions.
</p>

<h3>Q: Does JDAKE still support Arduino Mega 2560?</h3>

<p>
  The Arduino Mega 2560 is documented as legacy hardware
  for earlier releases. It is not the target board
  for the V1.3 SZN-2 ESP32 editions.
</p>

<h3>Q: How many game modes are available?</h3>

<p>
  Five: Normal Game, World Mode, Endless, Champion Tournament
  and Boss Rush.
</p>

<h3>Q: How many worlds are available?</h3>

<p>
  Five: Jungle Ruins, Desert, Neon City, Space and Abyssal Depths.
</p>

<h3>Q: How many Boss Rush stages are available?</h3>

<p>
  Five stages, ending with Abyssal Leviathan.
</p>

<h3>Q: Are OLED and TFT the same sketch?</h3>

<p>
  No. They are maintained as separate editions with different
  display drivers, communication interfaces, wiring and rendering code.
</p>

<h3>Q: Can I run both display editions on the ESP32 at the same time?</h3>

<p>
  No. The current edition configurations are designed for one
  display at a time. Upload the sketch matching the display
  connected to the board.
</p>

<h3>Q: Does JDAKE save progress?</h3>

<p>
  Yes. Supported account, gameplay and customization data
  are stored locally using the platform's non-volatile storage.
</p>

<h3>Q: How many local accounts are supported?</h3>

<p>
  Up to six local accounts. Each account keeps its own
  supported progression and customization data.
</p>

<h3>Q: Can I customize my snake?</h3>

<p>
  Yes. Snake Garage includes selectable styles, unlockable skins
  and cosmetic accessories.
</p>

<h3>Q: Is Champion Tournament online multiplayer?</h3>

<p>
  No. It is an offline, single-player Ranked progression mode.
  It does not use online matchmaking or multiplayer opponents.
</p>

<h3>Q: Can I save a Boss Rush attempt and continue later?</h3>

<p>
  No. Save &amp; Resume is limited to eligible Normal and Endless
  runs. Boss Rush must be completed in one attempt.
</p>

<h3>Q: Can my OLED progress be used on the TFT Edition?</h3>

<p>
  The OLED and TFT ESP32 editions use compatible account and
  progression save layouts. The same ESP32 board can retain
  compatible local save data when switching between the editions.
</p>

<p>
  This does not automatically transfer progress to another ESP32 board.
</p>

<hr>

<h2>🔍 23. Still Having Problems?</h2>

<p>
  If none of these solutions work, check your wiring,
  review your Arduino IDE error messages and inspect
  the relevant section of your sketch.
</p>

<h3>Information to Include in a Bug Report</h3>

<ul>
  <li>A clear description of the issue.</li>
  <li>The JDAKE edition: OLED or TFT.</li>
  <li>The hardware being used: ESP32 or legacy Mega 2560.</li>
  <li>The JDAKE version and exact sketch uploaded.</li>
  <li>Display model and relevant wiring details.</li>
  <li>Arduino IDE compiler or upload error messages.</li>
  <li>Unexpected display text, graphics or behaviour.</li>
  <li>Steps required to reproduce the issue.</li>
  <li>For Ranked issues, include rank, JRP and current round.</li>
  <li>For Boss Rush issues, include stage, boss and remaining lives.</li>
  <li>For World Mode issues, include the world and its completion status.</li>
  <li>For Save &amp; Resume issues, include the game mode and active account.</li>
  <li>For TFT issues, include a screenshot or photograph when possible.</li>
</ul>

<p>Report bugs through the official JDAKE GitHub repository:</p>

<p>
  <a href="https://github.com/jaycharanDheekshadh/JDAKE-Snake-Game/issues">
    <img src="https://img.shields.io/badge/%F0%9F%90%9B%20REPORT%20A%20BUG-GITHUB%20ISSUES-red?style=for-the-badge&amp;logo=github" alt="Report a JDAKE Bug">
  </a>
</p>

<p>Clear bug reports help improve JDAKE.</p>

<hr>

<h2>📦 24. V1.3 SZN-2 Troubleshooting Coverage</h2>

<p>This guide covers the following development systems:</p>

<ul>
  <li>ESP32 OLED Edition.</li>
  <li>ESP32 TFT Edition.</li>
  <li>Legacy Arduino Mega 2560 Edition.</li>
  <li>Five-world progression.</li>
  <li>Five-stage Boss Rush.</li>
  <li>Abyssal Leviathan.</li>
  <li>Champion Tournament Season 2.</li>
  <li>Ranked Record Book.</li>
  <li>Player Accounts and Player Titles.</li>
  <li>Player XP and Player Showcase.</li>
  <li>Save &amp; Resume and Run Recap.</li>
  <li>Hardware Diagnostics.</li>
  <li>Custom Startup Screens.</li>
</ul>

<hr>

<h2>❤️ JDAKE Support</h2>

<p>
  Thank you for playing <strong>JDAKE Snake Game V1.3 SZN-2!</strong>
  We hope this guide helps you troubleshoot problems and get
  back to playing.
</p>

<p>
  From the original Arduino Mega 2560 hardware to the ESP32
  OLED and TFT editions, JDAKE continues to evolve.
</p>

<h3>Play. Progress. Become a Champion.</h3>

<p><strong>Developed by Jaycharan Dheekshadh</strong></p>

<p>
  <strong>One game. Two display editions. Five worlds.
  Five boss stages. Endless challenges. 🐍</strong>
</p>
