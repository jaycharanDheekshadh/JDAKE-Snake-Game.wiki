<h1>🛠️ JDAKE Snake Game – Troubleshooting &amp; FAQ</h1>

<p>
  Welcome to the official JDAKE V1.2 ULTRA troubleshooting guide!
  Having problems with your game? This page covers common
  issues, possible causes and solutions for the hardware,
  gameplay, Ranked system, Boss Rush, accounts and OLED settings.
</p>

<hr>

<h2>📺 1. OLED Display Problems</h2>

<h3>Q: My OLED screen is completely blank. What should I do?</h3>
<ul>
  <li>Check that the OLED is connected to the Arduino Mega 2560 I2C pins: SDA to pin 20 and SCL to pin 21.</li>
  <li>Check the OLED power and GND connections. Use the voltage required by your display module.</li>
  <li>Verify that the display address is <code>0x3C</code>.</li>
  <li>Make sure the Adafruit SSD1306 and Adafruit GFX libraries are installed.</li>
  <li>Check that the display dimensions are set to 128 × 64.</li>
  <li>Confirm that the sketch initializes the display successfully.</li>
</ul>

<h3>Q: My OLED displays strange graphics or text.</h3>
<ul>
  <li>Check the display initialization code and I2C connections.</li>
  <li>Verify the display dimensions are 128 × 64.</li>
  <li>Check for incorrect drawing coordinates or text positions.</li>
  <li>Make sure the correct graphics libraries are installed.</li>
</ul>

<h3>Q: My OLED theme does not look different.</h3>
<ul>
  <li>Open Settings and check the selected OLED theme.</li>
  <li>Use the theme preview before saving your selection.</li>
  <li>Check the OLED contrast setting if the display looks too faint or too dark.</li>
  <li>Remember that the SSD1306 display is monochrome. Themes change interface styling and contrast, not the display into a colour screen.</li>
  <li>Use Save and Exit to keep changes. Cancel leaves unsaved changes unapplied.</li>
</ul>

<hr>

<h2>🕹️ 2. Joystick Problems</h2>

<h3>Q: My joystick is not responding.</h3>
<ul>
  <li>Check the VRX connection to A0.</li>
  <li>Check the VRY connection to A1.</li>
  <li>Check the joystick button connection to digital pin 2.</li>
  <li>Verify that the joystick button uses <code>INPUT_PULLUP</code> if required by the sketch.</li>
  <li>Inspect the joystick module and jumper wires for loose connections.</li>
</ul>

<h3>Q: My snake moves in the wrong direction.</h3>
<ul>
  <li>Check the joystick direction mapping in the sketch.</li>
  <li>Verify the analog input readings from A0 and A1.</li>
  <li>Check the direction thresholds and confirm that the joystick axes are mapped correctly.</li>
</ul>

<hr>

<h2>💾 3. EEPROM, Accounts and Saving Problems</h2>

<h3>Q: My high scores or progress are not saving.</h3>
<ul>
  <li>Check the EEPROM read and write functions.</li>
  <li>Verify that EEPROM addresses do not overlap.</li>
  <li>Check whether the relevant save function is called after the data changes.</li>
  <li>Make sure the board is not being reset or powered off while a save operation is taking place.</li>
</ul>

<h3>Q: My selected snake skin or accessory resets after restarting.</h3>
<ul>
  <li>Check whether the selected skin or accessory is written to EEPROM.</li>
  <li>Verify that the same account data address is used when saving and loading.</li>
  <li>Check that the selected style value is within the valid range supported by the sketch.</li>
</ul>

<h3>Q: My progress appears to have reset or I cannot see my other account's progress.</h3>
<ul>
  <li>Confirm that you are logged into the correct local account.</li>
  <li>JDAKE supports up to six local accounts, with progression stored separately for each account.</li>
  <li>Check the EEPROM initialization and validation logic if saved data is missing.</li>
  <li>Avoid uploading sketches that intentionally reset saved data.</li>
  <li>Progress is stored locally on the Arduino Mega 2560. It is not automatically synchronised to the cloud or transferred to another board.</li>
</ul>

<hr>

<h2>🎮 4. Gameplay and Game Mode Problems</h2>

<h3>Q: My game freezes during gameplay.</h3>
<ul>
  <li>Check for blocking delays in the game loop.</li>
  <li>Inspect joystick input processing.</li>
  <li>Check array boundaries and snake length limits.</li>
  <li>Review memory usage and avoid unnecessary dynamic memory allocation.</li>
