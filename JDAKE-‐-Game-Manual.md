<h1>🎮 JDAKE Snake Game – Official Game Manual</h1>

<p>Welcome to the official <strong>JDAKE Snake Game</strong> manual!</p>

<p>JDAKE is a hardware-based Snake game developed by <strong>Jaycharan Dheekshadh</strong>. It combines classic Snake gameplay with 11 game modes, ranked competition, world exploration, Adaptive Boss AI battles, an offline Wi-Fi leaderboard, achievements, accounts and extensive progression systems.</p>

<p>This manual covers <strong>JDAKE V1.4 ULTRA</strong>, including its ESP32 OLED Edition and ESP32 TFT Edition.</p>

<p><strong>Current Version: V1.4 ULTRA</strong><br>
<strong>Version Date: December 10, 2026</strong></p>

<hr>

<h2>🖥️ 1. Supported Game Editions</h2>

<p>JDAKE V1.4 ULTRA supports two separately maintained display editions.</p>

<h3>OLED Edition</h3>

<ul>
<li>ESP32 Dev Module / ESP32-WROOM</li>
<li>128×64 SSD1306 OLED display</li>
<li>HW-504 joystick</li>
<li>Monochrome OLED interface</li>
<li>OLED-specific display themes</li>
<li>Custom startup screens</li>
<li>Hardware diagnostics</li>
</ul>

<h3>TFT Edition</h3>

<ul>
<li>ESP32 Dev Module / ESP32-WROOM</li>
<li>1.9-inch ST7789 colour TFT display</li>
<li>170×320 native resolution</li>
<li>Landscape runtime: 320×170 (streamed via a 640-byte scanline buffer)</li>
<li>HW-504 joystick</li>
<li>Full-colour RGB565 interface</li>
<li>Colour-coded food and power-ups</li>
<li>World-specific visual environments</li>
<li>Shield-specific protective barrier around the snake's head</li>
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

<p>JDAKE features three types of food collectibles.</p>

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

<p>The TFT Edition uses colour-coded food visuals to make each apple tier easier to identify during gameplay.</p>

<ul>
<li><strong>Standard (Red):</strong> Regular 1-point food.</li>
<li><strong>Mid (Orange):</strong> Medium-value 5-point food.</li>
<li><strong>Premium (Yellow):</strong> Highest-value 10-point food.</li>
</ul>

<p>Collect food to increase your score and progress through the game.</p>

<p><strong>Ranked restriction:</strong> Champion Tournament uses only standard 1-point apples. Five-point and ten-point apples are disabled in this mode.</p>

<hr>

<h2>⚡ 4. Power-Ups</h2>

<p>JDAKE contains three power-ups.</p>

<ul>
<li><strong>Shield:</strong> Temporarily protects the snake from a collision.</li>
<li><strong>Slow Motion:</strong> Temporarily slows down gameplay.</li>
<li><strong>Double Points:</strong> Doubles points earned from food.</li>
</ul>

<p>Power-up effects last approximately <strong>8 seconds</strong> after collection.</p>

<p>Power-up objects remain available on the board for approximately 9 seconds before disappearing.</p>

<h3>TFT Power-Up Visuals</h3>

<ul>
<li><strong>Shield:</strong> Cyan protective visual and a barrier around the snake's head.</li>
<li><strong>Slow Motion:</strong> Yellow visual indicator.</li>
<li><strong>Double Points:</strong> Magenta visual indicator.</li>
</ul>

<p><strong>Important:</strong> Only the Shield power-up displays the protective barrier around the snake's head. Slow Motion and Double Points do not activate the barrier.</p>

<p>The barrier disappears when the Shield effect expires.</p>

<p>Use power-ups strategically to improve your performance!</p>

<p><strong>Ranked restriction:</strong> Power-ups cannot spawn or be collected in Champion Tournament.</p>

<hr>

<h2>🔥 5. Combo System</h2>

<p>Collect food in succession to build combos.</p>

<p>Higher combos improve the probability of receiving valuable food and power-ups.</p>

<p>The combo multiplier increases according to consecutive food collections. Combos expire after a period without collecting food.</p>

<p>Keep your combo going to maximise your scoring opportunities!</p>

<hr>

<h2>🏁 6. Difficulty Levels</h2>

<p>JDAKE offers four difficulty settings.</p>

<ul>
<li><strong>Easy:</strong> A relaxed experience for beginners.</li>
<li><strong>Normal:</strong> A balanced challenge.</li>
<li><strong>Hard:</strong> Faster gameplay for experienced players.</li>
<li><strong>Extreme:</strong> The toughest difficulty.</li>
</ul>

