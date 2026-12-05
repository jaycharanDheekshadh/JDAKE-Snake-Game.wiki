
<h1>🎮 JDAKE Snake Game – Official Game Manual</h1>

<p>Welcome to the official <strong>JDAKE Snake Game</strong> manual!</p>

<p>JDAKE is a hardware-based Snake game developed by <strong>Jaycharan Dheekshadh</strong>. It combines classic Snake gameplay with multiple game modes, ranked competition, world exploration, boss battles, achievements, accounts and extensive progression systems.</p>

<p>This manual covers <strong>JDAKE V1.3 SZN-2</strong>, including its ESP32 OLED Edition and ESP32 TFT Edition.</p>

<p><strong>Current Version: V1.3 SZN-2</strong><br>
<strong>Release Date: December 6, 2026</strong></p>

<hr>

<h2>🖥️ 1. Supported Game Editions</h2>

<p>JDAKE V1.3 SZN-2 supports two separately maintained display editions.</p>

<h3>OLED Edition</h3>

<ul>
<li>ESP32 Dev Module</li>
<li>128×64 SSD1306 OLED display</li>
<li>HW-504 joystick</li>
<li>Monochrome OLED interface</li>
<li>OLED-specific display themes</li>
</ul>

<h3>TFT Edition</h3>

<ul>
<li>ESP32 Dev Module</li>
<li>1.9-inch ST7789 colour TFT display</li>
<li>170×320 resolution</li>
<li>HW-504 joystick</li>
<li>Full-colour interface</li>
<li>Colour-coded food and power-ups</li>
<li>World-specific visual environments</li>
</ul>

<p><strong>Important:</strong> OLED and TFT are separate editions. Each has its own sketch, display driver, wiring configuration and interface. The ESP32 runs one edition's firmware at a time.</p>

<hr>

<h2>🕹️ 2. Game Controls</h2>

<table>
<thead>
<tr><th>Control</th><th>Function</th></tr>
</thead>
<tbody>
<tr><td>Joystick Up</td><td>Move the snake upward</td></tr>
<tr><td>Joystick Down</td><td>Move the snake downward</td></tr>
<tr><td>Joystick Left</td><td>Move the snake left</td></tr>
<tr><td>Joystick Right</td><td>Move the snake right</td></tr>
<tr><td>Joystick Button</td><td>Select menu options and perform button actions</td></tr>
</tbody>
</table>

<p>The joystick uses the same control arrangement in both ESP32 editions.</p>

<hr>

<h2>🍎 3. Food Guide</h2>

<p>JDAKE features three types of food collectibles:</p>

<table>
<thead>
<tr><th>Food</th><th>Appearance</th><th>Points</th></tr>
</thead>
<tbody>
<tr><td>Standard Apple</td><td>Small dot</td><td>1</td></tr>
<tr><td>Mid / 5-Point Apple</td><td>Plus mark</td><td>5</td></tr>
<tr><td>Premium Apple</td><td>Star</td><td>10</td></tr>
</tbody>
</table>

<h3>TFT Food Identification</h3>

<p>The TFT Edition uses colour-coded food visuals to make food types easier to identify during gameplay.</p>

<ul>
<li>Standard – regular food.</li>
<li>Mid – medium-value food.</li>
<li>Premium – highest-value food.</li>
</ul>

<p>Collect food to increase your score and progress through the game.</p>

<hr>

<h2>⚡ 4. Power-Ups</h2>

<p>JDAKE contains three power-ups:</p>

<ul>
<li><strong>Shield:</strong> Temporarily protects the snake.</li>
<li><strong>Slow Motion:</strong> Temporarily slows down gameplay.</li>
<li><strong>Double Points:</strong> Doubles points earned from food.</li>
</ul>

<p>Power-up effects last approximately <strong>8 seconds</strong> after collection.</p>

<h3>TFT Power-Up Visuals</h3>