</ul>

<h3>Q: Food does not appear correctly.</h3>
<ul>
  <li>Check the food spawning function.</li>
  <li>Verify that food coordinates are inside the game board.</li>
  <li>Check whether food spawning avoids occupied snake positions and obstacles.</li>
</ul>

<h3>Q: Power-ups are not working.</h3>
<ul>
  <li>Check power-up spawning conditions in modes where power-ups are allowed.</li>
  <li>Verify pickup collision detection.</li>
  <li>Check the effect duration and expiration logic.</li>
  <li>Remember that power-ups are disabled in Champion Tournament Ranked matches. They do not spawn or become available for collection in Ranked.</li>
</ul>

<h3>Q: What should I check if World Mode is not progressing?</h3>
<ul>
  <li>Check the unlock requirement for the world you are trying to enter.</li>
  <li>Confirm that the required world or difficulty progress has been saved to the active account.</li>
  <li>In World Mode, explore the selected world, complete its challenges and defeat its boss to progress.</li>
</ul>

<h3>Q: Does Endless Mode have an ending?</h3>
<p>Endless Mode is designed for continued survival and score improvement rather than normal world-by-world progression. Try to beat your own high score.</p>

<hr>

<h2>🏆 5. Champion Tournament Ranked Problems</h2>

<h3>Q: Why do only 1-point apples appear in Ranked?</h3>
<p>This is intentional. Champion Tournament uses fixed restrictions: only standard 1-point apples can spawn. The 5-point and 10-point apples are disabled, and power-ups do not spawn in Ranked.</p>

<h3>Q: Why does a Ranked round require 10 points?</h3>
<p>Each Ranked round requires <strong>10 points</strong> to clear. With only standard 1-point apples available, the player must collect ten points to complete the round.</p>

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
  <li>The timer counts powered-on time. Time while the Arduino is switched off is not counted.</li>
  <li>JRP cannot fall below zero.</li>
</ul>

<h3>Q: My rank icon or rank-up animation did not appear.</h3>
<ul>
  <li>Check that your JRP actually reached the next rank requirement.</li>
  <li>Check the Ranked Results screen and the Ranked Statistics display.</li>
  <li>ARCHNEMESIS has its own special promotion animation, separate from the regular rank-up animation.</li>
  <li>If the issue continues, report the exact rank, JRP total and what appeared on the OLED.</li>
</ul>

<h3>Q: Where can I see my Ranked progress?</h3>
<p>Open Statistics and view the Ranked Statistics display. It shows your current rank and icon, JRP, current Tournament round, progress toward the next rank, and relevant JRP Shield or Elo Decay information.</p>

<hr>

<h2>👑 6. Boss Rush Problems</h2>

<h3>Q: Why is Boss Rush locked?</h3>
<p>Boss Rush unlocks only after you have defeated the bosses in all four worlds: Jungle Ruins, Desert, Neon City and Space. Unlocking or entering a world alone is not enough.</p>

<h3>Q: Why does Boss Rush start with the Jungle Boss?</h3>
<p>Boss Rush always starts with the Jungle Boss. After each boss is defeated, the next boss appears directly. Normal world exploration is not replayed between boss battles.</p>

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
  <li>Confirm that you completed all four bosses in the same Boss Rush attempt and are checking the account used for that run.</li>
  <li>The Rush Crown remains permanently unlocked for that account after it is awarded.</li>
</ul>

<hr>

<h2>⭐ 7. Player XP, Levels and Golden Snake</h2>

<h3>Q: Why am I not earning Player XP?</h3>
<ul>
  <li>Practice runs do not award XP.</li>
  <li>Eligible rewards include +2 XP for collecting food, +3 XP for collecting a power-up, +20 XP for defeating a World boss and +5 XP for completing an eligible run.</li>
  <li>The Boss Rush completion bonus is +100 XP and is awarded only once per account.</li>
  <li>Check that you are using the account whose XP progress you expect to increase.</li>
</ul>

<h3>Q: Why is Golden Snake still locked?</h3>
<p>Golden Snake unlocks at <strong>Player Level 10</strong>. This is the Player Level progression system, not the in-run game level or Champion Tournament rank. Check your Player Level and XP progress in Account Info.</p>

<h3>Q: Why does my Player Level or XP look different on another account?</h3>
<p>Player XP and Player Level are saved separately for each local account. Log into the account whose progression you want to view.</p>