<p>Complete difficulties and improve your records to demonstrate your skills and appear on the Wi-Fi Leaderboard.</p>

<p>In Normal Mode, reaching a score of 100 clears the selected difficulty.</p>

<hr>

<h2>🎮 7. Game Modes</h2>

<p>JDAKE V1.4 ULTRA offers <strong>11 game modes</strong>.</p>

<ol>
<li><strong>Normal Game:</strong> Enjoy the classic Snake experience and improve your score.</li>
<li><strong>World Mode:</strong> Explore five themed worlds, face obstacles and battle Adaptive Boss AI encounters.</li>
<li><strong>Endless:</strong> Keep playing and aim for your highest possible score.</li>
<li><strong>Champion Tournament:</strong> Enter the single-player Ranked challenge and climb through 20 ranks.</li>
<li><strong>Boss Rush:</strong> Fight all five world bosses in a continuous sequence.</li>
<li><strong>Rival Snake:</strong> An AI rival snake enters the arena—force it to crash or reach a <strong>score of 50</strong> before it does!</li>
<li><strong>Blackout Mode:</strong> Navigate the arena with only a small circular light radius around your snake's head.</li>
<li><strong>Enemy Wave:</strong> Defeat <strong>10 escalating waves</strong> of up to 3 AI enemy snakes (<strong>Scout</strong>, <strong>Hunter</strong>, and <strong>Blocker</strong>) ranging from easy to hard.</li>
<li><strong>Infection Mode:</strong> Your body becomes infected (highlighted in magenta on the TFT Edition)—collect <strong>8 foods within 60 seconds</strong> before the infection spreads from tail to head!</li>
<li><strong>Last Seconds:</strong> Start with a <strong>30-second</strong> timer on the top HUD—every food collected adds <strong>+2 seconds</strong> (capped at 45 seconds). Survive and set a record!</li>
<li><strong>Starvation Mode:</strong> Start with 6 segments and watch the <strong>H</strong> hunger timer on the HUD—every <strong>4 seconds</strong> without eating removes 1 tail segment. Lose all segments and it is game over.</li>
</ol>

<p>The Champion Tournament is an offline, single-player progression mode. It does not use online matchmaking or multiplayer opponents.</p>

<h3>⚔️ Boss Rush Mode – Five Stages</h3>

<p>Boss Rush is an endgame challenge that unlocks after defeating the bosses in all four original worlds.</p>

<table>
<thead>
<tr><th>Stage</th><th>World</th><th>Boss</th><th>Health</th></tr>
</thead>
<tbody>
<tr><td>1/5</td><td>Jungle Ruins</td><td>Jungle Boss</td><td>8 HP</td></tr>
<tr><td>2/5</td><td>Desert</td><td>Desert Boss</td><td>8 HP</td></tr>
<tr><td>3/5</td><td>Neon City</td><td>Neon Boss</td><td>8 HP</td></tr>
<tr><td>4/5</td><td>Space</td><td>Space Boss</td><td>8 HP</td></tr>
<tr><td>5/5</td><td>Abyssal Depths</td><td>Abyssal Leviathan</td><td>20 HP</td></tr>
</tbody>
</table>

<h3>Boss Rush Rules</h3>

<ul>
<li>Boss Rush contains five consecutive boss battles.</li>
<li>Each boss encounter starts with <strong>3 lives</strong>.</li>
<li>Defeat a boss to advance to the next stage with 3 fresh lives.</li>
<li>Boss Rush takes you directly from one boss battle to the next. Normal world exploration is not repeated between bosses.</li>
<li><strong>Adaptive Boss AI:</strong> Bosses track your recent movement tendencies and counter dominant routes with horizontal beams, vertical beams, or targeted bursts.</li>
<li>Attack intensity increases as boss health decreases.</li>
<li>If you lose all 3 lives during a boss battle, the entire Boss Rush attempt resets to Stage 1.</li>
<li>Boss Rush progress is not saved as a suspended run.</li>
</ul>

<h3>Boss Rush Completion Rewards</h3>

<p>Completing Boss Rush for the first time unlocks:</p>

<ul>
<li><strong>RUSH CROWN:</strong> Exclusive permanent accessory.</li>
<li><strong>100 Bonus Player XP:</strong> Awarded once per account.</li>
</ul>

<p>Boss defeats also award Player XP during the challenge.</p>

<p>Once unlocked, the Rush Crown remains permanently available for that account.</p>

<hr>

<h2>🌍 8. Game Worlds</h2>