<ul>
<li><strong>Shield:</strong> Cyan protective visual and a barrier around the snake's head.</li>
<li><strong>Slow Motion:</strong> Yellow visual indicator.</li>
<li><strong>Double Points:</strong> Magenta visual indicator.</li>
</ul>

<p><strong>Important:</strong> Only the Shield power-up displays the protective barrier around the snake's head. Slow Motion and Double Points do not activate the barrier.</p>

<p>The barrier disappears when the Shield effect expires.</p>

<p>Use power-ups strategically to improve your performance!</p>

<hr>

<h2>🔥 5. Combo System</h2>

<p>Collect food in succession to build combos.</p>

<p>Higher combos improve opportunities to receive valuable food and power-ups, making gameplay more rewarding.</p>

<p>Keep your combo going to maximise your scoring opportunities!</p>

<hr>

<h2>🏁 6. Difficulty Levels</h2>

<p>JDAKE offers four difficulty settings:</p>

<ul>
<li><strong>Easy:</strong> A relaxed experience for beginners.</li>
<li><strong>Normal:</strong> A balanced challenge.</li>
<li><strong>Hard:</strong> Faster gameplay for experienced players.</li>
<li><strong>Extreme:</strong> The toughest difficulty.</li>
</ul>

<p>Clear difficulties and improve your records to demonstrate your skills.</p>

<hr>

<h2>🎮 7. Game Modes</h2>

<p>JDAKE offers five main game modes:</p>

<ol>
<li><strong>Normal Game:</strong> Enjoy the classic Snake experience and improve your score.</li>
<li><strong>World Mode:</strong> Explore themed worlds, face challenges and battle bosses.</li>
<li><strong>Endless:</strong> Keep playing and aim for your highest possible score.</li>
<li><strong>Champion Tournament:</strong> Enter the single-player ranked challenge and climb through 20 ranks.</li>
<li><strong>Boss Rush:</strong> Fight all four world bosses in a continuous sequence.</li>
</ol>

<p>The Champion Tournament is an offline, single-player progression mode. It does not use online matchmaking or multiplayer opponents.</p>

<h3>Boss Rush Mode</h3>

<p>Boss Rush is an endgame challenge that unlocks after defeating the bosses in all four worlds.</p>

<ul>
<li>Fight the Jungle, Desert, Neon City and Space bosses in sequence.</li>
<li>Boss Rush takes you directly from one boss battle to the next; normal world exploration is not repeated between bosses.</li>
<li>Each boss battle starts with a fresh set of <strong>3 lives</strong>.</li>
<li>Defeat a boss to advance to the next boss with 3 fresh lives.</li>
<li>If you lose all 3 lives during a boss battle, the entire Boss Rush attempt resets to the Jungle Boss.</li>
<li>Defeat all four bosses to complete Boss Rush.</li>
</ul>

<h4>Boss Rush Completion Reward</h4>

<p>Completing Boss Rush unlocks the exclusive <strong>Rush Crown</strong> accessory and awards a one-time <strong>100 Player XP</strong> bonus per account.</p>

<p>The Rush Crown remains permanently unlocked for that account.</p>

<hr>

<h2>🌍 8. Game Worlds</h2>

<p>Explore four themed worlds:</p>

<ol>
<li><strong>Jungle Ruins:</strong> Explore ancient jungle environments.</li>
<li><strong>Desert:</strong> Enter the scorching desert world.</li>
<li><strong>Neon City:</strong> Experience a futuristic neon environment.</li>
<li><strong>Space:</strong> Take your adventure beyond Earth.</li>
</ol>

<h3>World Unlock Requirements</h3>

<table>
<thead>
<tr><th>World</th><th>Unlock Requirement</th></tr>
</thead>
<tbody>
<tr><td>Jungle Ruins</td><td>Available from the start</td></tr>
<tr><td>Desert</td><td>Collect 100 lifetime foods</td></tr>
<tr><td>Neon City</td><td>Clear Normal difficulty</td></tr>
<tr><td>Space</td><td>Clear Hard difficulty</td></tr>
</tbody>
</table>

<p>Complete all four worlds to unlock the special <strong>World Master</strong> snake skin!</p>

