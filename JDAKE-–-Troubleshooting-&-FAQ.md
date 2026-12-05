
<h1>🛠️ JDAKE Snake Game – Troubleshooting & FAQ</h1>

<p>
  Welcome to the official <strong>JDAKE V1.3 SZN-2 Troubleshooting Guide!</strong>
  This page covers common issues, possible causes and solutions for
  both ESP32 display editions and the legacy Arduino Mega 2560 edition.
</p>

<p>
  Topics include hardware connections, OLED and TFT displays,
  joystick input, USB drivers, Arduino IDE, gameplay, Ranked progression,
  Boss Rush, accounts and saving problems.
</p>

<p><strong>Current Version: V1.3 SZN-2</strong><br>
<strong>Release Date: December 6, 2026</strong></p>

<hr>

<h2>🖥️ 1. Display Problems</h2>

<h3>OLED Edition – SSD1306</h3>

<h4>Q: My OLED screen is completely blank. What should I do?</h4>

<ul>
  <li>Check that the OLED GND is connected to ESP32 GND.</li>
  <li>Check that OLED VDD is connected to 3.3V.</li>
  <li>Check SDA is connected to GPIO 23 and SCL to GPIO 21.</li>
  <li>Verify that the display address is <code>0x3C</code>.</li>
  <li>Make sure the display dimensions are set to 128 × 64.</li>
  <li>Make sure the Adafruit SSD1306 and Adafruit GFX libraries are installed.</li>
  <li>Confirm that the sketch initializes the display successfully.</li>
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
</ul>

<h4>Q: My OLED theme does not look different.</h4>

<ul>
  <li>Open Settings and check the selected OLED theme.</li>
  <li>Use the theme preview before saving your selection.</li>
  <li>Check OLED contrast if the display looks too faint or too dark.</li>
  <li>Remember that SSD1306 is a monochrome display. Themes change interface styling and contrast, not the display into a colour screen.</li>
  <li>Use Save and Exit to keep changes. Cancel leaves unsaved changes unapplied.</li>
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
  <li>Make sure the correct ST7789 and Adafruit GFX libraries are installed.</li>
  <li>Verify that the display is initialized using its correct dimensions.</li>
</ul>

<h4>Q: My TFT displays the wrong orientation or a cramped layout.</h4>

<ul>
  <li>Check that the display is configured for its 170 × 320 resolution.</li>
  <li>Check the display rotation setting.</li>
  <li>The JDAKE TFT test configuration uses landscape orientation at 320 × 170.</li>
  <li>Check text positions and drawing coordinates.</li>
  <li>Report any overlapping menus, clipped text or cramped screens as bugs.</li>
</ul>

<h4>Q: My TFT displays incorrect colours.</h4>

<ul>
  <li>Verify that the correct ST7789 driver is being used.</li>
  <li>Check the colour definitions and RGB565 values.</li>
  <li>Check whether the display initialization and rotation settings are correct.</li>
  <li>Run the TFT colour test to check the display's colour rendering.</li>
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
  <li>Verify that the joystick button uses <code>INPUT_PULLUP</code> if required by the sketch.</li>
  <li>Inspect the joystick module and jumper wires for loose connections.</li>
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
  <li>The ESP32 normally provides 12-bit analog readings from 0 to 4095.</li>
  <li>The Arduino Mega 2560 uses 10-bit analog readings from 0 to 1023.</li>
  <li>Adjust the direction mapping if the joystick feels inverted.</li>
</ul>

<hr>

<h2>🔌 3. ESP32 USB and Driver Problems</h2>

<h3>Q: Arduino IDE shows no ports discovered.</h3>

<ul>
  <li>Check that the ESP32 is connected using a working USB data cable.</li>
  <li>Try another USB port on the computer.</li>
  <li>Open Windows Device Manager and check whether a new device appears when the ESP32 is connected.</li>
  <li>Look under Ports (COM & LPT) and Other devices.</li>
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

<hr>

<h2>💾 4. EEPROM, Accounts and Saving Problems</h2>

<h3>Q: My high scores or progress are not saving.</h3>

<ul>
  <li>Check the EEPROM read and write functions.</li>
  <li>Verify that EEPROM addresses do not overlap.</li>
  <li>Check whether the relevant save function is called after data changes.</li>
  <li>Make sure the board is not being reset or powered off while a save operation is taking place.</li>
  <li>Confirm that the correct account is active.</li>