<p>JDAKE features <strong>five themed worlds</strong>.</p>

<ol>
<li><strong>Jungle Ruins:</strong> Explore ancient jungle environments.</li>
<li><strong>Desert:</strong> Enter the scorching desert world.</li>
<li><strong>Neon City:</strong> Experience a futuristic neon environment.</li>
<li><strong>Space:</strong> Take your adventure beyond Earth.</li>
<li><strong>Abyssal Depths:</strong> Explore a mysterious underwater environment.</li>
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
<tr><td>Abyssal Depths</td><td>Complete all four original worlds</td></tr>
</tbody>
</table>

<h3>🌊 World 5 – Abyssal Depths</h3>

<p>Abyssal Depths is the fifth world introduced in the expanded world system.</p>

<p>Features include:</p>

<ul>
<li>Underwater-themed environments.</li>
<li>Deep ocean visual styling.</li>
<li>Bubbles and coral structures.</li>
<li>Pressure vents.</li>
<li>Abyssal obstacles and hazards.</li>
<li>Abyssal Leviathan boss encounter.</li>
</ul>

<h3>Abyssal Leviathan</h3>

<p>The Abyssal Leviathan is the final boss of the fifth world.</p>

<ul>
<li>20 HP</li>
<li>Adaptive Boss AI attack patterns</li>
<li>Escalating attack phases</li>
<li>Unique underwater boss environment</li>
</ul>

<h3>TFT World Environments</h3>

<p>The TFT Edition uses different colour schemes to help distinguish the five environments.</p>

<ul>
<li><strong>Jungle Ruins:</strong> Green environment.</li>
<li><strong>Desert:</strong> Orange environment.</li>
<li><strong>Neon City:</strong> Cyan and neon-inspired environment.</li>
<li><strong>Space:</strong> Purple cosmic environment.</li>
<li><strong>Abyssal Depths:</strong> Deep ocean blue and bioluminescent cyan.</li>
</ul>

<p>World bosses, attacks, obstacles and environmental effects also receive visual styling in the TFT Edition.</p>

<h3>World Completion Rewards</h3>

<p>Completing all five worlds unlocks the <strong>World Master</strong> snake skin and the corresponding World Conqueror Player Title.</p>

<hr>

<h2>🏆 9. Champion Tournament – Ranking System</h2>

<p>The Champion Tournament is JDAKE's offline Ranked system.</p>

<p>Your rank is determined by <strong>JDAKE Ranked Points (JRP)</strong>.</p>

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
<tr><td><strong>ARCHNEMESIS</strong></td><td><strong>4,000</strong></td></tr>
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
<li>The round counter progresses independently of rank promotions.</li>
</ul>

<h3>Ranked Match Restrictions</h3>

<ul>
<li>Only the standard 1-point apple appears.</li>
<li>5-point and 10-point apples are disabled.</li>
<li>Power-ups cannot spawn or be collected.</li>
<li>Each round requires exactly 10 points to clear.</li>
<li>The normal +10 level-up scoring bonus is disabled in Ranked.</li>
</ul>

<h3>Rank Icons and Rank-Up Animations</h3>

<ul>
<li>Each of the 20 Tournament ranks has a rank icon.</li>
<li>Rank icons appear with relevant Ranked information.</li>
<li>Promotions trigger a rank-up animation and announce the new rank.</li>
<li>Reaching <strong>ARCHNEMESIS</strong> triggers its own special promotion animation.</li>
</ul>

<h3>Ranked Statistics</h3>

<p>The Ranked Statistics display provides information about:</p>

<ul>
<li>Current rank and rank icon.</li>
<li>Current JRP.</li>
<li>Current Tournament round.</li>
<li>Progress toward the next rank.</li>
<li>JRP Shield status, when applicable.</li>
<li>Elo Decay status, when applicable.</li>
</ul>

<h3>JRP Shield</h3>

<p>The JRP Shield is a Ranked protection feature. It is separate from the regular in-game Shield power-up.</p>

<ul>
<li>It is available below <strong>Gold I</strong>.</li>
<li>It starts with one available charge.</li>
<li>It protects against one JRP deduction caused by a failed Tournament round.</li>
<li>Only one shield charge can be stored at a time; charges do not stack.</li>
<li>A used charge recharges after 2 hours of active powered-on time.</li>
<li>JRP Shield does not protect against Elo Decay.</li>
</ul>

<h3>JRP Decay (Elo Decay)</h3>