<h3>TFT World Environments</h3>

<p>The TFT Edition uses different colour schemes to help distinguish the four environments:</p>

<ul>
<li><strong>Jungle Ruins:</strong> Green environment.</li>
<li><strong>Desert:</strong> Orange environment.</li>
<li><strong>Neon City:</strong> Cyan and neon-inspired environment.</li>
<li><strong>Space:</strong> Purple cosmic environment.</li>
</ul>

<p>World bosses, attacks, obstacles and environmental effects also receive visual styling in the TFT Edition.</p>

<hr>

<h2>🏆 9. Champion Tournament – Ranking System</h2>

<p>The Champion Tournament is JDAKE's offline ranking system.</p>

<p>Your rank is determined by <strong>JDAKE Ranking Points (JRP)</strong>.</p>

<h3>Rank Requirements</h3>

<table>
<thead>
<tr><th>Rank</th><th>Required JRP</th></tr>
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
<tr><td><strong>Archnemesis</strong></td><td><strong>4,000</strong></td></tr>
</tbody>
</table>

<h3>Tournament Round Rules</h3>

<ul>
<li>Each round requires a game score of <strong>10 points</strong> to clear.</li>
<li>Every successfully cleared round awards <strong>+10 JRP</strong>.</li>
<li>There are 10 rounds in each cycle.</li>
<li>After Round 10, the round counter returns to Round 1.</li>
<li>Rank promotions happen when total JRP reaches the next rank requirement.</li>
<li><strong>JRP is never reset when you rank up.</strong></li>
</ul>

<h3>Ranked Match Restrictions</h3>

<ul>
<li>Only the standard <strong>1-point apple</strong> appears.</li>
<li>5-point and 10-point apples are disabled.</li>
<li>Power-ups are disabled and cannot spawn or be collected.</li>
<li>A round requires exactly <strong>10 points</strong> to clear.</li>
</ul>

<h3>Rank Icons and Rank-Up Animations</h3>

<ul>
<li>Each of the 20 Tournament ranks has a rank icon displayed with its rank information.</li>
<li>Rank icons appear in the Ranked display and Ranked Statistics.</li>
<li>Promotions trigger a rank-up animation and announce the new rank.</li>
<li>Reaching <strong>ARCHNEMESIS</strong> triggers its own special promotion animation.</li>
</ul>

<h3>Ranked Statistics</h3>

<p>The Ranked display in Statistics shows your current rank and icon, JRP, current round and progress toward the next rank. It also shows relevant JRP Shield or decay information when applicable.</p>

<h3>JRP Shield</h3>

<p>The JRP Shield is a Ranked protection feature. It is separate from the regular in-game Shield power-up.</p>

<ul>
<li>It can protect you from one JRP deduction caused by a failed Tournament round.</li>
<li>Only one shield charge can be stored at a time; charges do not stack.</li>
<li>The JRP Shield is available below <strong>Gold I</strong>.</li>
<li>A used charge recharges after 2 hours of powered-on time.</li>
<li>JRP Shield does not protect against Elo Decay.</li>
</ul>

<h3>JRP Decay (Elo Decay)</h3>

<ul>
<li>Decay applies at <strong>Gold I and above</strong>.</li>
<li>After every 2 hours of Ranked inactivity, <strong>100 JRP</strong> is deducted.</li>
<li>A warning appears 15 minutes before the next deduction.</li>
<li>Playing a Ranked round resets the inactivity timer.</li>
<li>JRP cannot fall below zero.</li>
<li>The timer counts powered-on time; time while the ESP32 is switched off is not counted.</li>
</ul>

<h3>Failure Penalties</h3>

<p>Failing a Tournament round sends you back to Round 1 and deducts JRP.</p>

<table>
<thead>
<tr><th>Rank</th><th>Failure Penalty</th></tr>
</thead>
<tbody>
<tr><td>Bronze I</td><td>-4 JRP</td></tr>
<tr><td>Bronze II through Iron III</td><td>-20 JRP</td></tr>
<tr><td>Nemesis</td><td>-25 JRP</td></tr>
<tr><td>Archnemesis</td><td>-50 JRP</td></tr>
</tbody>
</table>