</ul>

<h3>Q: Does ESP32 use the same EEPROM system as Arduino Mega?</h3>

<p>
  No. The Arduino Mega 2560 has built-in EEPROM, while ESP32
  uses EEPROM-compatible storage emulation in flash memory.
</p>

<p>ESP32 EEPROM initialization normally requires:</p>

<pre><code>EEPROM.begin(size);</code></pre>

<p>
  After modifying data, the application must commit the changes
  to flash using:
</p>

<pre><code>EEPROM.commit();</code></pre>

<p>
  Check that the configured storage size matches the sketch's
  requirements and that the application performs the required
  commit operation.
</p>

<h3>Q: My selected snake skin or accessory resets after restarting.</h3>

<ul>
  <li>Check whether the selected skin or accessory is written to persistent storage.</li>
  <li>Verify that the same account data address is used when saving and loading.</li>
  <li>Check that the selected style value is within the valid range supported by the sketch.</li>
  <li>For ESP32, verify that the save operation is committed.</li>
</ul>

<h3>Q: My progress appears to have reset or I cannot see another account's progress.</h3>

<ul>
  <li>Confirm that you are logged into the correct local account.</li>
  <li>JDAKE supports up to six local accounts, with supported progression stored separately.</li>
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
</ul>

<h3>Q: Food does not appear correctly.</h3>

<ul>
  <li>Check the food spawning function.</li>
  <li>Verify that food coordinates are inside the game board.</li>
  <li>Check whether food spawning avoids occupied snake positions and obstacles.</li>
  <li>For the TFT Edition, check food colour and shape rendering.</li>
</ul>

<h3>Q: Power-ups are not working.</h3>

<ul>
  <li>Check power-up spawning conditions in modes where power-ups are allowed.</li>
  <li>Verify pickup collision detection.</li>
  <li>Check effect duration and expiration logic.</li>
  <li>Remember that power-ups are disabled in Champion Tournament Ranked matches. They cannot spawn or be collected in Ranked.</li>
  <li>For TFT, verify that each power-up displays its correct indicator.</li>
</ul>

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
  <li>Check the unlock requirement for the world you are trying to enter.</li>
  <li>Confirm that the required world or difficulty progress has been saved to the active account.</li>
  <li>Explore the selected world, complete its challenges and defeat its boss.</li>
  <li>Check whether the boss encounter has started at the required in-run level.</li>
</ul>

<h3>Q: Does Endless Mode have an ending?</h3>

<p>
  Endless Mode is designed for continued survival and score improvement
  rather than normal world-by-world progression. Try to beat your own
  high score.
</p>

<hr>

<h2>🏆 6. Champion Tournament Ranked Problems</h2>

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
  <li>A JRP penalty is applied according to the current rank.</li>
  <li>The JRP Shield may block one failed-round JRP deduction if the account has an available charge.</li>
  <li>JRP cannot fall below zero, and the rank is recalculated after a penalty.</li>
</ul>

<h3>Q: Why can I not see a JRP Shield?</h3>

<ul>
  <li>The JRP Shield is available only below Gold I.</li>
  <li>Only one charge can be stored at a time.</li>
  <li>After a charge is used, it recharges after two hours of powered-on time.</li>
  <li>The JRP Shield protects against one failed-round JRP deduction. It does not protect against Elo Decay.</li>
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
  <li>Check that your JRP actually reached the next rank requirement.</li>
  <li>Check the Ranked Results screen and Ranked Statistics display.</li>
  <li>ARCHNEMESIS has its own special promotion animation, separate from the regular rank-up animation.</li>
  <li>For TFT, check that the rank icon and colour rendering are displaying correctly.</li>
  <li>If the issue continues, report your rank, JRP total and what appeared on the display.</li>
</ul>

<h3>Q: Where can I see my Ranked progress?</h3>

<p>
  Open Statistics and view the Ranked Statistics display. It shows
  your current rank and icon, JRP, current Tournament round, progress
  toward the next rank, and relevant JRP Shield or Elo Decay information.
</p>

<hr>

<h2>🌟 7. Season 2 and Player Titles Problems</h2>

<h3>Q: Why did my rank reset to Bronze I?</h3>

<p>
  Season 2 introduces a new ranked progression cycle.
  Eligible accounts are reset to Bronze I at the beginning
  of Season 2. The reset is intended to occur only once per account.