<ul>
<li>Decay applies at <strong>Gold I and above</strong>.</li>
<li>After every 2 hours (120 minutes) of Ranked inactivity, <strong>100 JRP</strong> is deducted.</li>
<li>A warning appears 15 minutes before the next deduction.</li>
<li>Playing a Ranked round resets the inactivity timer.</li>
<li>JRP cannot fall below zero.</li>
<li>The timer counts powered-on time; time while the ESP32 is switched off is not counted.</li>
</ul>

<h3>Failure Penalties</h3>

<p>Failing a Tournament round sends you back to Round 1 and deducts JRP unless a ready JRP Shield blocks the deduction.</p>

<table>
<thead>
<tr><th>Rank</th><th>Failure Penalty</th></tr>
</thead>
<tbody>
<tr><td>Bronze I</td><td>-4 JRP</td></tr>
<tr><td>Bronze II through Iron III</td><td>-20 JRP</td></tr>
<tr><td>Nemesis</td><td>-25 JRP</td></tr>
<tr><td>ARCHNEMESIS</td><td>-50 JRP</td></tr>
</tbody>
</table>

<p>JRP cannot fall below zero. Your rank is recalculated after a penalty, so losing enough JRP can result in demotion.</p>

<h3>Tournament Progress Saving</h3>

<p>Your Tournament progress is saved separately for each player account:</p>

<ul>
<li>Current rank.</li>
<li>Current round.</li>
<li>Total JRP.</li>
<li>Ranked Record Book statistics.</li>
<li>JRP Shield and inactivity data.</li>
</ul>

<hr>

<h2>📅 10. Season 2 – Seasonal Progression</h2>

<p>Season 2 of the Champion Tournament continues in V1.4 ULTRA.</p>

<h3>Season 2 Rank Reset</h3>

<ul>
<li>Eligible accounts begin Season 2 at <strong>Bronze I</strong>.</li>
<li>The Season 2 reset is performed only once per account.</li>
<li>The previous saved rank is recorded as the verifiable Season 1 rank snapshot during migration.</li>
<li>Previously earned permanent titles and other progression rewards are preserved.</li>
<li>XP, worlds, achievements, Boss Rush rewards, cosmetics and daily progression are not cleared by the Ranked reset.</li>
</ul>

<h3>Season 1 Legacy Reward</h3>

<p>Accounts whose saved Season 1 rank snapshot reached <strong>ARCHNEMESIS</strong> qualify for a special permanent legacy reward.</p>

<p>The reward is recorded and awarded only once per eligible account.</p>

<p>The corresponding Player Title is <strong>SEASON 1 ARCHNEMESIS</strong>, together with its special Season Crown accessory.</p>

<h3>Future Season Reward</h3>

<p>Players who reach ARCHNEMESIS during Season 2 are planned to receive the special <strong>SZN-2 ARCHNEMESIS</strong> legacy title in V1.6 SZN-3.</p>

<p>This future title is reserved and is not yet unlockable.</p>

<hr>

<h2>📘 11. Ranked Record Book</h2>

<p>The Ranked Record Book tracks your competitive performance during Season 2.</p>

<h3>Recorded Statistics</h3>

<ul>
<li>Season peak JRP.</li>
<li>Total Ranked wins.</li>
<li>Best win streak.</li>
<li>Current win streak.</li>
<li>Ranked failures.</li>
</ul>

<p>The record information is saved independently for each local account.</p>

<p>Season 2 peak-rank information is also retained for future seasonal progression and legacy rewards.</p>

<hr>

<h2>🏅 12. Achievements</h2>

<p>Complete achievements by reaching milestones, collecting food, using power-ups and progressing through the game.</p>

<p>JDAKE contains nine achievements:</p>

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

<p>Earn achievements and special rewards by completing their requirements.</p>

<p>Unlocking all nine achievements and clearing all four difficulties unlocks the <strong>Champion</strong> snake skin.</p>

<hr>

<h2>⭐ 13. Player XP and Level Progression</h2>

<p>Player XP is a separate progression system from the in-run game level and Tournament JRP.</p>

<h3>XP Rewards</h3>

<table>
<thead>
<tr><th>Action</th><th>XP Earned</th></tr>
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

<p>Player XP is saved separately for each account.</p>

<p>Practice runs do not award Player XP or eligible run-completion rewards.</p>

<h3>Level Requirements</h3>

<p>The XP required for the next Player Level increases by 50 XP per level, starting at 100 XP.</p>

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

<p>Reach <strong>Player Level 10</strong> to unlock the exclusive <strong>Golden Snake</strong> skin.</p>

<hr>

<h2>👑 14. Player Titles</h2>

