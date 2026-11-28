
<h1>🛠️ JDAKE Snake Game – Troubleshooting & FAQ</h1>

<p>
  Welcome to the official JDAKE troubleshooting guide!
  Having problems with your game? This page covers common
  issues, possible causes and solutions.
</p>

<hr>

<h2>📺 1. OLED Display Problems</h2>

<h3>Q: My OLED screen is completely blank. What should I do?</h3>
<ul>
  <li>Check that the OLED is connected to the correct I2C pins.</li>
  <li>Check the power and GND connections.</li>
  <li>Verify that the display address is 0x3C.</li>
  <li>Make sure the SSD1306 library is installed.</li>
  <li>Check that the display dimensions are set to 128 × 64.</li>
</ul>

<h3>Q: My OLED displays strange graphics or text.</h3>
<ul>
  <li>Check the display initialization code.</li>
  <li>Verify the display dimensions.</li>
  <li>Check for incorrect drawing coordinates.</li>
  <li>Make sure the correct graphics libraries are installed.</li>
</ul>

<h2>🕹️ 2. Joystick Problems</h2>

<h3>Q: My joystick is not responding.</h3>
<ul>
  <li>Check the VRX connection to A0.</li>
  <li>Check the VRY connection to A1.</li>
  <li>Check the button connection to pin 2.</li>
  <li>Verify that the joystick button uses INPUT_PULLUP if required by the sketch.</li>
  <li>Inspect the joystick module for loose connections.</li>
</ul>

<h3>Q: My snake moves in the wrong direction.</h3>
<ul>
  <li>Check the joystick direction mapping.</li>
  <li>Verify the analog input readings.</li>
  <li>Check the direction thresholds in the sketch.</li>
</ul>

<h2>💾 3. EEPROM and Saving Problems</h2>

<h3>Q: My high scores are not saving.</h3>
<ul>
  <li>Check the EEPROM read and write functions.</li>
  <li>Verify the EEPROM addresses.</li>
  <li>Check whether the save function is called after the score changes.</li>
</ul>

<h3>Q: My selected snake skin resets after restarting.</h3>
<ul>
  <li>Check whether the selected skin is written to EEPROM.</li>
  <li>Verify that the correct address is used when saving and loading.</li>
  <li>Check that the selected skin value is within the valid range.</li>
</ul>

<h3>Q: My progress appears to have reset.</h3>
<ul>
  <li>Check the EEPROM initialization and validation logic.</li>
  <li>Verify that EEPROM addresses do not overlap.</li>
  <li>Avoid uploading sketches that intentionally reset saved data.</li>
</ul>

<h2>⚠️ 4. Gameplay Problems</h2>

<h3>Q: My game freezes during gameplay.</h3>
<ul>
  <li>Check for blocking delays in the game loop.</li>
  <li>Inspect joystick input processing.</li>
  <li>Check array boundaries and snake length limits.</li>
  <li>Review memory usage.</li>
</ul>

<h3>Q: Food does not appear correctly.</h3>
<ul>
  <li>Check the food spawning function.</li>
  <li>Verify that food coordinates are inside the game board.</li>
  <li>Check whether food spawning avoids occupied snake positions.</li>
</ul>

<h3>Q: Power-ups are not working.</h3>
<ul>
  <li>Check power-up spawning conditions.</li>
  <li>Verify pickup collision detection.</li>
  <li>Check effect duration and expiration logic.</li>
</ul>

<h2>💻 5. Arduino IDE Problems</h2>

<h3>Q: My sketch does not compile.</h3>
<ul>
  <li>Check for missing semicolons and brackets.</li>
  <li>Make sure all required libraries are installed.</li>
  <li>Check that the correct Arduino board is selected.</li>
  <li>Review the error message in the Arduino IDE.</li>
</ul>

<h3>Q: I cannot upload the sketch.</h3>
<ul>
  <li>Connect the Arduino Mega 2560 using a working USB cable.</li>
  <li>Select Arduino Mega or Mega 2560 in the board menu.</li>
  <li>Select the correct serial port.</li>
  <li>Close other programs using the serial port.</li>
</ul>

<h2>❓ 6. Frequently Asked Questions</h2>

<h3>Q: What board does JDAKE use?</h3>
<p>Arduino Mega 2560.</p>

<h3>Q: What display does JDAKE use?</h3>
<p>SSD1306 OLED with a resolution of 128 × 64 pixels.</p>

<h3>Q: What controller does JDAKE use?</h3>
<p>A joystick module connected to the Arduino.</p>

<h3>Q: Does JDAKE save progress?</h3>
<p>Yes. Supported progress data is stored using EEPROM.</p>

<h3>Q: Can I customise my snake?</h3>
<p>Yes. JDAKE includes a Snake Garage with selectable styles and unlockable skins.</p>

<h3>Q: Does JDAKE have multiple difficulties?</h3>
<p>Yes. Easy, Normal, Hard and Extreme.</p>

<h2>🔍 7. Still Having Problems?</h2>

<p>
  If none of these solutions work, check your wiring,
  review your Arduino IDE error messages and inspect
  the relevant section of your sketch.
</p>

<p>
  When reporting a problem, include:
</p>

<ul>
  <li>A description of the issue.</li>
  <li>The Arduino board being used.</li>
  <li>Any error messages.</li>
  <li>Relevant wiring details.</li>
  <li>The steps needed to reproduce the issue.</li>
</ul>

<hr>

<h2>❤️ JDAKE Support</h2>

<p>
  Thank you for using JDAKE Snake Game!
  We hope this guide helps you get back to playing.
</p>

<p><b>Developed by Jaycharan Dheekshadh</b></p>