</p>

<h3>Q: Why did I not receive the Season 1 legacy title?</h3>

<ul>
  <li>The special legacy reward is for accounts that reached ARCHNEMESIS during Season 1.</li>
  <li>Eligibility must have been recorded before the Season 2 reset.</li>
  <li>Confirm that you are using the eligible account.</li>
  <li>The reward is awarded only once per eligible account.</li>
</ul>

<h3>Q: Why did a newly unlocked Player Title not automatically appear as equipped?</h3>

<p>
  This is intentional. Unlocking a Player Title does not automatically
  replace the currently equipped title. Open the title collection
  under Account Settings and equip the title manually.
</p>

<h3>Q: Why is SZN-2 ARCHNEMESIS not available?</h3>

<p>
  The SZN-2 ARCHNEMESIS title is reserved for a future version,
  V1.6 SZN-3. It is not an available V1.3 SZN-2 title.
</p>

<hr>

<h2>👑 8. Boss Rush Problems</h2>

<h3>Q: Why is Boss Rush locked?</h3>

<p>
  Boss Rush unlocks only after defeating the bosses in all four worlds:
  Jungle Ruins, Desert, Neon City and Space. Unlocking or entering
  a world alone is not enough.
</p>

<h3>Q: Why does Boss Rush start with the Jungle Boss?</h3>

<p>
  Boss Rush always starts with the Jungle Boss. After each boss
  is defeated, the next boss appears directly. Normal world
  exploration is not replayed between boss battles.
</p>

<h3>Q: Why did my Boss Rush attempt restart?</h3>

<ul>
  <li>Each boss battle starts with three fresh lives.</li>
  <li>If you lose all three lives during a boss battle, the entire Boss Rush attempt resets to the Jungle Boss.</li>
  <li>Previously defeated bosses do not remain cleared after a failed attempt.</li>
</ul>

<h3>Q: I defeated all four Boss Rush bosses. Where is my reward?</h3>

<ul>
  <li>Completing Boss Rush unlocks the Rush Crown accessory.</li>
  <li>The first completion also awards a one-time 100 Player XP bonus per account.</li>
  <li>Confirm that you defeated all four bosses in the same Boss Rush attempt.</li>
  <li>Check that you are using the account that completed the run.</li>
  <li>The Rush Crown remains permanently unlocked for that account after it is awarded.</li>
</ul>

<hr>

<h2>⭐ 9. Player XP, Levels and Golden Snake</h2>

<h3>Q: Why am I not earning Player XP?</h3>

<ul>
  <li>Practice runs do not award XP.</li>
  <li>Collecting food awards +2 XP.</li>
  <li>Collecting a power-up awards +3 XP.</li>
  <li>Defeating a World boss awards +20 XP.</li>
  <li>Completing an eligible run awards +5 XP.</li>
  <li>The Boss Rush completion bonus is +100 XP and is awarded only once per account.</li>
  <li>Check that you are using the account whose XP progress you expect to increase.</li>
</ul>

<h3>Q: Why is Golden Snake still locked?</h3>

<p>
  Golden Snake unlocks at <strong>Player Level 10</strong>.
  This is the Player Level progression system, not the in-run
  game level or Champion Tournament rank.
</p>

<h3>Q: Why does my Player Level or XP look different on another account?</h3>

<p>
  Player XP and Player Level are saved separately for each local account.
  Log into the account whose progression you want to view.
</p>

<hr>

<h2>🎨 10. Display Customization Problems</h2>

<h3>Q: Which themes are available in the OLED Edition?</h3>

<p>
  The OLED Edition includes Classic, Neon, Minimal and Retro themes.
</p>

<h3>Q: How do I keep my OLED theme changes?</h3>

<ul>
  <li>Open OLED Theme settings and select a theme.</li>
  <li>Use the preview to check the appearance.</li>
  <li>Adjust contrast if needed.</li>
  <li>Select Save and Exit to keep the changes.</li>
  <li>Select Cancel to leave without applying unsaved changes, or Restore Default to return to default settings.</li>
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
  designed for the ST7789 display. Its display configuration
  and rendering are maintained independently from the OLED Edition.
</p>

<hr>

<h2>💻 11. Arduino IDE, Compilation and Upload Problems</h2>