<p>Player Titles are collectible account-specific rewards.</p>

<p>Titles are unlocked automatically when their requirements are met. Unlocking a new title does not automatically replace the currently equipped title.</p>

<p>Players can open the title collection through Account Settings and manually equip or unequip available titles.</p>

<h3>Active Player Titles</h3>

<table>
<thead>
<tr><th>Title</th><th>Unlock Requirement</th></tr>
</thead>
<tbody>
<tr><td>ROOKIE</td><td>Available by default</td></tr>
<tr><td>FOOD HUNTER</td><td>Collect 100 lifetime foods</td></tr>
<tr><td>COMBO MASTER</td><td>Complete the Combo Master achievement</td></tr>
<tr><td>VETERAN</td><td>Complete the Veteran achievement</td></tr>
<tr><td>WORLD CONQUEROR</td><td>Clear all five worlds</td></tr>
<tr><td>BOSS BREAKER</td><td>Complete Boss Rush</td></tr>
<tr><td>GOLDEN LEGEND</td><td>Reach Player Level 10</td></tr>
<tr><td>SILVER STAR</td><td>Reach Silver I</td></tr>
<tr><td>GOLD ELITE</td><td>Reach Gold I</td></tr>
<tr><td>PLATINUM ACE</td><td>Reach Platinum III</td></tr>
<tr><td>DIAMOND DOMINATOR</td><td>Reach Diamond III</td></tr>
<tr><td>IRON WARLORD</td><td>Reach Iron III</td></tr>
<tr><td>NEMESIS</td><td>Reach Nemesis</td></tr>
<tr><td>SEASON 1 ARCHNEMESIS</td><td>Qualify for the Season 1 legacy reward</td></tr>
</tbody>
</table>

<p>The fifteenth title slot is reserved for <strong>SZN-2 ARCHNEMESIS</strong>, planned for V1.6 SZN-3.</p>

<p>Player Titles remain saved permanently for the account once unlocked.</p>

<hr>

<h2>🐍 15. Snake Garage</h2>

<p>Visit the Snake Garage to browse, unlock and select snake styles.</p>

<h3>Available Snake Skins</h3>

<ul>
<li><strong>Classic:</strong> Default snake appearance.</li>
<li><strong>Dotted:</strong> Dotted body design.</li>
<li><strong>Outline:</strong> Outlined body design.</li>
<li><strong>Flame:</strong> Daily challenge reward.</li>
<li><strong>Frost:</strong> Daily challenge reward.</li>
<li><strong>Toxic:</strong> Daily challenge reward.</li>
<li><strong>Champion:</strong> Unlock by completing all achievements and clearing all four difficulties.</li>
<li><strong>Phantom:</strong> Unlock by completing all three Secret Quests.</li>
<li><strong>World Master:</strong> Unlock by completing all five worlds.</li>
<li><strong>Golden Snake:</strong> Unlock at Player Level 10.</li>
</ul>

<h3>Accessories</h3>

<p>Customise your snake with available accessories.</p>

<ul>
<li>Crown</li>
<li>Horns</li>
<li>Helmet</li>
<li>Antenna</li>
<li>Halo</li>
<li>Season Crown</li>
<li>Rush Crown</li>
</ul>

<p>Some accessories are connected to achievements, Secret Quests, World completion, seasonal rewards and Boss Rush completion.</p>

<hr>

<h2>📅 16. Daily Challenges</h2>

<p>Complete three daily objectives to earn special cosmetic rewards.</p>

<table>
<thead>
<tr><th>Daily Task</th><th>Target</th><th>Skin Reward</th></tr>
</thead>
<tbody>
<tr><td>Eat Foods</td><td>20 foods</td><td>Flame</td></tr>
<tr><td>Collect Power-Ups</td><td>3 power-ups</td><td>Frost</td></tr>
<tr><td>Reach Combo Tier 3</td><td>Tier 3</td><td>Toxic</td></tr>
</tbody>
</table>

<p>Daily Tasks display current progress and the remaining time until the next daily reset.</p>

<p>The daily challenge period is approximately 24 hours of powered-on time.</p>

<p>Daily reward skins are tied to their respective challenge cycle.</p>

<hr>

<h2>🔐 17. Secret Quests and Survival Medals</h2>

<p>Secret Quests provide additional objectives beyond normal achievements.</p>

<p>Complete all three Secret Quests to unlock the Phantom snake skin and progress through special cosmetic rewards.</p>

<h3>Survival Medals</h3>