<p>JRP cannot fall below zero. Your rank is recalculated after a penalty, so losing enough JRP can result in a demotion.</p>

<h3>Tournament Progress Saving</h3>

<p>Your Tournament progress is saved for each player account:</p>

<ul>
<li>Current rank</li>
<li>Current round</li>
<li>Total JRP</li>
</ul>

<hr>

<h2>📅 10. Season 2 – Seasonal Progression</h2>

<p>JDAKE V1.3 SZN-2 introduces the second season of the Champion Tournament.</p>

<h3>Season 2 Rank Reset</h3>

<ul>
<li>At the beginning of Season 2, eligible account ranks are reset to <strong>Bronze I</strong>.</li>
<li>The Season 2 reset is performed only once per account.</li>
<li>Season 1 legacy eligibility is recorded before the reset.</li>
<li>Previously earned permanent Player Titles are not removed by the seasonal rank reset.</li>
</ul>

<h3>Season 1 Legacy Reward</h3>

<p>Accounts that reached <strong>ARCHNEMESIS</strong> during Season 1 qualify for a special permanent legacy reward.</p>

<p>The reward is recorded and awarded only once per eligible account.</p>

<p>The corresponding Player Title is <strong>SEASON 1 ARCHNEMESIS</strong>.</p>

<h3>Future Season Reward</h3>

<p>Players who reach ARCHNEMESIS during Season 2 are planned to receive the special <strong>SZN-2 ARCHNEMESIS</strong> title in a future version, V1.6 SZN-3.</p>

<p>This future title is not an available V1.3 SZN-2 reward.</p>

<hr>

<h2>🏅 11. Achievements</h2>

<p>Complete achievements by reaching milestones, collecting food, using power-ups and progressing through the game.</p>

<p>The nine achievements are:</p>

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

<p>Earn achievements, medals and special rewards.</p>

<p>Completing the required achievements and difficulty clears unlocks the <strong>Champion</strong> snake skin.</p>

<h3>Player XP and Levels</h3>

<p>Player XP is a separate progression system from the in-run game level and Tournament JRP. Earn XP through eligible gameplay and use it to increase your Player Level.</p>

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

<p>Practice runs do not award XP. The Boss Rush completion bonus is awarded only once per account.</p>

<p>The XP required for the next Player Level increases by 50 XP per level, starting at 100 XP:</p>

<ul>
<li>Level 1 to Level 2: 100 XP</li>
<li>Level 2 to Level 3: 150 XP</li>
<li>Level 3 to Level 4: 200 XP</li>
<li>Level 9 to Level 10: 500 XP</li>
</ul>

<p>Reach <strong>Player Level 10</strong> to unlock the exclusive <strong>Golden Snake</strong> skin.</p>

<hr>

<h2>👑 12. Player Titles</h2>

<p>Player Titles are collectible account-specific rewards introduced in V1.3 SZN-2.</p>

<p>Titles are unlocked automatically when their requirements are met. Unlocking a new title does not automatically replace the currently equipped title.</p>

<p>Players can open the title collection under Account Settings and manually equip or unequip a title.</p>

<h3>Available Player Titles</h3>

