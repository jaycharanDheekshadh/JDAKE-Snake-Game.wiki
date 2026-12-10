<h1>🛠️ JDAKE Snake Game – Troubleshooting &amp; FAQ</h1>

<p>
  Welcome to the official <strong>JDAKE V1.4 ULTRA Troubleshooting Guide!</strong>
  This page covers common issues, possible causes and solutions for
  both ESP32 display editions and the legacy Arduino Mega 2560 edition.
</p>

<p>
  Topics include hardware connections, OLED and TFT displays,
  joystick input, USB drivers, Arduino IDE, gameplay, V1.4 ULTRA special modes,
  Enemy AI, Adaptive Boss AI, the offline Wi-Fi Leaderboard, World Mode,
  Boss Rush, Ranked progression, accounts, saving and diagnostics.
</p>

<p>
  <strong>Current Version: V1.4 ULTRA</strong><br>
  <strong>Version Date: December 10, 2026</strong>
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
  <li>Verify that the display is initialized using <code>tft.init(170, 320);</code> and <code>tft.setRotation(1);</code>.</li>
  <li>Check that the SPI communication settings match the TFT wiring.</li>
</ul>

<h4>Q: My TFT displays the wrong orientation or a cramped layout.</h4>

<ul>
  <li>Check that the display's native resolution is 170 × 320.</li>
  <li>Check the display rotation setting (<code>tft.setRotation(1);</code>).</li>
  <li>The JDAKE TFT runtime uses landscape orientation at 320 × 170, scaled from the 128 × 64 logical canvas via a 640-byte scanline buffer.</li>
  <li>Check text positions and drawing coordinates.</li>
  <li>Check whether any menu elements extend beyond the visible area.</li>
  <li>Report overlapping menus, clipped text or cramped screens as bugs.</li>
</ul>

<h4>Q: My TFT displays incorrect colours or looks too dim.</h4>

<ul>
  <li>Open <strong>Settings → TFT Theme</strong> and check your selected colour palette and colour intensity level (32–255).</li>
  <li>Verify that the correct ST7789 driver is being used.</li>
  <li>Check the RGB565 colour definitions.</li>
  <li>Run <strong>Settings → Hardware Diag → Display Test</strong> (ST7789 RGB Test) to verify Red, Green, Blue and White rendering.</li>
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

<p>The V1.4 ULTRA ESP32 sketches use these thresholds:</p>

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
  <li>Wait at least 1 second after a menu change before unplugging power so the debounced flash commit (<code>jdakeCommitEepromIfDue()</code>) finishes writing to flash.</li>
  <li>Confirm that the correct account is active.</li>
  <li>Check whether EEPROM initialization succeeds.</li>
</ul>

<h3>Q: Does ESP32 use the same EEPROM system as Arduino Mega?</h3>

<p>
  No. The Arduino Mega 2560 has built-in EEPROM, while ESP32
  uses EEPROM-compatible storage emulation in flash memory.
</p>

<p>ESP32 EEPROM initialization uses:</p>

<pre><code>EEPROM.begin(3072);</code></pre>

<p>
  After modifying data, the application commits the changes
  to flash storage using:
</p>

<pre><code>EEPROM.commit();</code></pre>

<p>
  JDAKE uses helper functions (<code>jdakeEepromUpdate</code>,
  <code>jdakeEepromPut</code> and <code>jdakeCommitEepromIfDue</code>)
  to track modified bytes and debounce commits to reduce flash wear.
</p>

<h3>Q: What size should Hardware Diagnostics Storage Check display?</h3>

<p>
  In JDAKE V1.4 ULTRA, Storage Check correctly displays
  <code>SIZE: 3072 BYTES</code> alongside <code>EEPROM: READY</code>
  and <code>READ ACCESS: OK</code>.
</p>

<p>
  If your board still shows <code>SIZE: 2048 BYTES</code>, you are running
  an older V1.3 build. Upload the latest V1.4 ULTRA sketch for your edition.
</p>

<h3>Q: My selected snake skin or accessory resets after restarting.</h3>

<ul>
  <li>Check whether the selected skin or accessory is written to persistent storage.</li>
  <li>Wait a moment after saving so the debounced EEPROM commit completes before turning off the ESP32.</li>
  <li>Verify that the same account data address is used when saving and loading.</li>
  <li>Check that the selected style value is within the valid range supported by the sketch.</li>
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
  <li>For the TFT Edition, check food colour and shape rendering (Red = 1 pt, Orange = 5 pts, Yellow = 10 pts).</li>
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
  <li>Reach Level 5 to trigger the boss encounter and defeat the boss.</li>
  <li>Confirm that the victory screen appears after defeating the boss.</li>