<table>
<thead>
<tr><th>Medal</th><th>Requirement</th></tr>
</thead>
<tbody>
<tr><td>Bronze</td><td>Complete 1 Secret Quest</td></tr>
<tr><td>Silver</td><td>Complete 2 Secret Quests</td></tr>
<tr><td>Gold</td><td>Complete all 3 Secret Quests</td></tr>
</tbody>
</table>

<p>Medals are permanently recorded in the account's progression data.</p>

<hr>

<h2>👤 18. Account System</h2>

<p>JDAKE supports up to <strong>six local player accounts</strong>.</p>

<h3>Account Features</h3>

<ul>
<li>Sign up for a new account.</li>
<li>Log in to an existing account.</li>
<li>Change your display name in Account Settings.</li>
<li>Change your password in Account Settings.</li>
<li>Maintain individual player progression.</li>
<li>Save XP, achievements and cosmetics separately.</li>
<li>Maintain individual Ranked progression.</li>
<li>Collect and equip Player Titles.</li>
</ul>

<p>Each account has its own supported progression and customization data.</p>

<p><strong>Important:</strong> Accounts are stored locally on the ESP32. They are not online accounts and are not automatically synchronized between different boards.</p>

<hr>

<h2>🧑 19. Player Showcase</h2>

<p>The Player Showcase provides an overview of the active player's profile.</p>

<p>It displays information across two pages.</p>

<h3>Page 1 – Player Identity</h3>

<ul>
<li>Display name</li>
<li>Username</li>
<li>Player level</li>
<li>XP progress toward the next level</li>
<li>Player ID</li>
</ul>

<h3>Page 2 – Player Collection</h3>

<ul>
<li>Equipped Player Title</li>
<li>Equipped snake skin</li>
<li>Equipped accessory</li>
<li>Achievement completion count</li>
<li>World completion count</li>
</ul>

<p>The Player Showcase provides a dedicated place to review your account's progression and customization.</p>

<hr>

<h2>💾 20. Save &amp; Resume</h2>

<p>JDAKE includes a Save &amp; Resume system for eligible game modes.</p>

<h3>Supported Modes</h3>

<ul>
<li>Normal Mode</li>
<li>Endless Mode</li>
</ul>

<p>Players can pause an eligible run and select <strong>SAVE &amp; QUIT</strong>.</p>

<p>A saved run can subsequently be restored using <strong>CONTINUE RUN</strong> from the main menu.</p>

<h3>Saved Run Information</h3>

<ul>
<li>Snake positions and length</li>
<li>Score and level</li>
<li>Food position</li>
<li>Difficulty</li>
<li>Selected world information</li>
<li>Combo information</li>
<li>Power-ups collected</li>
<li>Active play time</li>
</ul>

<h3>Restrictions</h3>

<ul>
<li>Practice runs cannot be saved.</li>
<li>Ranked runs cannot be saved.</li>
<li>World Mode runs cannot be saved.</li>
<li>Boss Rush runs cannot be saved.</li>
<li>V1.4 special mode runs cannot be saved.</li>
</ul>

<p>Suspended runs are account-specific and checksum-verified.</p>

<p>Active power-up effects and on-board power-up objects are cleared when a saved run is restored.</p>

<p>The checkpoint is consumed after a successful resume to prevent repeatedly restoring the same saved run.</p>

<hr>

<h2>📊 21. Run Recap</h2>

<p>The Run Recap system records information about the player's last completed run.</p>

<h3>Recorded Information</h3>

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

<p>The latest Run Recap is saved for the active local account.</p>

<p>The recap can be reviewed through the Settings menu and after eligible run results.</p>

<hr>

<h2>🧪 22. Hardware Diagnostics</h2>

<p>JDAKE includes a dedicated Hardware Diagnostics menu.</p>

<p>It contains four diagnostic tests.</p>

<ol>
<li><strong>Joystick Test:</strong> Displays VRX, VRY and button input values.</li>
<li><strong>Display Test:</strong> Displays edition-specific visual test patterns.</li>
<li><strong>Storage Check:</strong> Checks EEPROM readiness and read access without intentionally changing player save data.</li>
<li><strong>Memory Status:</strong> Displays ESP32 free heap, total heap and used-memory percentage.</li>
</ol>

<p>The diagnostics system helps identify hardware and storage-related issues.</p>

<hr>

<h2>🚀 23. Custom Startup Screens</h2>

<p>Players can customize their startup experience using five available designs.</p>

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

<p>Startup screen selections and unlock progress are saved separately for each account.</p>

<hr>