<table>
<thead>
<tr><th>Title</th><th>Unlock Requirement</th></tr>
</thead>
<tbody>
<tr><td>ROOKIE</td><td>Default title</td></tr>
<tr><td>FOOD HUNTER</td><td>Collect 100 lifetime foods</td></tr>
<tr><td>COMBO MASTER</td><td>Complete the Combo Master achievement</td></tr>
<tr><td>VETERAN</td><td>Complete the Veteran achievement</td></tr>
<tr><td>WORLD CONQUEROR</td><td>Defeat all four World bosses</td></tr>
<tr><td>BOSS BREAKER</td><td>Complete Boss Rush</td></tr>
<tr><td>GOLDEN LEGEND</td><td>Reach Player Level 10</td></tr>
<tr><td>SILVER STAR</td><td>Reach Silver I</td></tr>
<tr><td>GOLD ELITE</td><td>Reach Gold I</td></tr>
<tr><td>PLATINUM ACE</td><td>Reach Platinum III</td></tr>
<tr><td>DIAMOND DOMINATOR</td><td>Reach Diamond III</td></tr>
<tr><td>IRON WARLORD</td><td>Reach Iron III</td></tr>
<tr><td>NEMESIS</td><td>Reach Nemesis</td></tr>
<tr><td>SEASON 1 ARCHNEMESIS</td><td>Reach ARCHNEMESIS during Season 1</td></tr>
</tbody>
</table>

<p>Player Titles remain saved permanently for the account once unlocked.</p>

<p>The future <strong>SZN-2 ARCHNEMESIS</strong> title is reserved for V1.6 SZN-3.</p>

<hr>

<h2>🐍 13. Snake Garage</h2>

<p>Visit the Snake Garage to browse, unlock and select snake styles.</p>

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

<p>Some cosmetic rewards are earned through Daily Tasks, achievements, Secret Quests, World completion, Player Level progression and Boss Rush completion.</p>

<h3>Accessories</h3>

<p>Customise your snake with available accessories:</p>

<ul>
<li>Crown</li>
<li>Horns</li>
<li>Helmet</li>
<li>Antenna</li>
<li>Halo</li>
<li>Rush Crown — awarded for completing Boss Rush</li>
</ul>

<p>Accessory unlock requirements are displayed in the Accessories section.</p>

<hr>

<h2>📅 14. Daily Tasks</h2>

<p>Complete three daily objectives to earn special cosmetic rewards.</p>

<table>
<thead>
<tr><th>Daily Task</th><th>Target</th><th>Skin Reward</th></tr>
</thead>
<tbody>
<tr><td>Eat Foods</td><td>20</td><td>Flame</td></tr>
<tr><td>Collect Power-Ups</td><td>3</td><td>Frost</td></tr>
<tr><td>Reach Combo Tier 3</td><td>Tier 3</td><td>Toxic</td></tr>
</tbody>
</table>

<p>Daily Tasks show current progress and the remaining time until the next daily reset.</p>

<p>The three daily reward skins are tied to their respective challenge cycle.</p>

<hr>

<h2>🔐 15. Account System</h2>

<p>JDAKE includes a local account system for player profiles.</p>

<h3>Account Features</h3>

<ul>
<li>Sign up for a new account.</li>
<li>Log in to an existing account.</li>
<li>Support for up to <strong>6 local accounts</strong>.</li>
<li>Change your display name in Account Settings.</li>
<li>Change your password in Account Settings.</li>
<li>Maintain individual player progression and customization.</li>
<li>Collect and equip Player Titles.</li>
</ul>

<p>Your account allows you to maintain your own game progress and customization on the same device.</p>

<hr>

<h2>🕵️ 16. Secret Quests and Medal Collection</h2>

<p>Secret Quests provide additional objectives beyond normal achievements.</p>

<p>Complete special challenges to unlock extra rewards, including the <strong>Phantom</strong> snake skin and cosmetic accessories.</p>

<p>The Medal Collection stores medals earned through special gameplay milestones.</p>

<hr>

<h2>📊 17. Statistics</h2>

<p>Visit the Statistics menu to review your gameplay records.</p>

<p>Tracked statistics include:</p>

<ul>
<li>Lifetime foods collected</li>
<li>Lifetime power-ups collected</li>
<li>Total games played</li>
<li>Best combo</li>
</ul>

<h3>Ranked Statistics</h3>

<p>The Ranked Statistics display provides a dedicated view of your Champion Tournament progress, including:</p>

<ul>
<li>Current rank and rank icon</li>
<li>Current JRP</li>
<li>Current Tournament round</li>
<li>Progress toward the next rank</li>
<li>JRP Shield and Elo Decay status, when applicable</li>
</ul>