</ul>

<h3>Q: Endless Mode does not seem to have an ending. Is this a bug?</h3>

<p>
  No. Endless Mode is designed for continued survival and
  score improvement rather than normal world-by-world progression.
  Try to beat your own high score.
</p>

<hr>

<h2>⚡ 6. V1.4 ULTRA Special Modes &amp; Enemy AI Problems</h2>

<h3>Q: Why did Rival Snake end early with a victory?</h3>

<p>
  This is intentional. In Rival Snake, you win either by reaching
  <strong>50 points</strong> first or if the AI rival snake crashes into a wall,
  itself or your snake's body. If the rival reaches 50 points first, the run ends
  in game over.
</p>

<h3>Q: Why is almost the entire screen dark in Blackout Mode?</h3>

<p>
  That is the core mechanic of Blackout Mode. Only an <strong>18-pixel circular
  light radius</strong> around your snake's head (plus the top 10-pixel HUD bar)
  remains visible while you play.
</p>

<h3>Q: How do the AI snakes behave in Enemy Wave Mode?</h3>

<ul>
  <li>There are <strong>10 waves</strong> scaling from 1 enemy (Waves 1–2) up to 3 simultaneous enemies (Waves 6–10).</li>
  <li><strong>Scout:</strong> Targets food with slight randomness (green on TFT; yellow in Rival Snake).</li>
  <li><strong>Hunter:</strong> Actively pursues your snake's head (red on TFT).</li>
  <li><strong>Blocker:</strong> Aims ahead of your current trajectory to cut off routes (blue outlined segments on TFT).</li>
  <li>AI snakes are eliminated immediately if their head hits a wall, your body or another enemy snake.</li>
</ul>

<h3>Q: Why did I lose in Infection Mode even though I didn't hit a wall?</h3>

<p>
  In Infection Mode, you must collect <strong>8 foods within 60 seconds</strong>.
  Infection visibly spreads from your tail toward your head (marked in magenta on TFT).
  If 60 seconds elapse before you eat 8 foods, the infection takes over and ends the run.
</p>

<h3>Q: Why does my Last Seconds timer stop increasing past 45 seconds?</h3>

<p>
  Last Seconds starts at <strong>30 seconds</strong> and awards
  <strong>+2 seconds</strong> per food collected, intentionally capped at a
  maximum of <strong>45 seconds</strong> to keep the pace intense.
</p>

<h3>Q: Why is my snake shrinking in Starvation Mode?</h3>

<p>
  In Starvation Mode, you start at <strong>6 segments</strong> and must eat
  before the <strong>H</strong> hunger timer on the HUD reaches zero. Every
  <strong>4 seconds</strong> without eating removes 1 tail segment—eating resets
  the timer. Losing your last segment causes a game over.
</p>

<h3>Q: Do Infection, Last Seconds or Starvation timers keep running when paused?</h3>

<p>
  No. The shared special-mode clock refreshes cleanly while paused, so you never
  lose time in the pause menu.
</p>

<hr>

<h2>📶 7. Wi-Fi Local Account Leaderboard Problems</h2>

<h3>Q: I cannot see the <code>JDAKE-ARCADE</code> Wi-Fi network on my phone or laptop.</h3>

<ul>
  <li>Wi-Fi stays turned off during normal gameplay to save power and memory.</li>
  <li>Open <strong>Settings (Page 7/8) → WiFi Leaderboard</strong> on your ESP32.</li>
  <li>Confirm that the screen displays <code>WIFI: JDAKE-ARCADE</code> and <code>http://192.168.4.1</code>.</li>
  <li>Wait a few seconds and refresh your device's Wi-Fi list.</li>
  <li>Make sure you are using an ESP32 board (the legacy Arduino Mega 2560 does not have built-in Wi-Fi).</li>
</ul>

<h3>Q: My phone says "No Internet Connection" when connecting to <code>JDAKE-ARCADE</code>.</h3>

<p>
  This is completely normal. The ESP32 hosts an <strong>offline SoftAP</strong>
  (local hotspot) with no internet connection required.
</p>

<ul>
  <li>When your phone prompts <em>"Connected without internet"</em> or <em>"Switch to mobile data?"</em>, choose <strong>Stay connected / Keep Wi-Fi connection</strong>.</li>
  <li>If the webpage still does not load, temporarily turn off mobile data while viewing the leaderboard.</li>