<h2>🎨 24. Display Customization</h2>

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
<li>Preview themes.</li>
<li>Adjust OLED contrast.</li>
<li>Restore default settings.</li>
<li>Save and exit.</li>
<li>Cancel without saving changes.</li>
</ul>

<p>OLED themes change the interface appearance; they do not add colour to the monochrome display.</p>

<h3>TFT Colour Interface</h3>

<p>The TFT Edition uses the ST7789 colour display to provide a full-colour game interface with selectable TFT themes and colour intensity.</p>

<ul>
<li>Colour-coded food identification.</li>
<li>Distinct power-up visuals.</li>
<li>Five world-specific colour environments.</li>
<li>Colourful boss and environmental effects.</li>
<li>Shield-only protective barrier around the snake's head.</li>
</ul>

<p>The TFT display system is maintained separately from the OLED theme system.</p>

<hr>

<h2>📈 25. Statistics</h2>

<p>Visit the Statistics menu to review your gameplay records.</p>

<h3>General Statistics</h3>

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
<li>World completion progress.</li>
<li>Player XP and Player Level.</li>
<li>Survival medal progress.</li>
</ul>

<h3>Ranked Statistics</h3>

<ul>
<li>Current rank and rank icon.</li>
<li>Current JRP.</li>
<li>Current Tournament round.</li>
<li>Progress toward the next rank.</li>
<li>Ranked wins and failure records.</li>
<li>Best and current win streaks.</li>
<li>JRP Shield and Elo Decay information.</li>
</ul>

<hr>

<h2>📶 26. Wi-Fi Local Account Leaderboard</h2>

<p>JDAKE V1.4 ULTRA includes an on-demand <strong>ESP32 SoftAP Web Leaderboard</strong> that works completely offline without a router or internet connection.</p>

<h3>How to Use</h3>

<ol>
<li>Open <strong>Settings → WiFi Leaderboard</strong> to start the ESP32 hotspot.</li>
<li>Connect any smartphone or computer to the Wi-Fi network <strong><code>JDAKE-ARCADE</code></strong>.</li>
<li>Open <strong><code>http://192.168.4.1</code></strong> in a web browser.</li>
<li>View live sorted leaderboard tables across all local accounts stored on the ESP32.</li>
<li>Press the joystick button at any time to stop the web server and switch Wi-Fi off.</li>
</ol>

<h3>Displayed Leaderboards</h3>

<ul>
<li><strong>Champion Tournament:</strong> Ranked by JRP, showing Player Name, Rank, Current Round, and Total JRP.</li>
<li><strong>Best Difficulty Scores:</strong> Separate sorted tables for Easy, Normal, Hard, and Extreme high scores.</li>
</ul>

<hr>

<h2>🔧 27. Hardware Requirements</h2>

<h3>Current ESP32 OLED Edition</h3>

<ul>
<li>ESP32 Dev Module / ESP32-WROOM.</li>
<li>GM009605V4.3 SSD1306 128×64 OLED.</li>
<li>HW-504 joystick.</li>
<li>Jumper wires.</li>
<li>USB data cable.</li>
</ul>

<h3>Current ESP32 TFT Edition</h3>

<ul>
<li>ESP32 Dev Module / ESP32-WROOM.</li>
<li>1.9-inch ST7789 TFT, 170×320.</li>
<li>HW-504 joystick.</li>
<li>Jumper wires.</li>
<li>USB data cable.</li>
</ul>

<h3>Legacy Arduino Mega 2560 Edition</h3>

<ul>
<li>Arduino Mega 2560.</li>
<li>GM009605V4.3 SSD1306 OLED.</li>
<li>HW-504 joystick.</li>
<li>Jumper wires.</li>
</ul>

<hr>

<h2>🔌 28. ESP32 OLED Edition Connections</h2>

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

<p><strong>I²C Initialization:</strong></p>

<pre><code>Wire.begin(23, 21); // SDA, SCL</code></pre>

<hr>

<h2>🔌 29. ESP32 TFT Edition Connections</h2>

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

<p><strong>Important:</strong> The TFT uses SPI communication, not I²C. Its SCL and SDA labels refer to SPI clock and MOSI.</p>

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

<hr>

<h2>🕹️ 30. Legacy Hardware – Arduino Mega 2560</h2>

<p>The Arduino Mega 2560 was used by earlier JDAKE releases, including V1.1 ULTRA and V1.2 ULTRA.</p>

<p>It remains documented for players using the older Arduino Mega edition.</p>

<p><strong>Important:</strong> The Mega 2560 is legacy hardware and is not the target board for the V1.3+ / V1.4 ULTRA ESP32 editions.</p>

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