<hr>

<h2>💾 18. Saving Your Progress</h2>

<p>JDAKE uses non-volatile storage to save supported game progress and customization data across restarts.</p>

<h3>ESP32 Editions</h3>

<p>The ESP32 OLED and TFT editions use EEPROM-compatible storage.</p>

<h3>Legacy Arduino Mega Editions</h3>

<p>Older Arduino Mega 2560 releases use the Mega's built-in EEPROM memory.</p>

<h3>Supported Saved Data</h3>

<ul>
<li>Account information and player progression</li>
<li>High scores and lifetime statistics</li>
<li>Achievements and difficulty clears</li>
<li>World and Secret Quest progression</li>
<li>Daily challenge progress</li>
<li>Unlocked snake styles and accessories</li>
<li>Player XP and Player Level</li>
<li>Player Titles</li>
<li>Display theme and customization settings</li>
<li>Champion Tournament rank, round and JRP</li>
<li>Supported Ranked protection data</li>
<li>Boss Rush completion reward unlock</li>
<li>Seasonal progression and legacy eligibility</li>
</ul>

<p>Progress is stored locally on the board. It is not automatically synchronized to the cloud or transferred between hardware platforms.</p>

<p><strong>Important:</strong> Back up important progress before changing hardware, editions or save layouts.</p>

<hr>

<h2>🎨 19. Display Customization</h2>

<h3>OLED Theme Customization</h3>

<p>Customize the appearance of the SSD1306 OLED interface through OLED Theme settings.</p>

<h4>Available OLED Themes</h4>

<ul>
<li><strong>Classic:</strong> Standard JDAKE interface style.</li>
<li><strong>Neon:</strong> Arcade-inspired interface style.</li>
<li><strong>Minimal:</strong> Simpler, cleaner interface style.</li>
<li><strong>Retro:</strong> Pixel-inspired interface style.</li>
</ul>

<h4>OLED Display Options</h4>

<ul>
<li>Preview a theme before saving it.</li>
<li>Adjust OLED contrast.</li>
<li>Save and exit to keep your changes.</li>
<li>Cancel to leave without applying unsaved changes.</li>
<li>Restore default theme settings.</li>
</ul>

<p>OLED themes change the interface appearance; they do not add colour to the monochrome display.</p>

<h3>TFT Colour Interface</h3>

<p>The TFT Edition uses the ST7789 colour display to provide a full-colour game interface.</p>

<ul>
<li>Colour-coded food identification.</li>
<li>Distinct power-up visuals.</li>
<li>World-specific colour environments.</li>
<li>Colourful boss and environmental effects.</li>
<li>Shield-only protective barrier around the snake's head.</li>
</ul>

<p>The TFT display system is maintained separately from the OLED theme system.</p>

<hr>

<h2>🔧 20. Hardware Requirements</h2>

<h3>Current ESP32 OLED Edition</h3>

<ul>
<li>ESP32 Dev Module</li>
<li>GM009605V4.3 SSD1306 128×64 OLED</li>
<li>HW-504 joystick</li>
<li>Jumper wires</li>
<li>USB data cable</li>
</ul>

<h3>Current ESP32 TFT Edition</h3>

<ul>
<li>ESP32 Dev Module</li>
<li>1.9-inch ST7789 TFT, 170×320</li>
<li>HW-504 joystick</li>
<li>Jumper wires</li>
<li>USB data cable</li>
</ul>

<h3>Legacy Arduino Mega 2560 Edition</h3>

<ul>
<li>Arduino Mega 2560</li>
<li>GM009605V4.3 SSD1306 OLED</li>
<li>HW-504 joystick</li>
<li>Jumper wires</li>
</ul>

<hr>

<h2>🔌 21. ESP32 OLED Edition Connections</h2>

<h3>SSD1306 OLED – GM009605V4.3</h3>