<h3>Q: My sketch does not compile.</h3>

<ul>
  <li>Read the first error message shown in Arduino IDE and check the indicated line.</li>
  <li>Check for missing semicolons, braces and parentheses.</li>
  <li>Make sure the required libraries for the selected edition are installed.</li>
  <li>Check that the correct board is selected.</li>
  <li>Make sure the sketch is complete and has not been accidentally truncated while copying.</li>
</ul>

<h3>Q: Which libraries are required?</h3>

<p><strong>OLED Edition:</strong></p>

<ul>
  <li>Wire</li>
  <li>EEPROM</li>
  <li>Adafruit GFX Library</li>
  <li>Adafruit SSD1306</li>
</ul>

<p><strong>TFT Edition:</strong></p>

<ul>
  <li>SPI</li>
  <li>EEPROM</li>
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

<p>
  Avoid clearing the build cache unnecessarily or repeatedly
  reinstalling the ESP32 board package and libraries.
</p>

<h3>Q: My compilation reports a DRAM memory overflow.</h3>

<p>
  A linker error such as <code>.dram0.bss will not fit in region dram0_0_seg</code>
  indicates that the sketch's statically allocated data exceeds
  the available internal DRAM.
</p>

<ul>
  <li>Check the global variable and static buffer sizes.</li>
  <li>Inspect large display framebuffers and graphics arrays.</li>
  <li>Avoid unnecessary large global buffers.</li>
  <li>Consider smaller rendering buffers or row-by-row display updates.</li>
  <li>Review memory usage after making changes.</li>
  <li>Do not remove important game features without first identifying the actual memory problem.</li>
</ul>

<h3>Q: My ESP32 uploads quickly, but compilation takes longer. Is something wrong?</h3>

<p>
  No. Compilation converts the source code into firmware,
  while uploading transfers the already compiled firmware
  to the board. They are separate processes and can take
  very different amounts of time.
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

<h2>❓ 12. Frequently Asked Questions</h2>

<h3>Q: What board does the latest JDAKE version use?</h3>

<p>
  JDAKE V1.3 SZN-2 uses the ESP32 Dev Module for both
  its OLED and TFT editions.
</p>

<h3>Q: Does JDAKE still support Arduino Mega 2560?</h3>

<p>
  The Arduino Mega 2560 is documented as legacy hardware
  for older JDAKE releases. It is not the target board
  for the V1.3 SZN-2 ESP32 editions.
</p>

<h3>Q: What displays are supported?</h3>

<ul>
  <li>OLED Edition: 128 × 64 SSD1306 OLED.</li>
  <li>TFT Edition: 1.9-inch ST7789 TFT, 170 × 320.</li>
</ul>

<h3>Q: Are OLED and TFT the same sketch?</h3>

<p>
  No. They are maintained as separate editions with different
  display drivers, communication interfaces, wiring and rendering code.
</p>

<h3>Q: Can I run both display editions on the ESP32 at the same time?</h3>

<p>
  The current edition wiring and firmware configurations are
  designed for one display at a time. Upload the appropriate
  sketch for the display you are using.
</p>

<h3>Q: How many game modes are available?</h3>

<p>
  Five: Normal Game, World Mode, Endless, Champion Tournament
  and Boss Rush.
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
  and cosmetic accessories such as Rush Crown.
</p>

<h3>Q: Does JDAKE have multiple difficulties?</h3>

<p>Yes. Easy, Normal, Hard and Extreme.</p>

<h3>Q: Is Champion Tournament online multiplayer?</h3>

<p>
  No. It is an offline, single-player Ranked progression mode.
  It does not use online matchmaking or multiplayer opponents.
</p>

<hr>

<h2>🔍 13. Still Having Problems?</h2>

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
  <li>The JDAKE version and sketch uploaded.</li>
  <li>Display model and relevant wiring details.</li>
  <li>Arduino IDE compiler or upload error messages.</li>
  <li>Unexpected display text, graphics or behaviour.</li>
  <li>Steps required to reproduce the issue.</li>
  <li>For Ranked issues, include rank, JRP and current round.</li>
  <li>For Boss Rush issues, include the boss reached and remaining lives.</li>
  <li>For TFT issues, include a screenshot or photograph when possible.</li>
</ul>

<p>
  Report bugs through the official JDAKE GitHub repository's
  <strong>Issues</strong> section.
</p>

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