<h2>📚 31. Software Libraries</h2>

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

<h2>💾 32. Saving Your Progress</h2>

<p>JDAKE uses non-volatile storage to preserve supported game progress and customization data.</p>

<h3>Saved Information</h3>

<ul>
<li>Player accounts.</li>
<li>XP and progression.</li>
<li>Achievements and rewards.</li>
<li>Snake skins and accessories.</li>
<li>Ranked progress and protection.</li>
<li>Ranked Record Book and Season 2 information.</li>
<li>Startup screen preferences.</li>
<li>Daily challenge progress.</li>
<li>Eligible suspended runs.</li>
<li>Run Recap information.</li>
</ul>

<p>The ESP32 OLED and TFT editions use 3072-byte EEPROM-compatible storage with debounced flash commits, while older Mega versions use the Arduino Mega's built-in EEPROM.</p>

<p>The OLED and TFT editions use compatible account and progression save layouts.</p>

<p><strong>Important:</strong> Progress is not automatically transferred between different hardware versions or different ESP32 boards. Back up important data before changing platforms or save layouts.</p>

<hr>

<h2>🔌 33. Hardware and Safety Notes</h2>

<ul>
<li>The ESP32 is the intended platform for V1.4 ULTRA.</li>
<li>ESP32 GPIO pins operate at 3.3V and are not 5V tolerant.</li>
<li>Power the ESP32 joystick from 3.3V, not 5V.</li>
<li>Do not connect the OLED and TFT simultaneously using their current shared GPIO assignments without redesigning the wiring.</li>
<li>The OLED uses I²C communication.</li>
<li>The TFT uses SPI communication.</li>
<li>Other development boards may require different wiring, code changes and memory adjustments.</li>
</ul>

<hr>

<h2>💡 34. Tips &amp; Tricks</h2>

<ul>
<li>Plan your movements before turning.</li>
<li>Avoid running into walls or your own snake.</li>
<li>Use power-ups strategically.</li>
<li>Build combos to improve bonus opportunities.</li>
<li>Identify standard, mid and premium food before collecting it.</li>
<li>Vary your movement directions during boss battles so the Adaptive Boss AI cannot easily predict your route.</li>
<li>Complete achievements and daily tasks.</li>
<li>Explore all five worlds.</li>
<li>Defeat all five bosses to conquer Boss Rush.</li>
<li>Try all 11 game modes and different difficulties to improve your skills.</li>
<li>In Champion Tournament, keep earning JRP and protect your rank!</li>
<li>Use your JRP Shield carefully when facing difficult Ranked rounds.</li>
<li>Keep an eye on your 2-hour Elo Decay timer at Gold I and above.</li>
<li>Save eligible Normal and Endless runs before leaving the game.</li>
<li>Open the Wi-Fi Leaderboard from Settings to compare local accounts on a phone or laptop screen.</li>
</ul>

<hr>

<h2>🐛 35. Bug Reporting</h2>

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

<p>
<a href="https://github.com/jaycharanDheekshadh/JDAKE-Snake-Game/issues">
<img src="https://img.shields.io/badge/%F0%9F%90%9B%20REPORT%20A%20BUG-GITHUB%20ISSUES-red?style=for-the-badge&amp;logo=github" alt="Report a JDAKE Bug">
</a>
</p>

<p>Clear bug reports help improve JDAKE.</p>

<hr>

<h2>📦 36. Version History</h2>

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
<li>Ranked Record Book and season archive.</li>
<li>Boss attack variants and escalating attack patterns.</li>
<li>Player Showcase.</li>
<li>Save &amp; Resume.</li>
<li>Run Recap.</li>
<li>Hardware Diagnostics.</li>
<li>Five Custom Startup Screens.</li>
<li>1.9-inch ST7789 TFT colour interface.</li>
<li>Colour-coded food and power-ups.</li>
<li>Five distinct world environments.</li>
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

<h2>❤️ 37. Happy Gaming!</h2>

<p>Thank you for playing <strong>JDAKE Snake Game V1.4 ULTRA!</strong></p>

<p>From the original Arduino Mega 2560 edition to the ESP32 OLED and TFT editions, JDAKE continues to evolve.</p>

<h3>Play. Progress. Become a Champion.</h3>

<p><strong>Developed by Jaycharan Dheekshadh</strong></p>

<p><strong>One game. Two display editions. Five worlds. Eleven modes. Endless challenges. 🐍</strong></p>

<h2>🐍 Welcome to JDAKE!</h2>