<table>
<thead>
<tr><th>OLED Pin</th><th>ESP32 Dev Module</th></tr>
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
<tr><th>Joystick Pin</th><th>ESP32 Pin</th></tr>
</thead>
<tbody>
<tr><td>GND</td><td>GND</td></tr>
<tr><td>VCC</td><td>3.3V</td></tr>
<tr><td>VRX</td><td>GPIO 34</td></tr>
<tr><td>VRY</td><td>GPIO 35</td></tr>
<tr><td>SW</td><td>GPIO 27</td></tr>
</tbody>
</table>

<p>Initialize I²C using:</p>

<pre><code>Wire.begin(23, 21); // SDA, SCL</code></pre>

<hr>

<h2>🔌 22. ESP32 TFT Edition Connections</h2>

<h3>1.9-inch ST7789 TFT – 170×320</h3>

<table>
<thead>
<tr><th>TFT Pin</th><th>ESP32 Pin</th></tr>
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

<h3>HW-504 Joystick</h3>

<table>
<thead>
<tr><th>Joystick Pin</th><th>ESP32 Pin</th></tr>
</thead>
<tbody>
<tr><td>GND</td><td>GND</td></tr>
<tr><td>VCC</td><td>3.3V</td></tr>
<tr><td>VRX</td><td>GPIO 34</td></tr>
<tr><td>VRY</td><td>GPIO 35</td></tr>
<tr><td>SW</td><td>GPIO 27</td></tr>
</tbody>
</table>

<p><strong>Communication:</strong> The TFT uses SPI. Its SCL and SDA labels refer to SPI clock and MOSI, not I²C signals.</p>

<hr>

<h2>🕹️ 23. Legacy Hardware – Arduino Mega 2560</h2>

<p>The Arduino Mega 2560 was used by earlier JDAKE releases, including V1.1 ULTRA and V1.2 ULTRA.</p>

<p>It remains documented for players using the older Arduino Mega edition.</p>

<p><strong>Important:</strong> The Mega 2560 is legacy hardware and is not the target board for the V1.3 SZN-2 ESP32 editions.</p>

<h3>Legacy OLED Connections</h3>

<table>
<thead>
<tr><th>OLED Pin</th><th>Arduino Mega 2560</th></tr>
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
<tr><th>Joystick Pin</th><th>Arduino Mega 2560</th></tr>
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

<h2>🔌 24. Hardware and Safety Notes</h2>

<ul>
<li>The ESP32 is the intended platform for V1.3 SZN-2.</li>
<li>ESP32 GPIO pins operate at 3.3V and are not 5V tolerant.</li>
<li>Power the ESP32 joystick from 3.3V, not 5V.</li>
<li>Do not connect the OLED and TFT simultaneously using their current shared GPIO assignments without redesigning the wiring.</li>
<li>The OLED uses I²C communication.</li>
<li>The TFT uses SPI communication.</li>
<li>Other development boards may require different wiring, code changes and memory adjustments.</li>
</ul>

<hr>

<h2>💡 25. Tips &amp; Tricks</h2>

<ul>
<li>Plan your movements before turning.</li>
<li>Avoid running into walls or your own snake.</li>
<li>Use power-ups strategically.</li>
<li>Build combos to improve bonus opportunities.</li>
<li>Identify standard, mid and premium food before collecting it.</li>
<li>Complete achievements and daily tasks.</li>
<li>Explore all four worlds.</li>
<li>Try different difficulties to improve your skills.</li>
<li>In Champion Tournament, keep earning JRP and protect your rank!</li>
<li>Use your Shield carefully when facing difficult situations.</li>
</ul>

<hr>

<h2>❤️ 26. Happy Gaming!</h2>

<p>Thank you for playing <strong>JDAKE Snake Game V1.3 SZN-2!</strong></p>

<p>From the original Arduino Mega 2560 edition to the new ESP32 OLED and TFT editions, JDAKE continues to evolve.</p>

<h3>Play. Progress. Become a Champion.</h3>

<p><strong>Developed by Jaycharan Dheekshadh</strong></p>

<p><strong>One game. Two display editions. Endless challenges. 🐍</strong></p>