<hr>

<h2>🎨 8. OLED Theme Customization Problems</h2>

<h3>Q: Which OLED themes are available?</h3>
<p>JDAKE V1.2 ULTRA includes Classic, Neon, Minimal and Retro themes.</p>

<h3>Q: How do I keep my theme changes?</h3>
<ul>
  <li>Open OLED Theme settings and select a theme.</li>
  <li>Use the preview to check the appearance.</li>
  <li>Adjust contrast if needed.</li>
  <li>Select Save and Exit to keep the changes.</li>
  <li>Select Cancel to leave without applying unsaved changes, or Restore Default to return to the default theme settings.</li>
</ul>

<h3>Q: Why does my OLED theme not show colours?</h3>
<p>The SSD1306 used by JDAKE is a monochrome display. Theme customization changes the interface styling and contrast; it does not add colour capability to the hardware.</p>

<hr>

<h2>💻 9. Arduino IDE and Upload Problems</h2>

<h3>Q: My sketch does not compile.</h3>
<ul>
  <li>Read the first error message shown in the Arduino IDE and check the indicated line.</li>
  <li>Check for missing semicolons, braces and parentheses.</li>
  <li>Make sure the required libraries are installed: Wire, EEPROM, Adafruit GFX and Adafruit SSD1306.</li>
  <li>Check that Arduino Mega 2560 is selected as the board.</li>
  <li>Make sure the sketch is complete and has not been accidentally truncated while copying.</li>
</ul>

<h3>Q: I cannot upload the sketch.</h3>
<ul>
  <li>Connect the Arduino Mega 2560 using a working USB data cable.</li>
  <li>Select Arduino Mega or Mega 2560 in the board menu.</li>
  <li>Select the correct serial port.</li>
  <li>Close other programs using the serial port.</li>
  <li>Check the USB connection and driver if the board does not appear.</li>
</ul>

<hr>

<h2>❓ 10. Frequently Asked Questions</h2>

<h3>Q: What board does JDAKE use?</h3>
<p>Arduino Mega 2560.</p>

<h3>Q: What display does JDAKE use?</h3>
<p>An SSD1306 OLED with a resolution of 128 × 64 pixels using I2C communication.</p>

<h3>Q: What controller does JDAKE use?</h3>
<p>An analog joystick module connected to the Arduino Mega 2560.</p>

<h3>Q: How many game modes are available?</h3>
<p>Five: Normal Game, World Mode, Endless, Champion Tournament and Boss Rush.</p>

<h3>Q: Does JDAKE save progress?</h3>
<p>Yes. Supported account, gameplay and customization data are stored locally using the Arduino Mega 2560 EEPROM.</p>

<h3>Q: How many local accounts are supported?</h3>
<p>Up to six local accounts. Each account keeps its own supported progression and customization data.</p>

<h3>Q: Can I customize my snake?</h3>
<p>Yes. Snake Garage includes selectable styles and unlockable skins, including Golden Snake, as well as cosmetic accessories such as Rush Crown.</p>

<h3>Q: Does JDAKE have multiple difficulties?</h3>
<p>Yes. Easy, Normal, Hard and Extreme.</p>

<h3>Q: Is Champion Tournament online multiplayer?</h3>
<p>No. It is an offline, single-player Ranked progression mode. It does not use online matchmaking or multiplayer opponents.</p>

<hr>

<h2>🔍 11. Still Having Problems?</h2>

<p>
  If none of these solutions work, check your wiring,
  review your Arduino IDE error messages and inspect
  the relevant section of your sketch.
</p>

<p>When reporting a problem, include:</p>
<ul>
  <li>A clear description of the issue.</li>
  <li>The Arduino board being used.</li>
  <li>The JDAKE version and the sketch you uploaded.</li>
  <li>Any Arduino IDE error messages or unexpected OLED text.</li>
  <li>Relevant wiring details.</li>
  <li>The steps needed to reproduce the issue.</li>
  <li>For Ranked issues, include your rank, JRP and current round.</li>
  <li>For Boss Rush issues, include the boss you reached and how many lives remained.</li>
</ul>

<hr>

<h2>❤️ JDAKE Support</h2>

<p>
  Thank you for playing JDAKE Snake Game V1.2 ULTRA!
  We hope this guide helps you troubleshoot problems
  and get back to playing.
</p>

<p><strong>Developed by Jaycharan Dheekshadh</strong></p>