</ul>

<h3>Q: The browser cannot open <code>192.168.4.1</code>.</h3>

<ul>
  <li>Verify your device is currently connected to <code>JDAKE-ARCADE</code> (and hasn't auto-switched back to home/campus Wi-Fi).</li>
  <li>Type the full address with HTTP—not HTTPS: <code>http://192.168.4.1</code>.</li>
  <li>Check the exact IP printed on the ESP32's Wi-Fi Leaderboard screen.</li>
  <li>Ensure the ESP32 is still on the Wi-Fi Leaderboard screen (pressing the joystick button stops the server).</li>
</ul>

<h3>Q: Why are my friend's scores or another account missing from the leaderboard?</h3>

<ul>
  <li>The Wi-Fi Leaderboard displays the up to <strong>6 local accounts</strong> saved on that specific ESP32 board.</li>
  <li>If an account was just updated, refresh the webpage in your browser after returning to the Wi-Fi Leaderboard screen.</li>
  <li>If no accounts have been created yet, the page displays <em>"No local accounts found."</em></li>
</ul>

<h3>Q: How do I turn the Wi-Fi hotspot off?</h3>

<p>
  Press the joystick button while on the Wi-Fi Leaderboard screen. JDAKE stops
  the HTTP server, disconnects the SoftAP and sets <code>WiFi.mode(WIFI_OFF)</code>
  before returning to Settings.
</p>

<hr>

<h2>🌍 8. World Mode and World Unlock Problems</h2>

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

<h3>Q: How many worlds does JDAKE V1.4 ULTRA have?</h3>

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

<h2>🌊 9. Abyssal Depths and Leviathan Problems</h2>

<h3>Q: Why is World 5 not appearing?</h3>

<ul>
  <li>Check whether all four original worlds have been completed.</li>
  <li>Check the World Completion counter.</li>
  <li>Make sure the active account has saved all four completion flags.</li>
  <li>Check that the latest V1.4 ULTRA sketch has been uploaded.</li>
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
  No. In V1.4 ULTRA, Abyssal Leviathan should have 20 HP in both
  World Mode and Boss Rush.
</p>

<ul>
  <li>Check that World 5 is selected correctly.</li>
  <li>Check that the correct V1.4 ULTRA sketch is uploaded.</li>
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

<h2>⚔️ 10. Boss Rush &amp; Adaptive Boss AI Problems</h2>

<h3>Q: Why is Boss Rush locked?</h3>

<p>
  Boss Rush unlocks after defeating the bosses in all four original
  worlds: Jungle Ruins, Desert, Neon City and Space.
</p>

<p>
  Unlocking or entering the worlds alone is not enough.
  Their boss encounters must be completed and their progression saved.
</p>

<h3>Q: How many stages does Boss Rush have?</h3>

<p>
  JDAKE V1.4 ULTRA Boss Rush contains <strong>five stages</strong>.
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
  Make sure you uploaded the latest V1.4 ULTRA sketch for your display edition:
</p>

<p><strong>OLED Edition:</strong></p>

<pre><code>JDAKE_V1.4_ULTRA_ESP32_OLED_Edition.ino</code></pre>

<p><strong>TFT Edition:</strong></p>

<pre><code>JDAKE_V1.4_ULTRA_ESP32_TFT_Edition.ino</code></pre>

<p>
  To verify the configuration, check that the sketch contains:
</p>

<pre><code>const byte BOSS_RUSH_STAGE_COUNT = 5;</code></pre>

<p>
  Also verify that <code>bossRushBossNames</code> contains five entries,
  ending with <code>"ABYSSAL"</code>.
</p>

<h3>Q: Why does the boss seem to predict my movements in V1.4 ULTRA?</h3>

<p>
  That is the new <strong>Adaptive Boss AI</strong>. Bosses record your
  recent 8 movement steps and counter predictable patterns:
</p>

<ul>
  <li>Moving in the same direction for 4+ steps invites a <strong>predicted targeted burst</strong> ahead of your snake.</li>
  <li>Heavily favouring horizontal movement invites a <strong>vertical beam</strong> aligned with your X coordinate.</li>
  <li>Heavily favouring vertical movement invites a <strong>horizontal beam</strong> aligned with your Y coordinate.</li>
</ul>

<p>
  Vary your turns and watch the warning indicators before each attack activates.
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

<h3>Q: Why are boss attacks becoming faster as the fight continues?</h3>

<p>
  Boss attack intensity escalates in phases as the boss loses health
  (dropping below two-thirds and one-third HP). Warning windows shorten and
  cooldowns become quicker.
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

<h2>🏆 11. Champion Tournament Ranked Problems</h2>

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
  <li>After a charge is used, it recharges after 2 hours of powered-on time.</li>
  <li>The JRP Shield protects against one failed-round JRP deduction.</li>
  <li>It does not protect against Elo Decay.</li>
</ul>

<h3>Q: Why did my JRP decrease while I was inactive?</h3>

<ul>
  <li>Elo Decay applies at Gold I and above.</li>
  <li>In V1.4 ULTRA, after every <strong>2 hours (120 minutes)</strong> of powered-on Ranked inactivity, <strong>100 JRP</strong> is deducted.</li>
  <li>A warning appears <strong>15 minutes</strong> before the next deduction.</li>
  <li>Playing a Ranked round resets the inactivity timer.</li>
  <li>The timer counts powered-on time (designed for non-RTC ESP32 hardware); time while the board is switched off is not counted.</li>
  <li>JRP cannot fall below zero.</li>
</ul>

<h3>Q: Will upgrading from an older 24-hour decay build cause an instant JRP loss on boot?</h3>

<p>
  No. V1.4 ULTRA includes a safe EEPROM migration check in
  <code>loadRankedProtection()</code>: if a previously saved idle timer exceeds
  the new 2-hour interval on startup, it safely resets to <code>0</code>
  instead of immediately deducting 100 JRP.
</p>

<h3>Q: My rank icon or rank-up animation did not appear.</h3>

<ul>
  <li>Check that your JRP reached the next rank requirement.</li>
  <li>Check the Ranked Results screen.</li>
  <li>Check the Ranked Statistics display (Settings → Statistics, Page 3/3).</li>
  <li>ARCHNEMESIS has its own special promotion animation.</li>
  <li>For TFT, check that the rank icon and colour rendering are displaying correctly.</li>
  <li>If the issue continues, report your rank, JRP total and the visible behaviour.</li>
</ul>

<h3>Q: Where can I see my Ranked records?</h3>

<p>
  Open the Ranked Record Book through Settings (Page 6/8).
  It records Season peak JRP, total wins, best win streak,
  current win streak and Ranked failures.
</p>

<h3>Q: My Ranked Record Book is empty.</h3>

<ul>
  <li>Check that you are using the correct account.</li>
  <li>Make sure the ESP32 EEPROM system initialized successfully.</li>
  <li>Check the Ranked record magic value and checksum validation.</li>
  <li>Verify the latest V1.4 ULTRA sketch has been uploaded.</li>
</ul>

<hr>

<h2>📅 12. Season 2 and Player Titles Problems</h2>

<h3>Q: Why did my rank reset to Bronze I?</h3>

<p>
  Season 2 introduces a new Ranked progression cycle.
  Eligible accounts are reset to Bronze I at the beginning
  of Season 2. The migration happens only once per account.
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
  replace the currently equipped title. Open Account Settings (Page 3/3)
  and manually equip the available title.
</p>

<h3>Q: Why is SZN-2 ARCHNEMESIS not available?</h3>

<p>
  The SZN-2 ARCHNEMESIS title is reserved for a future version,
  V1.6 SZN-3. It is not yet unlockable.
</p>

<h3>Q: Why does my Season 2 peak rank not match my current rank?</h3>

<p>
  The Season 2 peak rank tracks the highest rank reached during
  the current season. It is a historical record and does not
  have to match the player's current rank.
</p>

<hr>

<h2>👤 13. Account System Problems</h2>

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
  Yes. Open Account Settings and use the Display Name option.
</p>

<h3>Q: Can I change my account password?</h3>

<p>
  Yes. Open Account Settings and use the Change Password option.
</p>

<h3>Q: Are my accounts online?</h3>

<p>
  No. JDAKE uses local accounts stored on the ESP32.
  Even when viewing the offline Wi-Fi Leaderboard, all account data is read
  locally from the ESP32's EEPROM with no cloud sync or internet login.
</p>

<hr>

<h2>⭐ 14. Player XP and Level Problems</h2>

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

<h2>🧑 15. Player Showcase Problems</h2>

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

<h2>💾 16. Save &amp; Resume Problems</h2>

<h3>Q: Why is CONTINUE RUN not appearing?</h3>

<ul>
  <li>Make sure you are logged into the same account that saved the run.</li>
  <li>Save &amp; Resume supports eligible Normal and Endless runs only.</li>
  <li>Practice runs cannot be saved.</li>
  <li>Ranked runs cannot be saved.</li>
  <li>World Mode runs cannot be saved.</li>
  <li>Boss Rush runs cannot be saved.</li>
  <li>V1.4 special mode runs (Rival Snake, Blackout, Enemy Wave, Infection, Last Seconds and Starvation) cannot be saved.</li>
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

<h2>📊 17. Run Recap Problems</h2>

<h3>Q: What is Run Recap?</h3>

<p>
  Run Recap stores information about the player's latest recorded run
  across all 11 game modes.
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

<h2>🧪 18. Hardware Diagnostics Problems</h2>

<p>
  JDAKE includes a dedicated Hardware Diagnostics menu (Settings, Page 6/8)
  with four diagnostic tests.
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
  The Storage Check verifies EEPROM initialization status, displays
  <code>SIZE: 3072 BYTES</code> and performs a read-access check.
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
  Check the relevant save functions and make sure the board stays powered for
  at least 1 second after changes so the debounced EEPROM commit completes.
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
  <li>Make sure the Wi-Fi Leaderboard is stopped when not in use.</li>
</ul>

<hr>

<h2>🚀 19. Custom Startup Screen Problems</h2>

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
  <li>Confirm selection and wait a moment for the debounced EEPROM commit to save.</li>
  <li>Check the account-specific startup preferences.</li>
  <li>Verify the startup-screen record checksum.</li>
</ul>

<hr>

<h2>📅 20. Daily Challenge Problems</h2>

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

<h2>🎨 21. Display Customization Problems</h2>

<h3>Q: Which themes are available in the OLED and TFT Editions?</h3>

<p>Both editions include four selectable themes:</p>

<ul>
  <li><strong>Classic:</strong> Standard OLED layout / Cyan accent palette on TFT.</li>
  <li><strong>Neon:</strong> Double-framed arcade layout / Magenta accent palette on TFT.</li>
  <li><strong>Minimal:</strong> Clean borderless layout / Silver accent palette on TFT.</li>
  <li><strong>Retro:</strong> Pixel-corner layout / Amber accent palette on TFT.</li>
</ul>

<h3>Q: How do I keep my OLED or TFT theme changes?</h3>

<ul>
  <li>Open <strong>Settings (Page 4/8) → OLED Theme / TFT Theme</strong> and select a theme.</li>
  <li>Use the live preview to check the appearance.</li>
  <li>Adjust contrast (OLED) or colour level (TFT) on Page 2/2 if needed.</li>
  <li>Select <strong>SAVE &amp; EXIT</strong> to keep the changes.</li>
  <li>Select <strong>CANCEL</strong> to leave without applying unsaved changes.</li>
  <li>Use <strong>RESTORE DEFAULT</strong> to return to default settings.</li>
</ul>

<h3>Q: Why does my OLED theme not show colours?</h3>

<p>
  The SSD1306 used by the OLED Edition is a monochrome display.
  Theme customization changes interface styling and contrast;
  it does not add colour capability to the hardware.
</p>

<hr>

<h2>💻 22. Arduino IDE, Compilation and Upload Problems</h2>

<h3>Q: My sketch does not compile.</h3>

<ul>
  <li>Read the first error message shown in Arduino IDE and check the indicated line.</li>
  <li>Check for missing semicolons, braces and parentheses.</li>
  <li>Make sure the required libraries for the selected edition are installed.</li>
  <li>Check that <strong>ESP32 Dev Module</strong> is selected (compiling V1.4 ULTRA for an Arduino AVR board will fail on <code>WiFi.h</code> and <code>WebServer.h</code>).</li>
  <li>If you see a <code>WiFi.h</code> library conflict in Arduino IDE, remove any separate legacy Arduino WiFi library installed in your sketchbook libraries folder so the ESP32 core's built-in <code>WiFi.h</code> is used.</li>
  <li>Make sure the sketch is complete and has not been accidentally truncated while copying.</li>
</ul>

<h3>Q: Which libraries are required?</h3>

<p><strong>OLED Edition:</strong></p>

<ul>
  <li>Wire</li>
  <li>EEPROM (ESP32 Arduino core)</li>
  <li>WiFi (ESP32 Arduino core)</li>
  <li>WebServer (ESP32 Arduino core)</li>
  <li>Adafruit GFX Library</li>
  <li>Adafruit SSD1306</li>
</ul>

<p><strong>TFT Edition:</strong></p>

<ul>
  <li>SPI</li>
  <li>EEPROM (ESP32 Arduino core)</li>
  <li>WiFi (ESP32 Arduino core)</li>
  <li>WebServer (ESP32 Arduino core)</li>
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
  the board core, Wi-Fi stack and required libraries need to be compiled.
  Subsequent builds are much faster when the Arduino build cache
  is available.
</p>

<h3>Q: My compilation reports a DRAM memory overflow.</h3>

<p>
  An error such as
  <code>.dram0.bss will not fit in region dram0_0_seg</code>
  indicates that statically allocated data exceeds available internal DRAM.
</p>

<ul>
  <li>The official V1.4 ULTRA TFT sketch avoids this by streaming scaled rows through a <strong>640-byte scanline buffer</strong> instead of allocating a full 108,800-byte physical framebuffer.</li>
  <li>If you modified the sketch, inspect any newly added large global arrays or display buffers.</li>
  <li>Avoid unnecessary large static buffers and re-check memory usage after changes.</li>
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

<h2>📊 23. Statistics and Progression Problems</h2>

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

<h2>❓ 24. Frequently Asked Questions</h2>

<h3>Q: What board does the latest JDAKE version use?</h3>

<p>
  JDAKE V1.4 ULTRA uses the ESP32 Dev Module for both
  its OLED and TFT editions.
</p>

<h3>Q: Does JDAKE still support Arduino Mega 2560?</h3>

<p>
  The Arduino Mega 2560 is documented as legacy hardware
  for earlier releases. It is not the target board
  for the V1.3+ / V1.4 ULTRA ESP32 editions.
</p>

<h3>Q: How many game modes are available?</h3>

<p>
  <strong>Eleven:</strong> five core modes (Normal Game, World Mode, Endless,
  Champion Tournament, Boss Rush) plus six V1.4 ULTRA special modes
  (Rival Snake, Blackout Mode, Enemy Wave, Infection Mode, Last Seconds
  and Starvation Mode).
</p>

<h3>Q: How many worlds are available?</h3>

<p>
  Five: Jungle Ruins, Desert, Neon City, Space and Abyssal Depths.
</p>

<h3>Q: How many Boss Rush stages are available?</h3>

<p>
  Five stages, ending with Abyssal Leviathan (with Adaptive Boss AI).
</p>

<h3>Q: Does the Wi-Fi Leaderboard require an internet connection or router?</h3>

<p>
  No. The ESP32 creates its own offline Wi-Fi hotspot (<code>JDAKE-ARCADE</code>)
  and serves the leaderboard locally at <code>http://192.168.4.1</code>.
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

<h3>Q: Can I save a Boss Rush or V1.4 special mode attempt and continue later?</h3>

<p>
  No. Save &amp; Resume is limited to eligible Normal and Endless
  runs. Boss Rush and V1.4 special modes must be completed in one attempt.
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

<h2>🔍 25. Still Having Problems?</h2>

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
  <li>For V1.4 special mode issues, include the mode name, wave/timer state and active difficulty.</li>
  <li>For Wi-Fi Leaderboard issues, include the phone/browser used and whether <code>JDAKE-ARCADE</code> appeared.</li>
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

<h2>📦 26. V1.4 ULTRA Troubleshooting Coverage</h2>

<p>This guide covers the following development systems:</p>

<ul>
  <li>ESP32 OLED Edition.</li>
  <li>ESP32 TFT Edition.</li>
  <li>Legacy Arduino Mega 2560 Edition.</li>
  <li>All 11 game modes (including Rival Snake, Blackout, Enemy Wave, Infection, Last Seconds and Starvation).</li>
  <li>Enemy AI and Adaptive Boss AI.</li>
  <li>On-demand Wi-Fi Local Account Leaderboard (<code>JDAKE-ARCADE</code>).</li>
  <li>Five-world progression and Abyssal Leviathan.</li>
  <li>Five-stage Boss Rush.</li>
  <li>Champion Tournament Season 2, 2-hour JRP Decay and Ranked Record Book.</li>
  <li>Player Accounts and Player Titles.</li>
  <li>Player XP and Player Showcase.</li>
  <li>Save &amp; Resume and Run Recap.</li>
  <li>Hardware Diagnostics.</li>
  <li>Custom Startup Screens.</li>
</ul>

<hr>

<h2>❤️ JDAKE Support</h2>

<p>
  Thank you for playing <strong>JDAKE Snake Game V1.4 ULTRA!</strong>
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
  Eleven modes. Endless challenges. 🐍</strong>
</p>