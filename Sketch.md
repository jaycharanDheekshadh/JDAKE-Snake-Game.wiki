Continued from
[Fix Joystick Input (23)](https://chatgpt.com/c/6af587d4-0234-83ee-8d9a-ee519f211f24)
Sketch(1).txtDocument

Bro, I received the new Sketch(1).txt! 👍

But I checked it, and it's still labelled V1.1 ULTRA (4,282 lines), exactly the same size as the previous upload. It doesn't contain the V1.2 FIXED changes.

I don't want to overwrite your latest game with an outdated version. If this is actually your latest sketch, just tell me "Use this version" and I'll use it as the base for the account-system update.
JDAKE_Sketch.txtDocument
Worked for 23s

BROOO! I found the new upload: JDAKE_Sketch.txt — 8,163 lines and 175 KB. This is a different sketch from the previous upload, and it already contains account-system code, including account-scoped EEPROM storage and hashed passwords.

The header still says V1.1 ULTRA, but the new account code is there. I'm checking the important parts before treating it as the new base. 

I also confirmed it includes:

    Sign Up / Log In, with up to 6 accounts

    Separate 64-byte progress slots per account

    Account settings for display name, password, account info, switching and logout

    Developer unlock flags, with JDAKE_PERSONAL_UNLOCKS still set to 0

One thing I spotted: the text-entry screen shows DONE, but I haven't found a clear CANCEL action there yet. I’ll make sure that is addressed rather than silently dropping your earlier requirement.

I’ll use this new 8,163-line upload as the working source—not the older 4,282-line sketch.
yea in this can you please add this<BR> tag in all the lines at their end?

Sure bro! Just confirming: do you want the literal <BR> tag added to the end of every line in JDAKE_Sketch.txt?

Note: that would make it an HTML-formatted text version, not a sketch you can compile directly in Arduino IDE.
fine
Worked for 29s

Done bro! 😎 Added <BR> to the end of all 8,163 lines, including blank lines.

Get the updated JDAKE text

The original sketch is unchanged. Remember, this tagged version is for HTML/text display, not Arduino compilation.
JDAKE_Sketch_with_BR.txtDocument
<BR>
//========================================================================================================================<BR>
//                                             JDAKE SNAKE GAME                                                          |<BR>
//                                                V1.1 ULTRA                                                             |<BR>
//                                    Contains Arduino MEGA, OLED, Joystick                                              |<BR>
//Connections:                                                                                                           |<BR>
//OLED- GND-GND, VDD-3.3V, SCK-Pin 21(SCL),SDA-Pin 20(SDA)                                                               |<BR>
//Joystick- GND-GND, +5V-5V, VRX-A0, VRY-A1, SW-Pin 2                                                                    |<BR>
//                     OLED product code- GM009605v4.3                                                                   |<BR>
//IMPORTANT:                                                                                                             |<BR>
//*The input of the joystick is not inverted, just change the direction of the joystick to get the perfect angle         |<BR>
//*If the game is cramped then thats a bug too, report it                                                                |<BR>
//*Arduino MEGA is used, If you use any other boards, it may most likely more bugs occur because of low memory           |<BR>
//*EEPROM storage is used, Don't worry about loosing progress. your progress is saved including skins                    |<BR>
//========================================================================================================================<BR>
<BR>
#include <Wire.h><BR>
#include <EEPROM.h><BR>
#include <stdio.h><BR>
#include <Adafruit_GFX.h><BR>
#include <Adafruit_SSD1306.h><BR>
<BR>
#define SCREEN_WIDTH 128<BR>
#define SCREEN_HEIGHT 64<BR>
#define OLED_RESET -1<BR>
<BR>
Adafruit_SSD1306 display(<BR>
  SCREEN_WIDTH,<BR>
  SCREEN_HEIGHT,<BR>
  &Wire,<BR>
  OLED_RESET<BR>
);<BR>
<BR>
const int joyX = A0;<BR>
const int joyY = A1;<BR>
const int joyButton = 2;<BR>
<BR>
#define JOYSTICK_LOW 350<BR>
#define JOYSTICK_HIGH 650<BR>
<BR>
// ACCOUNT-SCOPED EEPROM LAYOUT<BR>
// Each account receives a 64-byte save slot. Slot 0 deliberately remains<BR>
// at address 0 so an existing V1.1 ULTRA single-player save is preserved.<BR>
<BR>
int activeAccountDataBase = 0;<BR>
<BR>
#define ACCOUNT_MAX_COUNT 6<BR>
#define ACCOUNT_DATA_SLOT_SIZE 64<BR>
#define ACCOUNT_DIRECTORY_MAGIC_ADDRESS 511<BR>
#define ACCOUNT_DIRECTORY_MAGIC 0xD2<BR>
#define ACCOUNT_META_BASE 512<BR>
#define ACCOUNT_META_RECORD_SIZE 32<BR>
#define ACCOUNT_RECORD_MAGIC 0xAC<BR>
#define ACCOUNT_USERNAME_LENGTH 10<BR>
#define ACCOUNT_DISPLAY_LENGTH 10<BR>
#define ACCOUNT_PASSWORD_MIN_LENGTH 4<BR>
#define ACCOUNT_PASSWORD_MAX_LENGTH 10<BR>
#define ACCOUNT_INPUT_MAX_LENGTH 10<BR>
#define ACCOUNT_TEXT_CHARACTER_COUNT 40<BR>
<BR>
// Current account/session data. Passwords are hashed before EEPROM storage.<BR>
<BR>
byte activeAccountSlot = 0;<BR>
bool accountSessionActive = false;<BR>
byte developerUnlockFlags = 0;<BR>
<BR>
uint16_t activePlayerId = 0;<BR>
<BR>
char activeUsername[11] = "";<BR>
char activeDisplayName[11] = "PLAYER";<BR>
<BR>
char signupUsername[11] = "";<BR>
char signupPassword[11] = "";<BR>
char signupConfirmPassword[11] = "";<BR>
<BR>
char loginUsername[11] = "";<BR>
char loginPassword[11] = "";<BR>
<BR>
char pendingNewPassword[11] = "";<BR>
char accountTextBuffer[11] = "";<BR>
char accountNotice[20] = "";<BR>
<BR>
const char *accountTextTitle = "ENTER TEXT";<BR>
<BR>
byte accountTextTarget = 0;<BR>
int accountTextReturnState = 0;<BR>
byte accountTextCharacter = 0;<BR>
<BR>
bool accountTextJoystickReady = true;<BR>
<BR>
int accountGateSelection = 0;<BR>
int signupSelection = 0;<BR>
int loginSelection = 0;<BR>
<BR>
int accountSettingsSelection = 0;<BR>
byte accountSettingsPage = 0;<BR>
bool accountSettingsPageJoystickReady = true;<BR>
<BR>
int developerSettingsSelection = 0;<BR>
int developerResetSelection = 1;<BR>
<BR>
bool accountGateJoystickReady = true;<BR>
bool signupJoystickReady = true;<BR>
bool loginJoystickReady = true;<BR>
bool accountSettingsJoystickReady = true;<BR>
bool developerSettingsJoystickReady = true;<BR>
bool developerResetJoystickReady = true;<BR>
<BR>
#define ACCOUNT_TEXT_SIGNUP_USERNAME 0<BR>
#define ACCOUNT_TEXT_SIGNUP_PASSWORD 1<BR>
#define ACCOUNT_TEXT_SIGNUP_CONFIRM 2<BR>
#define ACCOUNT_TEXT_LOGIN_USERNAME 3<BR>
#define ACCOUNT_TEXT_LOGIN_PASSWORD 4<BR>
#define ACCOUNT_TEXT_DISPLAY_NAME 5<BR>
#define ACCOUNT_TEXT_NEW_PASSWORD 6<BR>
#define ACCOUNT_TEXT_CONFIRM_NEW_PASSWORD 7<BR>
<BR>
// Account-relative addresses. The original player-save layout remains intact<BR>
// inside every account slot.<BR>
<BR>
#define EEPROM_MAGIC_ADDRESS (activeAccountDataBase + 0)<BR>
#define EEPROM_ACHIEVEMENTS_ADDRESS (activeAccountDataBase + 1)<BR>
#define EEPROM_HIGH_SCORE_ADDRESS (activeAccountDataBase + 2)<BR>
#define EEPROM_FOODS_ADDRESS (activeAccountDataBase + 10)<BR>
#define EEPROM_POWERUPS_ADDRESS (activeAccountDataBase + 14)<BR>
#define EEPROM_GAMES_ADDRESS (activeAccountDataBase + 16)<BR>
#define EEPROM_BEST_COMBO_ADDRESS (activeAccountDataBase + 18)<BR>
#define EEPROM_SNAKE_STYLE_ADDRESS (activeAccountDataBase + 19)<BR>
#define EEPROM_BONUS_ADDRESS (activeAccountDataBase + 20)<BR>
#define EEPROM_DIFFICULTY_CLEAR_ADDRESS (activeAccountDataBase + 22)<BR>
#define EEPROM_DIFFICULTY_CLEAR_MAGIC_ADDRESS (activeAccountDataBase + 23)<BR>
#define EEPROM_DIFFICULTY_CLEAR_MAGIC 0xD7<BR>
#define EEPROM_WORLD_ADDRESS (activeAccountDataBase + 24)<BR>
#define EEPROM_DAILY_MAGIC_ADDRESS (activeAccountDataBase + 25)<BR>
#define EEPROM_DAILY_ELAPSED_ADDRESS (activeAccountDataBase + 26)<BR>
#define EEPROM_DAILY_FOODS_ADDRESS (activeAccountDataBase + 30)<BR>
#define EEPROM_DAILY_POWERUPS_ADDRESS (activeAccountDataBase + 31)<BR>
#define EEPROM_DAILY_COMBO_TIER_ADDRESS (activeAccountDataBase + 32)<BR>
#define EEPROM_DAILY_COMPLETED_ADDRESS (activeAccountDataBase + 33)<BR>
#define EEPROM_PROGRESSION_MAGIC_ADDRESS (activeAccountDataBase + 34)<BR>
#define EEPROM_WORLD_CLEAR_ADDRESS (activeAccountDataBase + 35)<BR>
#define EEPROM_SECRET_FLAGS_ADDRESS (activeAccountDataBase + 36)<BR>
#define EEPROM_ENDLESS_HIGHSCORE_ADDRESS (activeAccountDataBase + 37)<BR>
#define EEPROM_FEATURE_MAGIC_ADDRESS (activeAccountDataBase + 50)<BR>
#define EEPROM_MEDAL_FLAGS_ADDRESS (activeAccountDataBase + 51)<BR>
#define EEPROM_EQUIPPED_ACCESSORY_ADDRESS (activeAccountDataBase + 52)<BR>
#define EEPROM_SNAKE_STYLE_BACKUP_ADDRESS (activeAccountDataBase + 53)<BR>
#define EEPROM_SNAKE_STYLE_CHECK_ADDRESS (activeAccountDataBase + 54)<BR>
#define EEPROM_DEVELOPER_UNLOCK_FLAGS_ADDRESS (activeAccountDataBase + 55)<BR>
#define EEPROM_DEVELOPER_UNLOCK_MAGIC_ADDRESS (activeAccountDataBase + 56)<BR>
#define EEPROM_DEVELOPER_UNLOCK_MAGIC 0xE6<BR>
<BR>
#define EEPROM_SNAKE_STYLE_CHECK_SEED 0xA7<BR>
#define EEPROM_FEATURE_MAGIC 0xC3<BR>
#define EEPROM_PROGRESSION_MAGIC 0x9B<BR>
#define EEPROM_DAILY_MAGIC 0xB6<BR>
#define EEPROM_MAGIC 0x4D<BR>
<BR>
// MENU, IN-GAME, TUTORIAL AND SETTINGS<BR>
<BR>
#define JDAKE_PERSONAL_UNLOCKS 0<BR>
#define MAX_SNAKE_LENGTH 50<BR>
#define SNAKE_SEGMENT_SIZE 4<BR>
#define FOOD_SIZE 3<BR>
#define POWERUP_HITBOX_SIZE 8<BR>
#define DIFFICULTY_CLEAR_SCORE 100<BR>
#define MAX_SCORE 32767<BR>
#define BASE_POWERUP_DROP_CHANCE 40<BR>
#define DAILY_CHALLENGE_PERIOD_MS 86400000UL<BR>
#define WORLD_COUNT 4<BR>
#define TOTAL_ACHIEVEMENTS 9<BR>
#define TOTAL_ACHIEVEMENT_PAGES 9<BR>
<BR>
const char *difficultyNames[4] = {<BR>
  "EASY",<BR>
  "NORMAL",<BR>
  "HARD",<BR>
  "EXTREME"<BR>
};<BR>
<BR>
const char *worldNames[WORLD_COUNT] = {<BR>
  "JUNGLE RUINS",<BR>
  "DESERT",<BR>
  "NEON CITY",<BR>
  "SPACE"<BR>
};<BR>
<BR>
const unsigned long baseIntervals[4] = {<BR>
  320, 250, 180, 150<BR>
};<BR>
<BR>
const unsigned long minimumIntervals[4] = {<BR>
  220, 130, 90, 90<BR>
};<BR>
<BR>
enum GameMode {<BR>
  NORMAL_MODE,<BR>
  WORLD_MODE,<BR>
  ENDLESS_MODE<BR>
};<BR>
<BR>
GameMode gameMode = NORMAL_MODE;<BR>
<BR>
enum GameState {<BR>
  START,<BR>
  MODE_SELECT,<BR>
  SECRET_MENU,<BR>
  PLAYING,<BR>
  TUTORIAL,<BR>
  PAUSED,<BR>
  GAMEOVER,<BR>
  VICTORY,<BR>
  SETTINGS,<BR>
  DIFFICULTY_MENU,<BR>
  ACHIEVEMENTS_MENU,<BR>
  STATISTICS_MENU,<BR>
  SNAKE_STYLE_MENU,<BR>
  WORLD_MENU,<BR>
  DAILY_MENU,<BR>
  MEDALS_MENU,<BR>
  ACCOUNT_GATE,<BR>
  ACCOUNT_SIGNUP,<BR>
  ACCOUNT_LOGIN,<BR>
  ACCOUNT_TEXT_ENTRY,<BR>
  ACCOUNT_SETTINGS,<BR>
  ACCOUNT_INFO,<BR>
  DEVELOPER_SETTINGS,<BR>
  DEVELOPER_RESET_CONFIRM<BR>
};<BR>
<BR>
GameState state = START;<BR>
GameState returnState = START;<BR>
<BR>
int snakeX[MAX_SNAKE_LENGTH];<BR>
int snakeY[MAX_SNAKE_LENGTH];<BR>
<BR>
int snakeLength = 4;<BR>
<BR>
int dirX = 4;<BR>
int dirY = 0;<BR>
<BR>
int nextDirX = 4;<BR>
int nextDirY = 0;<BR>
<BR>
bool directionLocked = false;<BR>
<BR>
int score = 0;<BR>
int selectedDifficulty = 1;<BR>
int selectedSnakeStyle = 0;<BR>
<BR>
bool snakeStyleStorageReady = false;<BR>
<BR>
byte selectedWorld = 0;<BR>
<BR>
bool practiceMode = false;<BR>
bool newRecordThisRun = false;<BR>
<BR>
int foodsEatenThisRun = 0;<BR>
int currentLevel = 1;<BR>
<BR>
int comboCount = 0;<BR>
int comboMultiplier = 1;<BR>
<BR>
unsigned long comboTimer = 0;<BR>
unsigned long lastMoveTime = 0;<BR>
<BR>
int foodX = 40;<BR>
int foodY = 32;<BR>
int foodType = 0;<BR>
<BR>
unsigned long foodAnimationTimer = 0;<BR>
<BR>
enum PowerUpType {<BR>
  SHIELD,<BR>
  SLOW_MOTION,<BR>
  DOUBLE_POINTS<BR>
};<BR>
<BR>
int powerUpX = 0;<BR>
int powerUpY = 0;<BR>
<BR>
PowerUpType powerUpType = SHIELD;<BR>
<BR>
bool powerUpActiveOnBoard = false;<BR>
bool shieldActive = false;<BR>
bool slowMotionActive = false;<BR>
bool doublePointsActive = false;<BR>
<BR>
unsigned long powerUpSpawnTime = 0;<BR>
unsigned long powerUpEffectStart = 0;<BR>
<BR>
const unsigned long POWERUP_BOARD_DURATION = 9000;<BR>
const unsigned long POWERUP_EFFECT_DURATION = 8000;<BR>
<BR>
unsigned long lifetimeFoods = 0;<BR>
unsigned int lifetimePowerUps = 0;<BR>
unsigned int gamesPlayed = 0;<BR>
unsigned int bonusRewards = 0;<BR>
<BR>
byte bestCombo = 0;<BR>
<BR>
byte dailyFoodsProgress = 0;<BR>
byte dailyPowerUpsProgress = 0;<BR>
byte dailyBestComboTier = 0;<BR>
byte dailyCompletedFlags = 0;<BR>
<BR>
unsigned long dailyElapsedMs = 0;<BR>
unsigned long dailyLastTickMillis = 0;<BR>
unsigned long dailyLastSaveMillis = 0;<BR>
<BR>
byte achievementFlags = 0;<BR>
byte difficultyClearFlags = 0;<BR>
byte worldCompletionFlags = 0;<BR>
byte secretChallengeFlags = 0;<BR>
<BR>
byte survivalMedalFlags = 0;<BR>
byte equippedAccessory = 0;<BR>
byte accessoryCursor = 0;<BR>
<BR>
int modeSelection = 0;<BR>
bool modeJoystickReady = true;<BR>
<BR>
bool worldMenuFromPlay = false;<BR>
<BR>
byte secretPage = 0;<BR>
bool secretJoystickReady = true;<BR>
<BR>
const byte BOSS_MAX_HEALTH = 8;<BR>
<BR>
bool bossActive = false;<BR>
bool bossEncounterStarted = false;<BR>
<BR>
byte bossHealth = BOSS_MAX_HEALTH;<BR>
byte bossAttackState = 0;<BR>
<BR>
int bossAttackY = 32;<BR>
<BR>
unsigned long bossAttackStart = 0;<BR>
unsigned long nextBossAttackAt = 0;<BR>
<BR>
bool bossHitThisFrame = false;<BR>
<BR>
// ACHIEVEMENTS<BR>
<BR>
const char *achievementNames[TOTAL_ACHIEVEMENTS] = {<BR>
  "FIRST FOOD",<BR>
  "FOOD MASTER",<BR>
  "SCORE 50",<BR>
  "SCORE 100",<BR>
  "POWER USER",<BR>
  "COMBO MASTER",<BR>
  "LEVEL 10",<BR>
  "VETERAN",<BR>
  "BEAT THE GAME"<BR>
};<BR>
<BR>
int startSelection = 0;<BR>
int settingsSelection = 0;<BR>
int difficultySelection = 1;<BR>
int pauseSelection = 0;<BR>
int snakeStyleSelection = 0;<BR>
int worldSelection = 0;<BR>
<BR>
byte worldPage = 0;<BR>
byte dailyPage = 0;<BR>
<BR>
int dailyMenuSelection = 0;<BR>
<BR>
byte snakeStylePage = 0;<BR>
byte settingsPage = 0;<BR>
byte achievementsPage = 0;<BR>
byte statisticsPage = 0;<BR>
<BR>
// JOYSTICK READ<BR>
<BR>
bool startJoystickReady = true;<BR>
bool settingsJoystickReady = true;<BR>
bool difficultyJoystickReady = true;<BR>
bool pauseJoystickReady = true;<BR>
bool snakeStyleJoystickReady = true;<BR>
bool snakeStylePageJoystickReady = true;<BR>
bool worldJoystickReady = true;<BR>
bool dailyMenuJoystickReady = true;<BR>
bool settingsPageJoystickReady = true;<BR>
bool achievementsJoystickReady = true;<BR>
bool statisticsJoystickReady = true;<BR>
<BR>
bool pauseEnteredLow = false;<BR>
bool lastButtonState = HIGH;<BR>
<BR>
int tutorialStep = 0;<BR>
<BR>
unsigned long tutorialTimer = 0;<BR>
<BR>
bool eatAnimationActive = false;<BR>
<BR>
int eatAnimationX = 0;<BR>
int eatAnimationY = 0;<BR>
<BR>
unsigned long eatAnimationStart = 0;<BR>
unsigned long fireworksTimer = 0;<BR>
unsigned long resultAnimationTimer = 0;<BR>
<BR>
byte resultAnimationFrame = 0;<BR>
<BR>
// ANIMATIONS<BR>
<BR>
#define PARTICLE_COUNT 10<BR>
<BR>
int particleX[PARTICLE_COUNT];<BR>
int particleY[PARTICLE_COUNT];<BR>
int particleVX[PARTICLE_COUNT];<BR>
int particleVY[PARTICLE_COUNT];<BR>
<BR>
byte particleLife[PARTICLE_COUNT];<BR>
<BR>
unsigned long particleUpdateTimer = 0;<BR>
<BR>
bool scorePopupActive = false;<BR>
char scorePopupText[10] = "+1";<BR>
<BR>
int scorePopupX = 0;<BR>
int scorePopupY = 0;<BR>
<BR>
unsigned long scorePopupStart = 0;<BR>
<BR>
bool statusToastActive = false;<BR>
char statusToastText[20] = "";<BR>
<BR>
unsigned long statusToastStart = 0;<BR>
<BR>
// FUNCTION DECLARATIONS<BR>
<BR>
void playStartupAnimation();<BR>
void drawCenteredText(const char *text, int y);<BR>
<BR>
void drawCenteredTextInBox(<BR>
  const char *text,<BR>
  int y,<BR>
  int x,<BR>
  int width<BR>
);<BR>
<BR>
void resetGame(bool countGame);<BR>
void resetSnakeToCenter();<BR>
void resetPowerUpEffects();<BR>
void spawnFood(bool chooseRandomType);<BR>
void spawnPowerUp();<BR>
void updateJoystick();<BR>
<BR>
void updateMenuSelection(<BR>
  int &selection,<BR>
  int maximum,<BR>
  bool &ready<BR>
);<BR>
<BR>
void drawDailySkinPreview(byte style, int x, int y, byte frame);<BR>
void drawSnake();<BR>
void drawFood();<BR>
void drawPowerUp();<BR>
void drawSettingsMenu(bool buttonState);<BR>
void drawDifficultyMenu(bool buttonState);<BR>
<BR>
void drawPauseMenu(<BR>
  bool inGame,<BR>
  bool buttonState<BR>
);<BR>
<BR>
void drawAchievementsScreen(<BR>
  bool currentButtonState,<BR>
  byte page<BR>
);<BR>
<BR>
void drawStatisticsScreen(bool buttonState);<BR>
void drawSnakeStyleMenu(bool buttonState);<BR>
void drawWorldMenu(bool buttonState);<BR>
void drawDailyChallengesScreen(bool currentButtonState);<BR>
void drawDailyTaskMark(byte taskIndex, int x, int y);<BR>
<BR>
bool isSnakeSkinUnlocked(byte style);<BR>
<BR>
void drawWorldBorder();<BR>
bool isWorldUnlocked(byte world);<BR>
const char *getWorldUnlockRequirement(byte world);<BR>
<BR>
void loadDailyChallenges();<BR>
void saveDailyChallenges();<BR>
void resetDailyChallengeProgress();<BR>
void updateDailyChallengesClock();<BR>
void updateDailyFoodProgress();<BR>
void updateDailyPowerUpProgress();<BR>
void updateDailyComboProgress();<BR>
void completeDailyChallenge(byte index);<BR>
<BR>
void updateAchievements();<BR>
void updateHighScore();<BR>
void saveLifetimeStatistics();<BR>
void loadSelectedSnakeStyle();<BR>
void saveSelectedSnakeStyle();<BR>
void loadAchievements();<BR>
<BR>
void processFoodScore();<BR>
void addScore(int points);<BR>
<BR>
bool rectanglesOverlap(<BR>
  int ax, int ay, int aw, int ah,<BR>
  int bx, int by, int bw, int bh<BR>
);<BR>
<BR>
bool rectanglesTouchOrOverlap(<BR>
  int ax, int ay, int aw, int ah,<BR>
  int bx, int by, int bw, int bh<BR>
);<BR>
<BR>
bool snakeHeadHitsWall(int topBoundary);<BR>
bool snakeHeadHitsBody();<BR>
bool snakeHeadTouchesFood();<BR>
bool snakeHeadTouchesPowerUp();<BR>
<BR>
int getFoodHitboxX();<BR>
int getFoodHitboxY();<BR>
int getFoodHitboxWidth();<BR>
int getFoodHitboxHeight();<BR>
int getFoodPoints();<BR>
<BR>
int getFoodDropStandardChance();<BR>
int getFoodDropFivePointChance();<BR>
int getPowerUpDropChance();<BR>
<BR>
bool isAchievementUnlocked(byte index);<BR>
bool allDifficultiesBeaten();<BR>
bool allAchievementsUnlocked();<BR>
<BR>
void markDifficultyBeaten();<BR>
void updateTimedEffects();<BR>
void updateComboTimeout();<BR>
void updateComboAfterFood();<BR>
<BR>
int getMovementInterval();<BR>
int getDifficultyBestScore(byte difficulty);<BR>
<BR>
void collectPowerUp();<BR>
<BR>
void initTutorialStep(int step);<BR>
<BR>
void handleTutorial(<BR>
  bool buttonPressed,<BR>
  bool buttonReleased,<BR>
  bool currentButtonState<BR>
);<BR>
<BR>
void drawEatAnimation();<BR>
void drawVictoryFireworks();<BR>
void drawGameOverAnimation();<BR>
void playCrashAnimation();<BR>
<BR>
void spawnParticleBurst(int x, int y, byte count);<BR>
void updateParticles();<BR>
void drawParticles();<BR>
<BR>
void startScorePopup(int x, int y, int points);<BR>
void startStatusToast(const char *message);<BR>
<BR>
void drawFloatingMessages();<BR>
void drawPowerUpAura();<BR>
void drawGameHud();<BR>
<BR>
void drawArcadeFrame(const char *title, const char *pageText);<BR>
<BR>
void drawArcadeButton(<BR>
  int x, int y, int width, int height,<BR>
  const char *label,<BR>
  bool selected,<BR>
  bool buttonState<BR>
);<BR>
<BR>
void drawWorldIllustration(byte world, int x, int y);<BR>
void drawMainMenu(bool currentButtonState);<BR>
void drawModeSelectMenu(bool currentButtonState);<BR>
void drawSecretChallengesScreen(bool currentButtonState);<BR>
<BR>
void loadGameProgression();<BR>
void applyPersonalUnlocks();<BR>
void saveGameProgression();<BR>
<BR>
bool allWorldsCompleted();<BR>
bool allSecretChallengesCompleted();<BR>
<BR>
int getEndlessBestScore(byte difficulty);<BR>
<BR>
void updateSecretChallenges();<BR>
<BR>
void beginWorldBoss();<BR>
void updateWorldBoss();<BR>
void drawWorldBoss();<BR>
void completeCurrentWorld();<BR>
<BR>
bool isWorldObstacleCollision(int x, int y, int w, int h);<BR>
bool snakeHeadHitsWorldObstacle();<BR>
void drawWorldObstacles();<BR>
<BR>
void loadFeatureProgress();<BR>
void saveFeatureProgress();<BR>
void updateSurvivalMedals();<BR>
<BR>
void loadDeveloperUnlockFlags();<BR>
void saveDeveloperUnlockFlags();<BR>
<BR>
bool isAccessoryUnlocked(byte accessory);<BR>
<BR>
void drawAccessory(<BR>
  byte accessory,<BR>
  int x,<BR>
  int y,<BR>
  uint16_t color = SSD1306_WHITE<BR>
);<BR>
<BR>
void drawAccessoryGarage(bool buttonState);<BR>
void drawMedalsScreen();<BR>
<BR>
void updateMeteorShower();<BR>
void drawMeteorShower();<BR>
<BR>
bool snakeHeadHitsMeteor();<BR>
bool snakeHeadHitsBossAttack();<BR>
<BR>
void startGameMode(GameMode mode);<BR>
<BR>
// ACCOUNT SYSTEM FUNCTIONS<BR>
<BR>
void initAccountDirectory();<BR>
bool accountExists(byte slot);<BR>
byte countAccounts();<BR>
int findFreeAccountSlot();<BR>
int findAccountByUsername(const char *username);<BR>
<BR>
uint16_t generatePlayerId();<BR>
<BR>
uint32_t hashAccountPassword(<BR>
  const char *password,<BR>
  uint16_t playerId<BR>
);<BR>
<BR>
void writeAccountRecord(<BR>
  byte slot,<BR>
  const char *username,<BR>
  const char *displayName,<BR>
  uint16_t playerId,<BR>
  uint32_t passwordHash<BR>
);<BR>
<BR>
void readAccountText(<BR>
  byte slot,<BR>
  byte offset,<BR>
  char *buffer,<BR>
  byte bufferSize<BR>
);<BR>
<BR>
uint16_t readAccountPlayerId(byte slot);<BR>
uint32_t readAccountPasswordHash(byte slot);<BR>
<BR>
void activateAccount(byte slot);<BR>
void saveCurrentAccountData();<BR>
void returnToAccountGate();<BR>
<BR>
void startAccountTextEntry(<BR>
  byte target,<BR>
  GameState returnTo,<BR>
  const char *title<BR>
);<BR>
<BR>
void finishAccountTextEntry();<BR>
void attemptAccountLogin();<BR>
void attemptAccountCreation();<BR>
<BR>
void drawAccountGate(bool buttonState);<BR>
void drawAccountSignup(bool buttonState);<BR>
void drawAccountLogin(bool buttonState);<BR>
void drawAccountTextEntry();<BR>
void drawAccountSettings(bool buttonState);<BR>
void drawAccountInfo();<BR>
<BR>
void drawDeveloperSettings(bool buttonState);<BR>
void drawDeveloperResetConfirm(bool buttonState);<BR>
<BR>
void applyDeveloperAction(byte action);<BR>
void resetActiveAccountProgress();<BR>
<BR>
//========================================================================================================================<BR>
// SETUP<BR>
//========================================================================================================================<BR>
<BR>
void setup() {<BR>
  pinMode(joyButton, INPUT_PULLUP);<BR>
<BR>
  randomSeed(((unsigned long)analogRead(A5) << 16) ^ micros());<BR>
<BR>
  Wire.begin();<BR>
<BR>
  if (!display.begin(<BR>
        SSD1306_SWITCHCAPVCC,<BR>
        0x3C<BR>
      )) {<BR>
    while (true) {<BR>
      delay(100);<BR>
    }<BR>
  }<BR>
<BR>
  display.clearDisplay();<BR>
  display.setTextColor(SSD1306_WHITE);<BR>
<BR>
  // Initialise only the account directory here. Player save data is loaded<BR>
  // after a player signs up or logs in, so no two accounts share globals.<BR>
<BR>
  initAccountDirectory();<BR>
<BR>
  resetGame(false);<BR>
<BR>
  lastButtonState = digitalRead(joyButton);<BR>
<BR>
  playStartupAnimation();<BR>
<BR>
  state = ACCOUNT_GATE;<BR>
<BR>
  accountGateSelection = countAccounts() == 0 ? 0 : 1;<BR>
<BR>
  accountGateJoystickReady = true;<BR>
<BR>
  lastButtonState = digitalRead(joyButton);<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// STARTUP ANIMATION<BR>
//========================================================================================================================<BR>
<BR>
void playStartupAnimation() {<BR>
  const int barX = 16;<BR>
  const int barY = 53;<BR>
  const int barWidth = 96;<BR>
  const int barHeight = 8;<BR>
<BR>
  for (int progress = 0; progress <= 100; progress += 2) {<BR>
    display.clearDisplay();<BR>
    display.setTextColor(SSD1306_WHITE);<BR>
<BR>
    display.setTextSize(2);<BR>
    drawCenteredText("JDAKE", 7);<BR>
<BR>
    display.setTextSize(1);<BR>
    drawCenteredText("ARCADE SYSTEM", 29);<BR>
<BR>
    char loadingLabel[16];<BR>
<BR>
    snprintf(<BR>
      loadingLabel,<BR>
      sizeof(loadingLabel),<BR>
      "LOADING %d%%",<BR>
      progress<BR>
    );<BR>
<BR>
    drawCenteredText(loadingLabel, 41);<BR>
<BR>
    display.drawRoundRect(<BR>
      barX,<BR>
      barY,<BR>
      barWidth,<BR>
      barHeight,<BR>
      2,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    int fillWidth = (barWidth - 4) * progress / 100;<BR>
<BR>
    if (fillWidth > 0) {<BR>
      display.fillRoundRect(<BR>
        barX + 2,<BR>
        barY + 2,<BR>
        fillWidth,<BR>
        barHeight - 4,<BR>
        1,<BR>
        SSD1306_WHITE<BR>
      );<BR>
    }<BR>
<BR>
    display.display();<BR>
<BR>
    delay(30);<BR>
  }<BR>
<BR>
  delay(250);<BR>
<BR>
  display.clearDisplay();<BR>
  display.display();<BR>
}<BR>
<BR>
void drawCenteredText(<BR>
  const char *text,<BR>
  int y<BR>
) {<BR>
  int16_t x1, y1;<BR>
  uint16_t w, h;<BR>
<BR>
  display.getTextBounds(<BR>
    text,<BR>
    0,<BR>
    y,<BR>
    &x1,<BR>
    &y1,<BR>
    &w,<BR>
    &h<BR>
  );<BR>
<BR>
  display.setCursor(<BR>
    (SCREEN_WIDTH - w) / 2,<BR>
    y<BR>
  );<BR>
<BR>
  display.print(text);<BR>
}<BR>
<BR>
void drawCenteredTextInBox(<BR>
  const char *text,<BR>
  int y,<BR>
  int x,<BR>
  int width<BR>
) {<BR>
  int16_t x1, y1;<BR>
  uint16_t w, h;<BR>
<BR>
  display.getTextBounds(<BR>
    text,<BR>
    0,<BR>
    y,<BR>
    &x1,<BR>
    &y1,<BR>
    &w,<BR>
    &h<BR>
  );<BR>
<BR>
  display.setCursor(<BR>
    x + (width - w) / 2,<BR>
    y<BR>
  );<BR>
<BR>
  display.print(text);<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// ARCADE UI<BR>
//========================================================================================================================<BR>
<BR>
void drawArcadeFrame(<BR>
  const char *title,<BR>
  const char *pageText<BR>
) {<BR>
  display.clearDisplay();<BR>
<BR>
  display.drawRoundRect(<BR>
    1, 1,<BR>
    126, 62,<BR>
    4,<BR>
    SSD1306_WHITE<BR>
  );<BR>
<BR>
  display.drawFastHLine(7, 15, 114, SSD1306_WHITE);<BR>
<BR>
  display.drawPixel(7, 7, SSD1306_WHITE);<BR>
  display.drawPixel(120, 7, SSD1306_WHITE);<BR>
<BR>
  display.setTextSize(1);<BR>
  display.setTextColor(SSD1306_WHITE);<BR>
  display.setCursor(10, 6);<BR>
  display.print(title);<BR>
<BR>
  if (pageText && pageText[0]) {<BR>
    int16_t x1, y1;<BR>
    uint16_t w, h;<BR>
<BR>
    display.getTextBounds(<BR>
      pageText,<BR>
      0,<BR>
      0,<BR>
      &x1,<BR>
      &y1,<BR>
      &w,<BR>
      &h<BR>
    );<BR>
<BR>
    if (w < 38) {<BR>
      display.setCursor(118 - (int)w, 6);<BR>
      display.print(pageText);<BR>
    }<BR>
  }<BR>
}<BR>
<BR>
void drawArcadeButton(<BR>
  int x,<BR>
  int y,<BR>
  int width,<BR>
  int height,<BR>
  const char *label,<BR>
  bool selected,<BR>
  bool buttonState<BR>
) {<BR>
  bool filled = selected && buttonState == HIGH;<BR>
<BR>
  if (filled) {<BR>
    display.fillRoundRect(<BR>
      x, y,<BR>
      width, height,<BR>
      2,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    display.setTextColor(SSD1306_BLACK);<BR>
  } else {<BR>
    display.drawRoundRect(<BR>
      x, y,<BR>
      width, height,<BR>
      2,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    display.setTextColor(SSD1306_WHITE);<BR>
  }<BR>
<BR>
  int16_t x1, y1;<BR>
  uint16_t w, h;<BR>
<BR>
  display.getTextBounds(<BR>
    label,<BR>
    0,<BR>
    0,<BR>
    &x1,<BR>
    &y1,<BR>
    &w,<BR>
    &h<BR>
  );<BR>
<BR>
  int tx = x + ((width - (int)w) / 2);<BR>
  int ty = y + ((height - (int)h) / 2) - y1;<BR>
<BR>
  display.setCursor(tx, ty);<BR>
  display.print(label);<BR>
<BR>
  display.setTextColor(SSD1306_WHITE);<BR>
}<BR>
<BR>
void drawWorldIllustration(<BR>
  byte world,<BR>
  int x,<BR>
  int y<BR>
) {<BR>
  display.drawRoundRect(x, y, 34, 26, 3, SSD1306_WHITE);<BR>
<BR>
  if (world == 0) {<BR>
    display.drawLine(x + 4, y + 7, x + 11, y + 3, SSD1306_WHITE);<BR>
    display.drawLine(x + 11, y + 3, x + 18, y + 7, SSD1306_WHITE);<BR>
    display.drawRect(x + 7, y + 9, 20, 12, SSD1306_WHITE);<BR>
    display.drawFastVLine(x + 12, y + 11, 10, SSD1306_WHITE);<BR>
    display.drawFastVLine(x + 21, y + 11, 10, SSD1306_WHITE);<BR>
    display.drawLine(x + 2, y + 21, x + 7, y + 16, SSD1306_WHITE);<BR>
  }<BR>
  else if (world == 1) {<BR>
    display.drawCircle(x + 25, y + 7, 3, SSD1306_WHITE);<BR>
    display.drawLine(x + 2, y + 21, x + 11, y + 15, SSD1306_WHITE);<BR>
    display.drawLine(x + 11, y + 15, x + 21, y + 21, SSD1306_WHITE);<BR>
    display.drawLine(x + 21, y + 21, x + 31, y + 16, SSD1306_WHITE);<BR>
    display.drawFastVLine(x + 6, y + 6, 10, SSD1306_WHITE);<BR>
    display.drawLine(x + 3, y + 10, x + 6, y + 10, SSD1306_WHITE);<BR>
  }<BR>
  else if (world == 2) {<BR>
    display.drawRect(x + 3, y + 11, 7, 11, SSD1306_WHITE);<BR>
    display.drawRect(x + 12, y + 5, 9, 17, SSD1306_WHITE);<BR>
    display.drawRect(x + 23, y + 9, 7, 13, SSD1306_WHITE);<BR>
    display.drawPixel(x + 15, y + 9, SSD1306_WHITE);<BR>
    display.drawPixel(x + 18, y + 9, SSD1306_WHITE);<BR>
    display.drawPixel(x + 15, y + 14, SSD1306_WHITE);<BR>
    display.drawPixel(x + 25, y + 13, SSD1306_WHITE);<BR>
  }<BR>
  else {<BR>
    display.drawCircle(x + 18, y + 13, 7, SSD1306_WHITE);<BR>
    display.drawCircle(x + 18, y + 13, 3, SSD1306_WHITE);<BR>
    display.drawLine(x + 7, y + 17, x + 28, y + 8, SSD1306_WHITE);<BR>
    display.drawPixel(x + 5, y + 5, SSD1306_WHITE);<BR>
    display.drawPixel(x + 28, y + 21, SSD1306_WHITE);<BR>
    display.drawPixel(x + 30, y + 4, SSD1306_WHITE);<BR>
  }<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// MAIN MENU<BR>
//========================================================================================================================<BR>
<BR>
void drawMainMenu(bool currentButtonState) {<BR>
  display.clearDisplay();<BR>
<BR>
  display.drawRoundRect(1, 1, 126, 62, 5, SSD1306_WHITE);<BR>
<BR>
  byte phase = (byte)((millis() / 90UL) & 7);<BR>
<BR>
  display.drawRoundRect(9, 5, 110, 13, 3, SSD1306_WHITE);<BR>
  display.drawFastHLine(14, 17, 100, SSD1306_WHITE);<BR>
<BR>
  display.setTextSize(2);<BR>
  display.setTextColor(SSD1306_WHITE);<BR>
  display.setCursor(34, 4);<BR>
  display.print("JDAKE");<BR>
<BR>
  display.setTextSize(1);<BR>
<BR>
  display.drawPixel(13 + phase * 13, 8, SSD1306_WHITE);<BR>
  display.drawPixel(114 - phase * 13, 15, SSD1306_WHITE);<BR>
<BR>
  const char *labels[3] = {<BR>
    "START RUN",<BR>
    "TUTORIAL",<BR>
    "SETTINGS"<BR>
  };<BR>
<BR>
  const int ys[3] = {<BR>
    21, 32, 43<BR>
  };<BR>
<BR>
  for (byte i = 0; i < 3; i++) {<BR>
    drawArcadeButton(<BR>
      19,<BR>
      ys[i],<BR>
      90,<BR>
      9,<BR>
      labels[i],<BR>
      startSelection == i,<BR>
      currentButtonState<BR>
    );<BR>
<BR>
    if (startSelection == i) {<BR>
      display.drawPixel(12, ys[i] + 4, SSD1306_WHITE);<BR>
      display.drawPixel(115, ys[i] + 4, SSD1306_WHITE);<BR>
    }<BR>
  }<BR>
<BR>
  display.drawFastHLine(10, 55, 108, SSD1306_WHITE);<BR>
<BR>
  display.setTextSize(1);<BR>
  display.setTextColor(SSD1306_WHITE);<BR>
  display.setCursor(11, 56);<BR>
<BR>
  display.print("BEST ");<BR>
  display.print((unsigned int)getDifficultyBestScore((byte)selectedDifficulty));<BR>
<BR>
  display.setCursor(77, 56);<BR>
  display.print(difficultyNames[selectedDifficulty]);<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// PLAYER STATISTICS AND ACHIEVEMENTS<BR>
//========================================================================================================================<BR>
<BR>
void saveLifetimeStatistics() {<BR>
  EEPROM.put(<BR>
    EEPROM_FOODS_ADDRESS,<BR>
    lifetimeFoods<BR>
  );<BR>
<BR>
  EEPROM.put(<BR>
    EEPROM_POWERUPS_ADDRESS,<BR>
    lifetimePowerUps<BR>
  );<BR>
<BR>
  EEPROM.put(<BR>
    EEPROM_GAMES_ADDRESS,<BR>
    gamesPlayed<BR>
  );<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_BEST_COMBO_ADDRESS,<BR>
    bestCombo<BR>
  );<BR>
<BR>
  // Do not write the default global value before setup has loaded<BR>
  // the saved skin. Once loaded, keep the redundant EEPROM record fresh.<BR>
<BR>
  if (snakeStyleStorageReady) {<BR>
    saveSelectedSnakeStyle();<BR>
  }<BR>
<BR>
  EEPROM.put(<BR>
    EEPROM_BONUS_ADDRESS,<BR>
    bonusRewards<BR>
  );<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_ACHIEVEMENTS_ADDRESS,<BR>
    achievementFlags<BR>
  );<BR>
}<BR>
<BR>
void loadAchievements() {<BR>
  byte magic = EEPROM.read(<BR>
    EEPROM_MAGIC_ADDRESS<BR>
  );<BR>
<BR>
  if (magic != EEPROM_MAGIC) {<BR>
    lifetimeFoods = 0;<BR>
    lifetimePowerUps = 0;<BR>
    gamesPlayed = 0;<BR>
    bonusRewards = 0;<BR>
    bestCombo = 0;<BR>
    achievementFlags = 0;<BR>
<BR>
    for (int i = 0; i < 4; i++) {<BR>
      unsigned int oldScore;<BR>
<BR>
      EEPROM.get(<BR>
        EEPROM_HIGH_SCORE_ADDRESS + i * 2,<BR>
        oldScore<BR>
      );<BR>
<BR>
      if (oldScore > MAX_SCORE) {<BR>
        oldScore = 0;<BR>
      }<BR>
<BR>
      EEPROM.put(<BR>
        EEPROM_HIGH_SCORE_ADDRESS + i * 2,<BR>
        oldScore<BR>
      );<BR>
    }<BR>
<BR>
    difficultyClearFlags = 0;<BR>
<BR>
    EEPROM.update(<BR>
      EEPROM_DIFFICULTY_CLEAR_ADDRESS,<BR>
      difficultyClearFlags<BR>
    );<BR>
<BR>
    EEPROM.update(<BR>
      EEPROM_DIFFICULTY_CLEAR_MAGIC_ADDRESS,<BR>
      EEPROM_DIFFICULTY_CLEAR_MAGIC<BR>
    );<BR>
<BR>
    EEPROM.update(<BR>
      EEPROM_MAGIC_ADDRESS,<BR>
      EEPROM_MAGIC<BR>
    );<BR>
<BR>
    saveLifetimeStatistics();<BR>
<BR>
    return;<BR>
  }<BR>
<BR>
  EEPROM.get(<BR>
    EEPROM_FOODS_ADDRESS,<BR>
    lifetimeFoods<BR>
  );<BR>
<BR>
  EEPROM.get(<BR>
    EEPROM_POWERUPS_ADDRESS,<BR>
    lifetimePowerUps<BR>
  );<BR>
<BR>
  EEPROM.get(<BR>
    EEPROM_GAMES_ADDRESS,<BR>
    gamesPlayed<BR>
  );<BR>
<BR>
  EEPROM.get(<BR>
    EEPROM_BONUS_ADDRESS,<BR>
    bonusRewards<BR>
  );<BR>
<BR>
  bestCombo = EEPROM.read(<BR>
    EEPROM_BEST_COMBO_ADDRESS<BR>
  );<BR>
<BR>
  if (bestCombo > 100) {<BR>
    bestCombo = 0;<BR>
  }<BR>
<BR>
  achievementFlags = EEPROM.read(<BR>
    EEPROM_ACHIEVEMENTS_ADDRESS<BR>
  );<BR>
<BR>
  if (<BR>
    EEPROM.read(EEPROM_DIFFICULTY_CLEAR_MAGIC_ADDRESS)<BR>
    != EEPROM_DIFFICULTY_CLEAR_MAGIC<BR>
  ) {<BR>
    difficultyClearFlags = 0;<BR>
<BR>
    EEPROM.update(<BR>
      EEPROM_DIFFICULTY_CLEAR_ADDRESS,<BR>
      difficultyClearFlags<BR>
    );<BR>
<BR>
    EEPROM.update(<BR>
      EEPROM_DIFFICULTY_CLEAR_MAGIC_ADDRESS,<BR>
      EEPROM_DIFFICULTY_CLEAR_MAGIC<BR>
    );<BR>
  }<BR>
  else {<BR>
    difficultyClearFlags =<BR>
      EEPROM.read(EEPROM_DIFFICULTY_CLEAR_ADDRESS);<BR>
<BR>
    difficultyClearFlags &= 0x0F;<BR>
  }<BR>
}<BR>
<BR>
// RELIABLE SNAKE-SKIN EEPROM STORAGE<BR>
<BR>
void saveSelectedSnakeStyle() {<BR>
  if (selectedSnakeStyle < 0 || selectedSnakeStyle > 8) {<BR>
    selectedSnakeStyle = 0;<BR>
  }<BR>
<BR>
  byte skin = (byte)selectedSnakeStyle;<BR>
  byte check = (byte)(EEPROM_SNAKE_STYLE_CHECK_SEED ^ skin);<BR>
<BR>
  EEPROM.update(EEPROM_SNAKE_STYLE_ADDRESS, skin);<BR>
  EEPROM.update(EEPROM_SNAKE_STYLE_BACKUP_ADDRESS, skin);<BR>
  EEPROM.update(EEPROM_SNAKE_STYLE_CHECK_ADDRESS, check);<BR>
<BR>
  if (<BR>
    EEPROM.read(EEPROM_SNAKE_STYLE_ADDRESS) != skin ||<BR>
    EEPROM.read(EEPROM_SNAKE_STYLE_BACKUP_ADDRESS) != skin ||<BR>
    EEPROM.read(EEPROM_SNAKE_STYLE_CHECK_ADDRESS) != check<BR>
  ) {<BR>
    startStatusToast("SKIN SAVE ERROR");<BR>
  }<BR>
}<BR>
<BR>
void loadSelectedSnakeStyle() {<BR>
  byte legacySkin = EEPROM.read(EEPROM_SNAKE_STYLE_ADDRESS);<BR>
  byte backupSkin = EEPROM.read(EEPROM_SNAKE_STYLE_BACKUP_ADDRESS);<BR>
  byte backupCheck = EEPROM.read(EEPROM_SNAKE_STYLE_CHECK_ADDRESS);<BR>
<BR>
  bool backupValid =<BR>
    backupSkin <= 8 &&<BR>
    backupCheck == (byte)(EEPROM_SNAKE_STYLE_CHECK_SEED ^ backupSkin);<BR>
<BR>
  byte loadedSkin = backupValid ? backupSkin : legacySkin;<BR>
<BR>
  if (loadedSkin > 8) {<BR>
    loadedSkin = 0;<BR>
  }<BR>
<BR>
  selectedSnakeStyle = (int)loadedSkin;<BR>
  snakeStyleStorageReady = true;<BR>
<BR>
  if (!isSnakeSkinUnlocked((byte)selectedSnakeStyle)) {<BR>
    selectedSnakeStyle = 0;<BR>
  }<BR>
<BR>
  saveSelectedSnakeStyle();<BR>
}<BR>
<BR>
void loadGameProgression() {<BR>
  if (<BR>
    EEPROM.read(EEPROM_PROGRESSION_MAGIC_ADDRESS)<BR>
    != EEPROM_PROGRESSION_MAGIC<BR>
  ) {<BR>
    worldCompletionFlags = 0;<BR>
    secretChallengeFlags = 0;<BR>
<BR>
    EEPROM.update(EEPROM_WORLD_CLEAR_ADDRESS, 0);<BR>
    EEPROM.update(EEPROM_SECRET_FLAGS_ADDRESS, 0);<BR>
<BR>
    for (byte i = 0; i < 4; i++) {<BR>
      unsigned int emptyScore = 0;<BR>
<BR>
      EEPROM.put(<BR>
        EEPROM_ENDLESS_HIGHSCORE_ADDRESS + i * 2,<BR>
        emptyScore<BR>
      );<BR>
    }<BR>
<BR>
    EEPROM.update(<BR>
      EEPROM_PROGRESSION_MAGIC_ADDRESS,<BR>
      EEPROM_PROGRESSION_MAGIC<BR>
    );<BR>
  }<BR>
  else {<BR>
    worldCompletionFlags =<BR>
      EEPROM.read(EEPROM_WORLD_CLEAR_ADDRESS) & 0x0F;<BR>
<BR>
    secretChallengeFlags =<BR>
      EEPROM.read(EEPROM_SECRET_FLAGS_ADDRESS) & 0x07;<BR>
  }<BR>
}<BR>
<BR>
// PERSONAL UNLOCK SEED<BR>
<BR>
void applyPersonalUnlocks() {<BR>
#if JDAKE_PERSONAL_UNLOCKS<BR>
<BR>
  achievementFlags = 0xFF;<BR>
  difficultyClearFlags = 0x0F;<BR>
<BR>
  EEPROM.update(EEPROM_ACHIEVEMENTS_ADDRESS, achievementFlags);<BR>
  EEPROM.update(EEPROM_DIFFICULTY_CLEAR_ADDRESS, difficultyClearFlags);<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_DIFFICULTY_CLEAR_MAGIC_ADDRESS,<BR>
    EEPROM_DIFFICULTY_CLEAR_MAGIC<BR>
  );<BR>
<BR>
  if (lifetimeFoods < 100UL) lifetimeFoods = 100UL;<BR>
  if (lifetimePowerUps < 5U) lifetimePowerUps = 5U;<BR>
  if (gamesPlayed < 25U) gamesPlayed = 25U;<BR>
  if (bestCombo < 10U) bestCombo = 10U;<BR>
  if (bonusRewards < 5U) bonusRewards = 5U;<BR>
<BR>
  saveLifetimeStatistics();<BR>
<BR>
  for (byte difficulty = 0; difficulty < 4; difficulty++) {<BR>
    unsigned int savedScore = 0;<BR>
<BR>
    int address =<BR>
      EEPROM_HIGH_SCORE_ADDRESS + difficulty * 2;<BR>
<BR>
    EEPROM.get(address, savedScore);<BR>
<BR>
    if (<BR>
      savedScore < DIFFICULTY_CLEAR_SCORE ||<BR>
      savedScore > MAX_SCORE<BR>
    ) {<BR>
      savedScore = DIFFICULTY_CLEAR_SCORE;<BR>
      EEPROM.put(address, savedScore);<BR>
    }<BR>
  }<BR>
<BR>
  worldCompletionFlags = 0x0F;<BR>
  secretChallengeFlags = 0x07;<BR>
<BR>
  saveGameProgression();<BR>
<BR>
  dailyFoodsProgress = 20;<BR>
  dailyPowerUpsProgress = 3;<BR>
  dailyBestComboTier = 3;<BR>
  dailyCompletedFlags = 0x07;<BR>
<BR>
  dailyElapsedMs = 0;<BR>
  dailyLastTickMillis = millis();<BR>
  dailyLastSaveMillis = millis();<BR>
<BR>
  saveDailyChallenges();<BR>
<BR>
  for (byte difficulty = 0; difficulty < 4; difficulty++) {<BR>
    unsigned int savedEndlessScore = 0;<BR>
<BR>
    int address =<BR>
      EEPROM_ENDLESS_HIGHSCORE_ADDRESS + difficulty * 2;<BR>
<BR>
    EEPROM.get(address, savedEndlessScore);<BR>
<BR>
    if (<BR>
      savedEndlessScore < 150U ||<BR>
      savedEndlessScore > MAX_SCORE<BR>
    ) {<BR>
      savedEndlessScore = 150U;<BR>
      EEPROM.put(address, savedEndlessScore);<BR>
    }<BR>
  }<BR>
<BR>
  EEPROM.update(EEPROM_WORLD_CLEAR_ADDRESS, worldCompletionFlags);<BR>
  EEPROM.update(EEPROM_SECRET_FLAGS_ADDRESS, secretChallengeFlags);<BR>
  EEPROM.update(EEPROM_DAILY_COMPLETED_ADDRESS, dailyCompletedFlags);<BR>
<BR>
#endif<BR>
}<BR>
<BR>
void saveGameProgression() {<BR>
  EEPROM.update(<BR>
    EEPROM_PROGRESSION_MAGIC_ADDRESS,<BR>
    EEPROM_PROGRESSION_MAGIC<BR>
  );<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_WORLD_CLEAR_ADDRESS,<BR>
    worldCompletionFlags & 0x0F<BR>
  );<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_SECRET_FLAGS_ADDRESS,<BR>
    secretChallengeFlags & 0x07<BR>
  );<BR>
}<BR>
<BR>
bool allWorldsCompleted() {<BR>
  return (worldCompletionFlags & 0x0F) == 0x0F;<BR>
}<BR>
<BR>
bool allSecretChallengesCompleted() {<BR>
  return (secretChallengeFlags & 0x07) == 0x07;<BR>
}<BR>
<BR>
int getEndlessBestScore(byte difficulty) {<BR>
  if (difficulty > 3) return 0;<BR>
<BR>
  unsigned int value = 0;<BR>
<BR>
  EEPROM.get(<BR>
    EEPROM_ENDLESS_HIGHSCORE_ADDRESS + difficulty * 2,<BR>
    value<BR>
  );<BR>
<BR>
  if (value > MAX_SCORE) value = 0;<BR>
<BR>
  return (int)value;<BR>
}<BR>
<BR>
// FEATURE PROGRESS<BR>
<BR>
void loadFeatureProgress() {<BR>
  if (<BR>
    EEPROM.read(EEPROM_FEATURE_MAGIC_ADDRESS)<BR>
    != EEPROM_FEATURE_MAGIC<BR>
  ) {<BR>
    survivalMedalFlags = 0;<BR>
    equippedAccessory = 0;<BR>
<BR>
    EEPROM.update(<BR>
      EEPROM_MEDAL_FLAGS_ADDRESS,<BR>
      survivalMedalFlags<BR>
    );<BR>
<BR>
    EEPROM.update(<BR>
      EEPROM_EQUIPPED_ACCESSORY_ADDRESS,<BR>
      equippedAccessory<BR>
    );<BR>
<BR>
    EEPROM.update(<BR>
      EEPROM_FEATURE_MAGIC_ADDRESS,<BR>
      EEPROM_FEATURE_MAGIC<BR>
    );<BR>
  }<BR>
  else {<BR>
    survivalMedalFlags =<BR>
      EEPROM.read(EEPROM_MEDAL_FLAGS_ADDRESS) & 0x07;<BR>
<BR>
    equippedAccessory =<BR>
      EEPROM.read(EEPROM_EQUIPPED_ACCESSORY_ADDRESS);<BR>
<BR>
    if (equippedAccessory > 5) {<BR>
      equippedAccessory = 0;<BR>
    }<BR>
  }<BR>
}<BR>
<BR>
void saveFeatureProgress() {<BR>
  EEPROM.update(<BR>
    EEPROM_FEATURE_MAGIC_ADDRESS,<BR>
    EEPROM_FEATURE_MAGIC<BR>
  );<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_MEDAL_FLAGS_ADDRESS,<BR>
    survivalMedalFlags & 0x07<BR>
  );<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_EQUIPPED_ACCESSORY_ADDRESS,<BR>
    equippedAccessory<BR>
  );<BR>
}<BR>
<BR>
void updateSurvivalMedals() {<BR>
  byte completed = 0;<BR>
<BR>
  for (byte i = 0; i < 3; i++) {<BR>
    if (secretChallengeFlags & (1U << i)) {<BR>
      completed++;<BR>
    }<BR>
  }<BR>
<BR>
  byte previous = survivalMedalFlags;<BR>
<BR>
  if (completed >= 1) survivalMedalFlags |= 0x01;<BR>
  if (completed >= 2) survivalMedalFlags |= 0x02;<BR>
  if (completed >= 3) survivalMedalFlags |= 0x04;<BR>
<BR>
  if (survivalMedalFlags != previous) {<BR>
    saveFeatureProgress();<BR>
<BR>
    if (survivalMedalFlags & 0x04) {<BR>
      startStatusToast("GOLD MEDAL EARNED!");<BR>
    }<BR>
    else if (survivalMedalFlags & 0x02) {<BR>
      startStatusToast("SILVER MEDAL EARNED!");<BR>
    }<BR>
    else {<BR>
      startStatusToast("BRONZE MEDAL EARNED!");<BR>
    }<BR>
  }<BR>
}<BR>
<BR>
bool isAccessoryUnlocked(byte accessory) {<BR>
  switch (accessory) {<BR>
    case 0: return true;<BR>
    case 1: return allAchievementsUnlocked();<BR>
    case 2: return (secretChallengeFlags & 0x02) != 0;<BR>
    case 3: return allWorldsCompleted();<BR>
    case 4: return (secretChallengeFlags & 0x01) != 0;<BR>
    case 5: return allSecretChallengesCompleted();<BR>
  }<BR>
<BR>
  return false;<BR>
}<BR>
<BR>
void drawAccessory(<BR>
  byte accessory,<BR>
  int x,<BR>
  int y,<BR>
  uint16_t color<BR>
) {<BR>
  switch (accessory) {<BR>
    case 1:<BR>
      display.drawFastHLine(x - 1, y - 2, 6, color);<BR>
      display.drawLine(x - 1, y - 2, x - 1, y - 5, color);<BR>
      display.drawLine(x - 1, y - 5, x + 1, y - 3, color);<BR>
      display.drawLine(x + 1, y - 3, x + 2, y - 5, color);<BR>
      display.drawLine(x + 2, y - 5, x + 4, y - 2, color);<BR>
      break;<BR>
<BR>
    case 2:<BR>
      display.drawLine(x, y - 1, x - 2, y - 4, color);<BR>
      display.drawLine(x + 3, y - 1, x + 5, y - 4, color);<BR>
      display.drawPixel(x - 2, y - 4, color);<BR>
      display.drawPixel(x + 5, y - 4, color);<BR>
      break;<BR>
<BR>
    case 3:<BR>
      display.drawRoundRect(x - 1, y - 4, 6, 5, 2, color);<BR>
      display.drawFastHLine(x - 1, y - 1, 6, color);<BR>
      break;<BR>
<BR>
    case 4:<BR>
      display.drawLine(x + 2, y - 1, x + 2, y - 5, color);<BR>
      display.drawCircle(x + 2, y - 6, 1, color);<BR>
      break;<BR>
<BR>
    case 5:<BR>
      display.drawRoundRect(x - 1, y - 6, 6, 2, 1, color);<BR>
      break;<BR>
  }<BR>
}<BR>
<BR>
void drawAccessoryGarage(bool buttonState) {<BR>
  static const char *names[7] = {<BR>
    "NONE",<BR>
    "CROWN",<BR>
    "HORNS",<BR>
    "HELMET",<BR>
    "ANTENNA",<BR>
    "HALO",<BR>
    "BACK"<BR>
  };<BR>
<BR>
  static const char *requirements[7] = {<BR>
    "NO ACCESSORY",<BR>
    "ALL ACHIEVEMENTS",<BR>
    "BOSS SLAYER QUEST",<BR>
    "CLEAR ALL 4 WORLDS",<BR>
    "COMBO LEGEND QUEST",<BR>
    "ALL SECRET QUESTS",<BR>
    "RETURN TO SNAKE GARAGE"<BR>
  };<BR>
<BR>
  if (accessoryCursor > 6) accessoryCursor = 0;<BR>
<BR>
  char page[8];<BR>
<BR>
  snprintf(<BR>
    page,<BR>
    sizeof(page),<BR>
    "%u/7",<BR>
    accessoryCursor + 1<BR>
  );<BR>
<BR>
  drawArcadeFrame("ACCESSORIES", page);<BR>
<BR>
  bool isBack = accessoryCursor == 6;<BR>
  bool unlocked = isBack || isAccessoryUnlocked(accessoryCursor);<BR>
<BR>
  bool inverted = buttonState == HIGH;<BR>
<BR>
  uint16_t ink =<BR>
    inverted ? SSD1306_BLACK : SSD1306_WHITE;<BR>
<BR>
  if (inverted) {<BR>
    display.fillRoundRect(8, 18, 112, 29, 4, SSD1306_WHITE);<BR>
  } else {<BR>
    display.drawRoundRect(8, 18, 112, 29, 4, SSD1306_WHITE);<BR>
  }<BR>
<BR>
  display.setTextColor(ink);<BR>
<BR>
  display.setCursor(15, 23);<BR>
  display.print(names[accessoryCursor]);<BR>
<BR>
  display.setCursor(15, 36);<BR>
<BR>
  if (isBack) {<BR>
    display.print("PRESS TO GO BACK");<BR>
  }<BR>
  else {<BR>
    display.print(<BR>
      equippedAccessory == accessoryCursor<BR>
      ? "EQUIPPED"<BR>
      : (unlocked ? "UNLOCKED" : "LOCKED")<BR>
    );<BR>
<BR>
    if (accessoryCursor > 0) {<BR>
      drawAccessory(accessoryCursor, 99, 38, ink);<BR>
    }<BR>
  }<BR>
<BR>
  display.setTextColor(SSD1306_WHITE);<BR>
<BR>
  drawCenteredTextInBox(<BR>
    requirements[accessoryCursor],<BR>
    49,<BR>
    5,<BR>
    118<BR>
  );<BR>
<BR>
  display.setCursor(9, 58);<BR>
  display.print("L/R ITEM  PRESS");<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
void drawMedalsScreen() {<BR>
  drawArcadeFrame("SURVIVAL MEDALS", "1/1");<BR>
<BR>
  const char *names[3] = {<BR>
    "BRONZE",<BR>
    "SILVER",<BR>
    "GOLD"<BR>
  };<BR>
<BR>
  const char *goals[3] = {<BR>
    "1 QUEST",<BR>
    "2 QUESTS",<BR>
    "3 QUESTS"<BR>
  };<BR>
<BR>
  for (byte i = 0; i < 3; i++) {<BR>
    int y = 19 + i * 13;<BR>
<BR>
    bool earned =<BR>
      (survivalMedalFlags & (1U << i)) != 0;<BR>
<BR>
    display.drawRoundRect(7, y, 114, 11, 2, SSD1306_WHITE);<BR>
    display.drawCircle(14, y + 5, 3, SSD1306_WHITE);<BR>
<BR>
    if (earned) {<BR>
      display.fillCircle(14, y + 5, 2, SSD1306_WHITE);<BR>
    }<BR>
<BR>
    display.setCursor(21, y + 2);<BR>
    display.print(names[i]);<BR>
<BR>
    display.setCursor(64, y + 2);<BR>
    display.print(goals[i]);<BR>
  }<BR>
<BR>
  display.setCursor(10, 58);<BR>
  display.print("PRESS TO RETURN");<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// METEOR SHOWER<BR>
//========================================================================================================================<BR>
<BR>
byte meteorState = 0;<BR>
<BR>
int meteorX = 64;<BR>
int meteorY = 32;<BR>
int meteorCurrentY = -10;<BR>
<BR>
unsigned long meteorStateStart = 0;<BR>
unsigned long nextMeteorAt = 0;<BR>
<BR>
unsigned long meteorPauseStarted = 0;<BR>
<BR>
bool meteorClockPaused = false;<BR>
<BR>
const unsigned long METEOR_WARNING_MS = 900UL;<BR>
const unsigned long METEOR_FALL_MS = 500UL;<BR>
const unsigned long METEOR_IMPACT_MS = 400UL;<BR>
<BR>
void updateMeteorShower() {<BR>
  if (gameMode != WORLD_MODE || selectedWorld != 3) {<BR>
    meteorState = 0;<BR>
    meteorCurrentY = -10;<BR>
    return;<BR>
  }<BR>
<BR>
  unsigned long now = millis();<BR>
<BR>
  if (meteorState == 0) {<BR>
    if (nextMeteorAt == 0) {<BR>
      nextMeteorAt = now + 3500UL;<BR>
    }<BR>
<BR>
    if ((long)(now - nextMeteorAt) >= 0) {<BR>
      meteorX = random(2, 30) * 4;<BR>
      meteorY = random(4, 14) * 4;<BR>
<BR>
      meteorCurrentY = -10;<BR>
      meteorState = 1;<BR>
      meteorStateStart = now;<BR>
    }<BR>
  }<BR>
  else if (meteorState == 1) {<BR>
    if (now - meteorStateStart >= METEOR_WARNING_MS) {<BR>
      meteorState = 2;<BR>
      meteorStateStart = now;<BR>
      meteorCurrentY = -10;<BR>
    }<BR>
  }<BR>
  else if (meteorState == 2) {<BR>
    unsigned long elapsed = now - meteorStateStart;<BR>
<BR>
    if (elapsed >= METEOR_FALL_MS) {<BR>
      meteorCurrentY = meteorY;<BR>
      meteorState = 3;<BR>
      meteorStateStart = now;<BR>
<BR>
      spawnParticleBurst(<BR>
        meteorX + 4,<BR>
        meteorY + 4,<BR>
        8<BR>
      );<BR>
    }<BR>
    else {<BR>
      meteorCurrentY =<BR>
        -10 + (int)(((long)(meteorY + 10) * (long)elapsed) /<BR>
                    (long)METEOR_FALL_MS);<BR>
    }<BR>
  }<BR>
  else if (<BR>
    meteorState == 3 &&<BR>
    now - meteorStateStart >= METEOR_IMPACT_MS<BR>
  ) {<BR>
    meteorState = 0;<BR>
<BR>
    unsigned long interval = 7000UL;<BR>
<BR>
    if (currentLevel > 1) {<BR>
      unsigned long reduction =<BR>
        (unsigned long)(currentLevel - 1) * 350UL;<BR>
<BR>
      interval =<BR>
        reduction >= 4800UL ? 2200UL : 7000UL - reduction;<BR>
    }<BR>
<BR>
    nextMeteorAt = now + interval;<BR>
  }<BR>
}<BR>
<BR>
bool snakeHeadHitsMeteor() {<BR>
  if (<BR>
    gameMode != WORLD_MODE ||<BR>
    selectedWorld != 3 ||<BR>
    meteorState != 3<BR>
  ) {<BR>
    return false;<BR>
  }<BR>
<BR>
  return rectanglesOverlap(<BR>
    snakeX[0],<BR>
    snakeY[0],<BR>
    SNAKE_SEGMENT_SIZE,<BR>
    SNAKE_SEGMENT_SIZE,<BR>
    meteorX,<BR>
    meteorY,<BR>
    8,<BR>
    8<BR>
  );<BR>
}<BR>
<BR>
void drawMeteorShower() {<BR>
  if (<BR>
    gameMode != WORLD_MODE ||<BR>
    selectedWorld != 3 ||<BR>
    meteorState == 0<BR>
  ) {<BR>
    return;<BR>
  }<BR>
<BR>
  if (meteorState == 1) {<BR>
    display.drawCircle(<BR>
      meteorX + 4,<BR>
      meteorY + 4,<BR>
      4,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    display.drawFastHLine(<BR>
      meteorX + 1,<BR>
      meteorY + 4,<BR>
      6,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    display.drawFastVLine(<BR>
      meteorX + 4,<BR>
      meteorY + 1,<BR>
      6,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    if ((millis() / 120UL) & 1) {<BR>
      display.drawPixel(<BR>
        meteorX + 4,<BR>
        meteorY + 4,<BR>
        SSD1306_WHITE<BR>
      );<BR>
    }<BR>
  }<BR>
  else if (meteorState == 2) {<BR>
    int cx = meteorX + 4;<BR>
    int cy = meteorCurrentY + 4;<BR>
<BR>
    display.drawLine(cx - 3, cy - 5, cx + 1, cy - 1, SSD1306_WHITE);<BR>
    display.drawLine(cx - 6, cy - 7, cx - 2, cy - 3, SSD1306_WHITE);<BR>
    display.drawLine(cx - 2, cy - 4, cx + 3, cy + 1, SSD1306_WHITE);<BR>
    display.fillCircle(cx + 1, cy + 1, 3, SSD1306_WHITE);<BR>
  }<BR>
  else if (meteorState == 3) {<BR>
    display.drawCircle(meteorX + 4, meteorY + 4, 5, SSD1306_WHITE);<BR>
    display.drawFastHLine(meteorX - 2, meteorY + 4, 12, SSD1306_WHITE);<BR>
    display.drawFastVLine(meteorX + 4, meteorY - 2, 12, SSD1306_WHITE);<BR>
    display.fillCircle(meteorX + 4, meteorY + 4, 2, SSD1306_WHITE);<BR>
  }<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// SECRET CHALLENGES AND GAME PROGRESSION<BR>
//========================================================================================================================<BR>
<BR>
void updateSecretChallenges() {<BR>
  byte previous = secretChallengeFlags;<BR>
<BR>
  if (comboCount >= 10) {<BR>
    secretChallengeFlags |= 0x01;<BR>
  }<BR>
<BR>
  if (gameMode == ENDLESS_MODE && score >= 150) {<BR>
    secretChallengeFlags |= 0x04;<BR>
  }<BR>
<BR>
  if (secretChallengeFlags != previous) {<BR>
    saveGameProgression();<BR>
    updateSurvivalMedals();<BR>
<BR>
    if (<BR>
      allSecretChallengesCompleted() &&<BR>
      previous != 0x07<BR>
    ) {<BR>
      startStatusToast("PHANTOM SKIN UNLOCKED!");<BR>
    }<BR>
  }<BR>
}<BR>
<BR>
void startGameMode(GameMode mode) {<BR>
  gameMode = mode;<BR>
  practiceMode = false;<BR>
<BR>
  resetGame(true);<BR>
<BR>
  state = PLAYING;<BR>
}<BR>
<BR>
int getDifficultyBestScore(byte difficulty) {<BR>
  unsigned int value = 0;<BR>
<BR>
  if (difficulty > 3) {<BR>
    return 0;<BR>
  }<BR>
<BR>
  EEPROM.get(<BR>
    EEPROM_HIGH_SCORE_ADDRESS + difficulty * 2,<BR>
    value<BR>
  );<BR>
<BR>
  if (value > MAX_SCORE) {<BR>
    value = 0;<BR>
  }<BR>
<BR>
  return value;<BR>
}<BR>
<BR>
void updateHighScore() {<BR>
  if (practiceMode) return;<BR>
<BR>
  if (gameMode == ENDLESS_MODE) {<BR>
    unsigned int oldScore =<BR>
      (unsigned int)getEndlessBestScore((byte)selectedDifficulty);<BR>
<BR>
    if ((unsigned int)score > oldScore) {<BR>
      unsigned int newScore = (unsigned int)score;<BR>
<BR>
      EEPROM.put(<BR>
        EEPROM_ENDLESS_HIGHSCORE_ADDRESS + selectedDifficulty * 2,<BR>
        newScore<BR>
      );<BR>
<BR>
      newRecordThisRun = true;<BR>
    }<BR>
<BR>
    return;<BR>
  }<BR>
<BR>
  if (gameMode != NORMAL_MODE) return;<BR>
<BR>
  unsigned int oldScore =<BR>
    getDifficultyBestScore((byte)selectedDifficulty);<BR>
<BR>
  if ((unsigned int)score > oldScore) {<BR>
    unsigned int newScore = (unsigned int)score;<BR>
<BR>
    EEPROM.put(<BR>
      EEPROM_HIGH_SCORE_ADDRESS + selectedDifficulty * 2,<BR>
      newScore<BR>
    );<BR>
<BR>
    newRecordThisRun = true;<BR>
  }<BR>
}<BR>
<BR>
bool isWorldUnlocked(byte world) {<BR>
  if (developerUnlockFlags & 0x01) return true;<BR>
<BR>
  switch (world) {<BR>
    case 0:<BR>
      return true;<BR>
<BR>
    case 1:<BR>
      return lifetimeFoods >= 100 ||<BR>
             (worldCompletionFlags & (1U << 1)) != 0;<BR>
<BR>
    case 2:<BR>
      return (difficultyClearFlags & (1U << 1)) ||<BR>
             getDifficultyBestScore(1) >= DIFFICULTY_CLEAR_SCORE ||<BR>
             (worldCompletionFlags & (1U << 2)) != 0;<BR>
<BR>
    case 3:<BR>
      return (difficultyClearFlags & (1U << 2)) ||<BR>
             getDifficultyBestScore(2) >= DIFFICULTY_CLEAR_SCORE ||<BR>
             (worldCompletionFlags & (1U << 3)) != 0;<BR>
  }<BR>
<BR>
  return false;<BR>
}<BR>
<BR>
bool allAchievementsUnlocked() {<BR>
  return (developerUnlockFlags & 0x04) ||<BR>
         ((achievementFlags == 0xFF) && allDifficultiesBeaten());<BR>
}<BR>
<BR>
bool isSnakeSkinUnlocked(byte style) {<BR>
  if (style <= 2) return true;<BR>
<BR>
  if (developerUnlockFlags & 0x02) return true;<BR>
<BR>
  if (style == 3) return (dailyCompletedFlags & 0x01) != 0;<BR>
  if (style == 4) return (dailyCompletedFlags & 0x02) != 0;<BR>
  if (style == 5) return (dailyCompletedFlags & 0x04) != 0;<BR>
  if (style == 6) return allAchievementsUnlocked();<BR>
  if (style == 7) return allSecretChallengesCompleted();<BR>
  if (style == 8) return allWorldsCompleted();<BR>
<BR>
  return false;<BR>
}<BR>
<BR>
const char *getWorldUnlockRequirement(byte world) {<BR>
  switch (world) {<BR>
    case 0:<BR>
      return "ALWAYS OPEN";<BR>
<BR>
    case 1:<BR>
      return "100 FOODS";<BR>
<BR>
    case 2:<BR>
      return "NORMAL CLEAR";<BR>
<BR>
    case 3:<BR>
      return "HARD CLEAR";<BR>
  }<BR>
<BR>
  return "LOCKED";<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// WORLD BORDER AND OBSTACLES<BR>
//========================================================================================================================<BR>
<BR>
void drawWorldBorder() {<BR>
  display.drawRect(<BR>
    0,<BR>
    10,<BR>
    SCREEN_WIDTH,<BR>
    SCREEN_HEIGHT - 10,<BR>
    SSD1306_WHITE<BR>
  );<BR>
<BR>
  if (gameMode != WORLD_MODE) return;<BR>
<BR>
  if (selectedWorld == 0) {<BR>
    display.drawLine(2, 13, 7, 20, SSD1306_WHITE);<BR>
    display.drawLine(7, 20, 3, 27, SSD1306_WHITE);<BR>
    display.drawLine(4, 19, 9, 17, SSD1306_WHITE);<BR>
<BR>
    display.drawLine(121, 14, 116, 21, SSD1306_WHITE);<BR>
    display.drawLine(116, 21, 121, 28, SSD1306_WHITE);<BR>
    display.drawLine(120, 20, 115, 18, SSD1306_WHITE);<BR>
<BR>
    display.drawPixel(8, 31, SSD1306_WHITE);<BR>
    display.drawPixel(118, 35, SSD1306_WHITE);<BR>
  }<BR>
  else if (selectedWorld == 1) {<BR>
    display.drawLine(4, 35, 4, 45, SSD1306_WHITE);<BR>
    display.drawLine(2, 39, 2, 43, SSD1306_WHITE);<BR>
    display.drawLine(2, 39, 4, 39, SSD1306_WHITE);<BR>
<BR>
    display.drawLine(119, 32, 119, 43, SSD1306_WHITE);<BR>
    display.drawLine(117, 36, 117, 40, SSD1306_WHITE);<BR>
    display.drawLine(117, 36, 119, 36, SSD1306_WHITE);<BR>
<BR>
    display.drawPixel(8, 49, SSD1306_WHITE);<BR>
    display.drawPixel(114, 51, SSD1306_WHITE);<BR>
  }<BR>
  else if (selectedWorld == 2) {<BR>
    display.drawRect(3, 16, 5, 5, SSD1306_WHITE);<BR>
    display.drawRect(115, 16, 5, 5, SSD1306_WHITE);<BR>
<BR>
    display.drawLine(3, 28, 8, 28, SSD1306_WHITE);<BR>
    display.drawLine(115, 28, 120, 28, SSD1306_WHITE);<BR>
<BR>
    display.drawPixel(5, 39, SSD1306_WHITE);<BR>
    display.drawPixel(117, 39, SSD1306_WHITE);<BR>
  }<BR>
  else {<BR>
    display.drawPixel(4, 17, SSD1306_WHITE);<BR>
    display.drawPixel(7, 25, SSD1306_WHITE);<BR>
    display.drawPixel(4, 42, SSD1306_WHITE);<BR>
    display.drawPixel(9, 51, SSD1306_WHITE);<BR>
<BR>
    display.drawPixel(120, 18, SSD1306_WHITE);<BR>
    display.drawPixel(116, 27, SSD1306_WHITE);<BR>
    display.drawPixel(121, 42, SSD1306_WHITE);<BR>
    display.drawPixel(115, 51, SSD1306_WHITE);<BR>
  }<BR>
}<BR>
<BR>
void getWorldObstacle(<BR>
  byte index,<BR>
  int &x,<BR>
  int &y<BR>
) {<BR>
  static const byte positions[4][4][2] = {<BR>
    {{20, 20}, {44, 44}, {84, 20}, {104, 44}},<BR>
    {{20, 44}, {44, 20}, {84, 44}, {104, 20}},<BR>
    {{20, 28}, {44, 48}, {84, 20}, {104, 40}},<BR>
    {{20, 20}, {44, 40}, {84, 48}, {104, 24}}<BR>
  };<BR>
<BR>
  if (index > 3) index = 0;<BR>
<BR>
  x = positions[selectedWorld & 3][index][0];<BR>
  y = positions[selectedWorld & 3][index][1];<BR>
}<BR>
<BR>
bool isWorldObstacleCollision(<BR>
  int x,<BR>
  int y,<BR>
  int w,<BR>
  int h<BR>
) {<BR>
  if (gameMode != WORLD_MODE) return false;<BR>
<BR>
  for (byte i = 0; i < 4; i++) {<BR>
    int ox, oy;<BR>
<BR>
    getWorldObstacle(i, ox, oy);<BR>
<BR>
    if (<BR>
      rectanglesOverlap(<BR>
        x, y, w, h,<BR>
        ox, oy, 6, 6<BR>
      )<BR>
    ) {<BR>
      return true;<BR>
    }<BR>
  }<BR>
<BR>
  return false;<BR>
}<BR>
<BR>
bool snakeHeadHitsWorldObstacle() {<BR>
  return isWorldObstacleCollision(<BR>
    snakeX[0],<BR>
    snakeY[0],<BR>
    SNAKE_SEGMENT_SIZE,<BR>
    SNAKE_SEGMENT_SIZE<BR>
  );<BR>
}<BR>
<BR>
void drawWorldObstacles() {<BR>
  if (gameMode != WORLD_MODE) return;<BR>
<BR>
  for (byte i = 0; i < 4; i++) {<BR>
    int x, y;<BR>
<BR>
    getWorldObstacle(i, x, y);<BR>
<BR>
    if (selectedWorld == 0) {<BR>
      display.drawRoundRect(x, y, 6, 6, 1, SSD1306_WHITE);<BR>
      display.drawFastVLine(x + 2, y + 1, 4, SSD1306_WHITE);<BR>
      display.drawPixel(x + 4, y + 1, SSD1306_WHITE);<BR>
      display.drawPixel(x + 1, y + 4, SSD1306_WHITE);<BR>
    }<BR>
    else if (selectedWorld == 1) {<BR>
      display.drawLine(x, y + 5, x + 2, y, SSD1306_WHITE);<BR>
      display.drawLine(x + 2, y, x + 4, y + 2, SSD1306_WHITE);<BR>
      display.drawLine(x + 4, y + 2, x + 5, y + 5, SSD1306_WHITE);<BR>
      display.drawFastHLine(x + 1, y + 5, 4, SSD1306_WHITE);<BR>
    }<BR>
    else if (selectedWorld == 2) {<BR>
      display.drawRect(x, y, 6, 6, SSD1306_WHITE);<BR>
      display.drawFastVLine(x + 2, y + 1, 4, SSD1306_WHITE);<BR>
      display.drawFastVLine(x + 4, y + 1, 4, SSD1306_WHITE);<BR>
    }<BR>
    else {<BR>
      display.drawCircle(x + 3, y + 3, 2, SSD1306_WHITE);<BR>
      display.drawPixel(x + 2, y + 2, SSD1306_BLACK);<BR>
      display.drawPixel(x + 4, y + 3, SSD1306_BLACK);<BR>
    }<BR>
  }<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// WORLD BOSSES<BR>
//========================================================================================================================<BR>
<BR>
void beginWorldBoss() {<BR>
  if (gameMode != WORLD_MODE || bossEncounterStarted) return;<BR>
<BR>
  bossEncounterStarted = true;<BR>
  bossActive = true;<BR>
  bossHealth = BOSS_MAX_HEALTH;<BR>
  bossAttackState = 0;<BR>
  nextBossAttackAt = millis() + 2500UL;<BR>
<BR>
  startStatusToast("BOSS APPROACHING!");<BR>
<BR>
  spawnParticleBurst(64, 24, 10);<BR>
}<BR>
<BR>
void updateWorldBoss() {<BR>
  if (gameMode != WORLD_MODE || !bossActive) return;<BR>
<BR>
  unsigned long now = millis();<BR>
<BR>
  if (<BR>
    bossAttackState == 0 &&<BR>
    (long)(now - nextBossAttackAt) >= 0<BR>
  ) {<BR>
    bossAttackY = random(4, 14) * 4;<BR>
    bossAttackState = 1;<BR>
    bossAttackStart = now;<BR>
  }<BR>
  else if (<BR>
    bossAttackState == 1 &&<BR>
    now - bossAttackStart >= 1000UL<BR>
  ) {<BR>
    bossAttackState = 2;<BR>
    bossAttackStart = now;<BR>
  }<BR>
  else if (<BR>
    bossAttackState == 2 &&<BR>
    now - bossAttackStart >= 550UL<BR>
  ) {<BR>
    bossAttackState = 0;<BR>
    nextBossAttackAt = now + 3500UL;<BR>
  }<BR>
}<BR>
<BR>
bool snakeHeadHitsBossAttack() {<BR>
  if (<BR>
    gameMode != WORLD_MODE ||<BR>
    !bossActive ||<BR>
    bossAttackState != 2<BR>
  ) {<BR>
    return false;<BR>
  }<BR>
<BR>
  return rectanglesOverlap(<BR>
    snakeX[0],<BR>
    snakeY[0],<BR>
    SNAKE_SEGMENT_SIZE,<BR>
    SNAKE_SEGMENT_SIZE,<BR>
    1,<BR>
    bossAttackY,<BR>
    SCREEN_WIDTH - 2,<BR>
    2<BR>
  );<BR>
}<BR>
<BR>
void drawWorldBoss() {<BR>
  if (gameMode != WORLD_MODE || !bossActive) return;<BR>
<BR>
  display.drawRoundRect(8, 12, 13, 11, 2, SSD1306_WHITE);<BR>
  display.drawPixel(11, 16, SSD1306_WHITE);<BR>
  display.drawPixel(17, 16, SSD1306_WHITE);<BR>
  display.drawFastHLine(11, 19, 6, SSD1306_WHITE);<BR>
<BR>
  display.setTextSize(1);<BR>
  display.setCursor(26, 13);<BR>
  display.print("BOSS");<BR>
<BR>
  display.drawRoundRect(55, 14, 65, 7, 1, SSD1306_WHITE);<BR>
<BR>
  int barWidth = (int)bossHealth * 61 / BOSS_MAX_HEALTH;<BR>
<BR>
  if (barWidth > 0) {<BR>
    display.fillRect(57, 16, barWidth, 3, SSD1306_WHITE);<BR>
  }<BR>
<BR>
  if (bossAttackState == 1) {<BR>
    for (int x = 2; x < SCREEN_WIDTH - 2; x += 8) {<BR>
      display.drawFastHLine(x, bossAttackY, 4, SSD1306_WHITE);<BR>
    }<BR>
<BR>
    display.setCursor(80, 25);<BR>
    display.print("DANGER");<BR>
  }<BR>
  else if (bossAttackState == 2) {<BR>
    display.drawFastHLine(2, bossAttackY, SCREEN_WIDTH - 4, SSD1306_WHITE);<BR>
    display.drawPixel(1, bossAttackY - 1, SSD1306_WHITE);<BR>
    display.drawPixel(126, bossAttackY - 1, SSD1306_WHITE);<BR>
  }<BR>
}<BR>
<BR>
void completeCurrentWorld() {<BR>
  if (gameMode != WORLD_MODE) return;<BR>
<BR>
  byte previousWorlds = worldCompletionFlags;<BR>
  byte previousSecrets = secretChallengeFlags;<BR>
<BR>
  worldCompletionFlags |= (byte)(1U << (selectedWorld & 3));<BR>
  secretChallengeFlags |= 0x02;<BR>
<BR>
  saveGameProgression();<BR>
  updateSurvivalMedals();<BR>
<BR>
  bossActive = false;<BR>
  bossAttackState = 0;<BR>
<BR>
  if (<BR>
    (previousSecrets & 0x02) == 0 &&<BR>
    allSecretChallengesCompleted()<BR>
  ) {<BR>
    startStatusToast("PHANTOM UNLOCKED!");<BR>
  }<BR>
<BR>
  if (<BR>
    allWorldsCompleted() &&<BR>
    previousWorlds != 0x0F<BR>
  ) {<BR>
    startStatusToast("WORLD MASTER READY");<BR>
  }<BR>
  else if ((previousSecrets & 0x02) == 0) {<BR>
    startStatusToast("BOSS SLAYER FOUND!");<BR>
  }<BR>
  else {<BR>
    startStatusToast("BOSS DEFEATED");<BR>
  }<BR>
<BR>
  state = VICTORY;<BR>
  resultAnimationFrame = 0;<BR>
  resultAnimationTimer = millis();<BR>
  fireworksTimer = millis();<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// DAILY CHALLENGES<BR>
//========================================================================================================================<BR>
<BR>
void resetDailyChallengeProgress() {<BR>
  dailyFoodsProgress = 0;<BR>
  dailyPowerUpsProgress = 0;<BR>
  dailyBestComboTier = 0;<BR>
  dailyCompletedFlags = 0;<BR>
<BR>
  if (<BR>
    selectedSnakeStyle >= 3 &&<BR>
    selectedSnakeStyle <= 5<BR>
  ) {<BR>
    selectedSnakeStyle = 0;<BR>
    saveSelectedSnakeStyle();<BR>
  }<BR>
<BR>
  dailyElapsedMs = 0;<BR>
<BR>
  saveDailyChallenges();<BR>
}<BR>
<BR>
void saveDailyChallenges() {<BR>
  EEPROM.update(<BR>
    EEPROM_DAILY_MAGIC_ADDRESS,<BR>
    EEPROM_DAILY_MAGIC<BR>
  );<BR>
<BR>
  EEPROM.put(<BR>
    EEPROM_DAILY_ELAPSED_ADDRESS,<BR>
    dailyElapsedMs<BR>
  );<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_DAILY_FOODS_ADDRESS,<BR>
    dailyFoodsProgress<BR>
  );<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_DAILY_POWERUPS_ADDRESS,<BR>
    dailyPowerUpsProgress<BR>
  );<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_DAILY_COMBO_TIER_ADDRESS,<BR>
    dailyBestComboTier<BR>
  );<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_DAILY_COMPLETED_ADDRESS,<BR>
    dailyCompletedFlags<BR>
  );<BR>
}<BR>
<BR>
void loadDailyChallenges() {<BR>
  if (<BR>
    EEPROM.read(EEPROM_DAILY_MAGIC_ADDRESS)<BR>
    != EEPROM_DAILY_MAGIC<BR>
  ) {<BR>
    dailyFoodsProgress = 0;<BR>
    dailyPowerUpsProgress = 0;<BR>
    dailyBestComboTier = 0;<BR>
    dailyCompletedFlags = 0;<BR>
    dailyElapsedMs = 0;<BR>
<BR>
    saveDailyChallenges();<BR>
  }<BR>
  else {<BR>
    EEPROM.get(<BR>
      EEPROM_DAILY_ELAPSED_ADDRESS,<BR>
      dailyElapsedMs<BR>
    );<BR>
<BR>
    dailyFoodsProgress =<BR>
      EEPROM.read(EEPROM_DAILY_FOODS_ADDRESS);<BR>
<BR>
    dailyPowerUpsProgress =<BR>
      EEPROM.read(EEPROM_DAILY_POWERUPS_ADDRESS);<BR>
<BR>
    dailyBestComboTier =<BR>
      EEPROM.read(EEPROM_DAILY_COMBO_TIER_ADDRESS);<BR>
<BR>
    dailyCompletedFlags =<BR>
      EEPROM.read(EEPROM_DAILY_COMPLETED_ADDRESS);<BR>
<BR>
    if (dailyFoodsProgress > 20) {<BR>
      dailyFoodsProgress = 20;<BR>
    }<BR>
<BR>
    if (dailyPowerUpsProgress > 3) {<BR>
      dailyPowerUpsProgress = 3;<BR>
    }<BR>
<BR>
    if (dailyBestComboTier > 5) {<BR>
      dailyBestComboTier = 5;<BR>
    }<BR>
<BR>
    dailyCompletedFlags &= 0x07;<BR>
<BR>
    if (dailyElapsedMs >= DAILY_CHALLENGE_PERIOD_MS) {<BR>
      resetDailyChallengeProgress();<BR>
    }<BR>
  }<BR>
<BR>
  dailyLastTickMillis = millis();<BR>
  dailyLastSaveMillis = millis();<BR>
}<BR>
<BR>
void completeDailyChallenge(byte index) {<BR>
  if (index >= 3) return;<BR>
<BR>
  byte bit = (byte)(1U << index);<BR>
<BR>
  if (dailyCompletedFlags & bit) return;<BR>
<BR>
  dailyCompletedFlags |= bit;<BR>
<BR>
  saveDailyChallenges();<BR>
}<BR>
<BR>
void updateDailyFoodProgress() {<BR>
  if (dailyCompletedFlags & 0x01) return;<BR>
<BR>
  if (dailyFoodsProgress < 20) {<BR>
    dailyFoodsProgress++;<BR>
  }<BR>
<BR>
  if (dailyFoodsProgress >= 20) {<BR>
    dailyFoodsProgress = 20;<BR>
    completeDailyChallenge(0);<BR>
  }<BR>
  else {<BR>
    saveDailyChallenges();<BR>
  }<BR>
}<BR>
<BR>
void updateDailyPowerUpProgress() {<BR>
  if (dailyCompletedFlags & 0x02) return;<BR>
<BR>
  if (dailyPowerUpsProgress < 3) {<BR>
    dailyPowerUpsProgress++;<BR>
  }<BR>
<BR>
  if (dailyPowerUpsProgress >= 3) {<BR>
    dailyPowerUpsProgress = 3;<BR>
    completeDailyChallenge(1);<BR>
  }<BR>
  else {<BR>
    saveDailyChallenges();<BR>
  }<BR>
}<BR>
<BR>
void updateDailyComboProgress() {<BR>
  if (dailyCompletedFlags & 0x04) return;<BR>
<BR>
  if (comboMultiplier > dailyBestComboTier) {<BR>
    dailyBestComboTier = comboMultiplier;<BR>
  }<BR>
<BR>
  if (dailyBestComboTier >= 3) {<BR>
    completeDailyChallenge(2);<BR>
  }<BR>
  else {<BR>
    saveDailyChallenges();<BR>
  }<BR>
}<BR>
<BR>
void updateDailyChallengesClock() {<BR>
  if (!accountSessionActive) return;<BR>
<BR>
  unsigned long now = millis();<BR>
<BR>
  unsigned long delta =<BR>
    now - dailyLastTickMillis;<BR>
<BR>
  dailyLastTickMillis = now;<BR>
<BR>
  if (dailyElapsedMs < DAILY_CHALLENGE_PERIOD_MS) {<BR>
    if (<BR>
      delta >=<BR>
      DAILY_CHALLENGE_PERIOD_MS - dailyElapsedMs<BR>
    ) {<BR>
      dailyElapsedMs = DAILY_CHALLENGE_PERIOD_MS;<BR>
      resetDailyChallengeProgress();<BR>
    }<BR>
    else {<BR>
      dailyElapsedMs += delta;<BR>
    }<BR>
  }<BR>
<BR>
  if (millis() - dailyLastSaveMillis >= 60000UL) {<BR>
    saveDailyChallenges();<BR>
    dailyLastSaveMillis = millis();<BR>
  }<BR>
}<BR>
<BR>
void drawDailyTaskMark(<BR>
  byte taskIndex,<BR>
  int x,<BR>
  int y<BR>
) {<BR>
  bool completed =<BR>
    (dailyCompletedFlags & (1U << taskIndex)) != 0;<BR>
<BR>
  if (completed) {<BR>
    display.drawLine(x, y + 4, x + 3, y + 7, SSD1306_WHITE);<BR>
    display.drawLine(x + 3, y + 7, x + 10, y, SSD1306_WHITE);<BR>
  }<BR>
  else {<BR>
    display.drawLine(x, y, x + 7, y + 7, SSD1306_WHITE);<BR>
    display.drawLine(x + 7, y, x, y + 7, SSD1306_WHITE);<BR>
  }<BR>
}<BR>
<BR>
void drawDailyTaskCard(<BR>
  byte taskIndex,<BR>
  int y,<BR>
  int height<BR>
) {<BR>
  const char *taskNames[3] = {<BR>
    "EAT 20 FOODS",<BR>
    "COLLECT 3 POWERUPS",<BR>
    "REACH COMBO TIER 3"<BR>
  };<BR>
<BR>
  const char *skinNames[3] = {<BR>
    "FLAME",<BR>
    "FROST",<BR>
    "TOXIC"<BR>
  };<BR>
<BR>
  unsigned int progress = 0;<BR>
  byte target = 0;<BR>
<BR>
  if (taskIndex == 0) {<BR>
    progress = dailyFoodsProgress;<BR>
    target = 20;<BR>
  }<BR>
  else if (taskIndex == 1) {<BR>
    progress = dailyPowerUpsProgress;<BR>
    target = 3;<BR>
  }<BR>
  else {<BR>
    progress = dailyBestComboTier;<BR>
<BR>
    if (progress > 3) progress = 3;<BR>
<BR>
    target = 3;<BR>
  }<BR>
<BR>
  display.drawRect(6, y, 116, height, SSD1306_WHITE);<BR>
<BR>
  display.setCursor(10, y + 1);<BR>
  display.print(taskNames[taskIndex]);<BR>
<BR>
  display.setCursor(10, y + height - 8);<BR>
  display.print("PROG ");<BR>
  display.print(progress);<BR>
  display.print("/");<BR>
  display.print(target);<BR>
  display.print("  ");<BR>
  display.print(skinNames[taskIndex]);<BR>
<BR>
  drawDailyTaskMark(<BR>
    taskIndex,<BR>
    111,<BR>
    y + height - 7<BR>
  );<BR>
}<BR>
<BR>
void drawDailyChallengesScreen(bool currentButtonState) {<BR>
  if (dailyPage > 2) dailyPage = 2;<BR>
<BR>
  char page[8];<BR>
<BR>
  snprintf(<BR>
    page,<BR>
    sizeof(page),<BR>
    "%u/3",<BR>
    dailyPage + 1<BR>
  );<BR>
<BR>
  drawArcadeFrame("DAILY CHALLENGE", page);<BR>
<BR>
  unsigned long remaining =<BR>
    dailyElapsedMs >= DAILY_CHALLENGE_PERIOD_MS<BR>
    ? 0<BR>
    : DAILY_CHALLENGE_PERIOD_MS - dailyElapsedMs;<BR>
<BR>
  display.setCursor(10, 18);<BR>
  display.print("RESET ");<BR>
  display.print(remaining / 3600000UL);<BR>
  display.print("H ");<BR>
  display.print((remaining % 3600000UL) / 60000UL);<BR>
  display.print("M");<BR>
<BR>
  const char *taskNames[3] = {<BR>
    "EAT 20 FOODS",<BR>
    "GET 3 POWERUPS",<BR>
    "COMBO TIER 3"<BR>
  };<BR>
<BR>
  const char *skinNames[3] = {<BR>
    "FLAME",<BR>
    "FROST",<BR>
    "TOXIC"<BR>
  };<BR>
<BR>
  unsigned int progress =<BR>
    dailyPage == 0<BR>
    ? dailyFoodsProgress<BR>
    : (dailyPage == 1 ? dailyPowerUpsProgress : dailyBestComboTier);<BR>
<BR>
  byte target = dailyPage == 0 ? 20 : 3;<BR>
<BR>
  if (progress > target) progress = target;<BR>
<BR>
  bool completed =<BR>
    (dailyCompletedFlags & (1U << dailyPage)) != 0;<BR>
<BR>
  display.drawRoundRect(7, 25, 114, 25, 3, SSD1306_WHITE);<BR>
<BR>
  byte frame = (byte)((millis() / 130UL) & 3);<BR>
<BR>
  drawDailySkinPreview(<BR>
    (byte)(dailyPage + 3),<BR>
    11,<BR>
    33,<BR>
    frame<BR>
  );<BR>
<BR>
  display.drawFastVLine(36, 28, 19, SSD1306_WHITE);<BR>
<BR>
  display.setCursor(42, 29);<BR>
  display.print(taskNames[dailyPage]);<BR>
<BR>
  display.setCursor(42, 37);<BR>
  display.print("PROG ");<BR>
  display.print(progress);<BR>
  display.print('/');<BR>
  display.print(target);<BR>
<BR>
  display.setCursor(42, 44);<BR>
  display.print(completed ? "SKIN UNLOCKED" : skinNames[dailyPage]);<BR>
<BR>
  drawArcadeButton(5, 54, 36, 8, "PREV", dailyMenuSelection == 0, currentButtonState);<BR>
  drawArcadeButton(46, 54, 36, 8, "NEXT", dailyMenuSelection == 1, currentButtonState);<BR>
  drawArcadeButton(87, 54, 36, 8, "BACK", dailyMenuSelection == 2, currentButtonState);<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// ACHIEVEMENTS AND PROGRESSION<BR>
//========================================================================================================================<BR>
<BR>
bool allDifficultiesBeaten() {<BR>
  return (<BR>
    (difficultyClearFlags & 0x0F) == 0x0F<BR>
  );<BR>
}<BR>
<BR>
void markDifficultyBeaten() {<BR>
  if (selectedDifficulty < 0 || selectedDifficulty > 3) return;<BR>
<BR>
  bool championWasUnlocked = allAchievementsUnlocked();<BR>
<BR>
  byte difficultyBit =<BR>
    (byte)(1U << selectedDifficulty);<BR>
<BR>
  difficultyClearFlags |= difficultyBit;<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_DIFFICULTY_CLEAR_ADDRESS,<BR>
    difficultyClearFlags<BR>
  );<BR>
<BR>
  if (selectedDifficulty == 1 || selectedDifficulty == 2) {<BR>
    if (!isWorldUnlocked(selectedWorld)) {<BR>
      selectedWorld = 0;<BR>
    }<BR>
  }<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_WORLD_ADDRESS,<BR>
    selectedWorld<BR>
  );<BR>
<BR>
  if (<BR>
    !championWasUnlocked &&<BR>
    allAchievementsUnlocked()<BR>
  ) {<BR>
    startStatusToast("CHAMPION SKIN UNLOCKED!");<BR>
  }<BR>
}<BR>
<BR>
bool isAchievementUnlocked(byte index) {<BR>
  if (developerUnlockFlags & 0x04) return true;<BR>
<BR>
  if (index < 8) {<BR>
    return (<BR>
      achievementFlags & (1U << index)<BR>
    );<BR>
  }<BR>
<BR>
  if (index == 8) {<BR>
    return allDifficultiesBeaten();<BR>
  }<BR>
<BR>
  return false;<BR>
}<BR>
<BR>
void updateAchievements() {<BR>
  bool championWasUnlocked = allAchievementsUnlocked();<BR>
<BR>
  if (lifetimeFoods >= 1) achievementFlags |= (1U << 0);<BR>
  if (lifetimeFoods >= 50) achievementFlags |= (1U << 1);<BR>
  if (score >= 50) achievementFlags |= (1U << 2);<BR>
  if (score >= 100) achievementFlags |= (1U << 3);<BR>
  if (lifetimePowerUps >= 5) achievementFlags |= (1U << 4);<BR>
  if (comboCount >= 5) achievementFlags |= (1U << 5);<BR>
  if (currentLevel >= 10) achievementFlags |= (1U << 6);<BR>
  if (gamesPlayed >= 25) achievementFlags |= (1U << 7);<BR>
<BR>
  saveLifetimeStatistics();<BR>
<BR>
  if (<BR>
    !championWasUnlocked &&<BR>
    allAchievementsUnlocked()<BR>
  ) {<BR>
    startStatusToast("CHAMPION SKIN UNLOCKED!");<BR>
  }<BR>
}<BR>
<BR>
bool rectanglesOverlap(<BR>
  int ax,<BR>
  int ay,<BR>
  int aw,<BR>
  int ah,<BR>
  int bx,<BR>
  int by,<BR>
  int bw,<BR>
  int bh<BR>
) {<BR>
  return (<BR>
    ax < bx + bw &&<BR>
    ax + aw > bx &&<BR>
    ay < by + bh &&<BR>
    ay + ah > by<BR>
  );<BR>
}<BR>
<BR>
bool rectanglesTouchOrOverlap(<BR>
  int ax,<BR>
  int ay,<BR>
  int aw,<BR>
  int ah,<BR>
  int bx,<BR>
  int by,<BR>
  int bw,<BR>
  int bh<BR>
) {<BR>
  return (<BR>
    ax <= bx + bw &&<BR>
    ax + aw >= bx &&<BR>
    ay <= by + bh &&<BR>
    ay + ah >= by<BR>
  );<BR>
}<BR>
<BR>
int getFoodHitboxX() {<BR>
  return foodX;<BR>
}<BR>
<BR>
int getFoodHitboxY() {<BR>
  return foodY;<BR>
}<BR>
<BR>
int getFoodHitboxWidth() {<BR>
  return FOOD_SIZE;<BR>
}<BR>
<BR>
int getFoodHitboxHeight() {<BR>
  return FOOD_SIZE;<BR>
}<BR>
<BR>
bool snakeHeadHitsWall(int topBoundary) {<BR>
  (void)topBoundary;<BR>
<BR>
  int headX = snakeX[0];<BR>
  int headY = snakeY[0];<BR>
<BR>
  bool hitLeft = rectanglesOverlap(<BR>
    headX,<BR>
    headY,<BR>
    SNAKE_SEGMENT_SIZE,<BR>
    SNAKE_SEGMENT_SIZE,<BR>
    0,<BR>
    10,<BR>
    1,<BR>
    SCREEN_HEIGHT - 10<BR>
  );<BR>
<BR>
  bool hitRight = rectanglesOverlap(<BR>
    headX,<BR>
    headY,<BR>
    SNAKE_SEGMENT_SIZE,<BR>
    SNAKE_SEGMENT_SIZE,<BR>
    SCREEN_WIDTH - 1,<BR>
    10,<BR>
    1,<BR>
    SCREEN_HEIGHT - 10<BR>
  );<BR>
<BR>
  bool hitTop = rectanglesOverlap(<BR>
    headX,<BR>
    headY,<BR>
    SNAKE_SEGMENT_SIZE,<BR>
    SNAKE_SEGMENT_SIZE,<BR>
    0,<BR>
    10,<BR>
    SCREEN_WIDTH,<BR>
    1<BR>
  );<BR>
<BR>
  bool hitBottom = rectanglesOverlap(<BR>
    headX,<BR>
    headY,<BR>
    SNAKE_SEGMENT_SIZE,<BR>
    SNAKE_SEGMENT_SIZE,<BR>
    0,<BR>
    SCREEN_HEIGHT - 1,<BR>
    SCREEN_WIDTH,<BR>
    1<BR>
  );<BR>
<BR>
  return (<BR>
    hitLeft ||<BR>
    hitRight ||<BR>
    hitTop ||<BR>
    hitBottom<BR>
  );<BR>
}<BR>
<BR>
bool snakeHeadHitsBody() {<BR>
  for (int i = 1; i < snakeLength; i++) {<BR>
    if (<BR>
      rectanglesOverlap(<BR>
        snakeX[0],<BR>
        snakeY[0],<BR>
        SNAKE_SEGMENT_SIZE,<BR>
        SNAKE_SEGMENT_SIZE,<BR>
        snakeX[i],<BR>
        snakeY[i],<BR>
        SNAKE_SEGMENT_SIZE,<BR>
        SNAKE_SEGMENT_SIZE<BR>
      )<BR>
    ) {<BR>
      return true;<BR>
    }<BR>
  }<BR>
<BR>
  return false;<BR>
}<BR>
<BR>
bool snakeHeadTouchesFood() {<BR>
  return rectanglesOverlap(<BR>
    snakeX[0],<BR>
    snakeY[0],<BR>
    SNAKE_SEGMENT_SIZE,<BR>
    SNAKE_SEGMENT_SIZE,<BR>
    getFoodHitboxX(),<BR>
    getFoodHitboxY(),<BR>
    getFoodHitboxWidth(),<BR>
    getFoodHitboxHeight()<BR>
  );<BR>
}<BR>
<BR>
bool snakeHeadTouchesPowerUp() {<BR>
  if (!powerUpActiveOnBoard) return false;<BR>
<BR>
  return rectanglesTouchOrOverlap(<BR>
    snakeX[0],<BR>
    snakeY[0],<BR>
    SNAKE_SEGMENT_SIZE,<BR>
    SNAKE_SEGMENT_SIZE,<BR>
    powerUpX,<BR>
    powerUpY,<BR>
    POWERUP_HITBOX_SIZE,<BR>
    POWERUP_HITBOX_SIZE<BR>
  );<BR>
}<BR>
<BR>
void resetPowerUpEffects() {<BR>
  shieldActive = false;<BR>
  slowMotionActive = false;<BR>
  doublePointsActive = false;<BR>
  powerUpActiveOnBoard = false;<BR>
  powerUpEffectStart = 0;<BR>
}<BR>
<BR>
void resetSnakeToCenter() {<BR>
  snakeLength = 4;<BR>
<BR>
  for (int i = 0; i < snakeLength; i++) {<BR>
    snakeX[i] = 64 - i * 4;<BR>
    snakeY[i] = 36;<BR>
  }<BR>
<BR>
  dirX = 4;<BR>
  dirY = 0;<BR>
<BR>
  nextDirX = 4;<BR>
  nextDirY = 0;<BR>
<BR>
  directionLocked = false;<BR>
  lastMoveTime = millis();<BR>
}<BR>
<BR>
void resetGame(bool countGame) {<BR>
  score = 0;<BR>
  foodsEatenThisRun = 0;<BR>
  currentLevel = 1;<BR>
<BR>
  comboCount = 0;<BR>
  comboMultiplier = 1;<BR>
  comboTimer = 0;<BR>
<BR>
  newRecordThisRun = false;<BR>
<BR>
  eatAnimationActive = false;<BR>
  scorePopupActive = false;<BR>
  statusToastActive = false;<BR>
<BR>
  for (byte i = 0; i < PARTICLE_COUNT; i++) {<BR>
    particleLife[i] = 0;<BR>
  }<BR>
<BR>
  resetPowerUpEffects();<BR>
<BR>
  bossActive = false;<BR>
  bossEncounterStarted = false;<BR>
  bossHealth = BOSS_MAX_HEALTH;<BR>
  bossAttackState = 0;<BR>
  bossAttackY = 32;<BR>
  nextBossAttackAt = 0;<BR>
<BR>
  meteorState = 0;<BR>
  meteorCurrentY = -10;<BR>
  nextMeteorAt = millis() + 3500UL;<BR>
  meteorPauseStarted = 0;<BR>
  meteorClockPaused = false;<BR>
<BR>
  resetSnakeToCenter();<BR>
  spawnFood(true);<BR>
<BR>
  lastMoveTime = millis();<BR>
<BR>
  if (countGame) {<BR>
    if (gamesPlayed < 65535) {<BR>
      gamesPlayed++;<BR>
    }<BR>
<BR>
    saveLifetimeStatistics();<BR>
    updateAchievements();<BR>
  }<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// JOYSTICK CONTROL<BR>
//========================================================================================================================<BR>
<BR>
void updateJoystick() {<BR>
  int xVal = analogRead(joyX);<BR>
  int yVal = analogRead(joyY);<BR>
<BR>
  if (<BR>
    xVal > JOYSTICK_LOW &&<BR>
    xVal < JOYSTICK_HIGH &&<BR>
    yVal > JOYSTICK_LOW &&<BR>
    yVal < JOYSTICK_HIGH<BR>
  ) {<BR>
    directionLocked = false;<BR>
    return;<BR>
  }<BR>
<BR>
  if (directionLocked) return;<BR>
<BR>
  if (yVal < JOYSTICK_LOW) {<BR>
    if (dirY == 0) {<BR>
      nextDirX = 0;<BR>
      nextDirY = 4;<BR>
      directionLocked = true;<BR>
    }<BR>
  }<BR>
  else if (yVal > JOYSTICK_HIGH) {<BR>
    if (dirY == 0) {<BR>
      nextDirX = 0;<BR>
      nextDirY = -4;<BR>
      directionLocked = true;<BR>
    }<BR>
  }<BR>
  else if (xVal < JOYSTICK_LOW) {<BR>
    if (dirX == 0) {<BR>
      nextDirX = 4;<BR>
      nextDirY = 0;<BR>
      directionLocked = true;<BR>
    }<BR>
  }<BR>
  else if (xVal > JOYSTICK_HIGH) {<BR>
    if (dirX == 0) {<BR>
      nextDirX = -4;<BR>
      nextDirY = 0;<BR>
      directionLocked = true;<BR>
    }<BR>
  }<BR>
}<BR>
<BR>
void updateMenuSelection(<BR>
  int &selection,<BR>
  int maximum,<BR>
  bool &ready<BR>
) {<BR>
  int yVal = analogRead(joyY);<BR>
<BR>
  if (<BR>
    yVal > JOYSTICK_LOW &&<BR>
    yVal < JOYSTICK_HIGH<BR>
  ) {<BR>
    ready = true;<BR>
  }<BR>
<BR>
  if (!ready) return;<BR>
<BR>
  if (yVal < JOYSTICK_LOW) {<BR>
    selection++;<BR>
<BR>
    if (selection > maximum) {<BR>
      selection = 0;<BR>
    }<BR>
<BR>
    ready = false;<BR>
  }<BR>
  else if (yVal > JOYSTICK_HIGH) {<BR>
    selection--;<BR>
<BR>
    if (selection < 0) {<BR>
      selection = maximum;<BR>
    }<BR>
<BR>
    ready = false;<BR>
  }<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// COMBO AND FOOD SYSTEM<BR>
//========================================================================================================================<BR>
<BR>
void updateComboAfterFood() {<BR>
  if (<BR>
    comboCount > 0 &&<BR>
    millis() - comboTimer <= 4000<BR>
  ) {<BR>
    comboCount++;<BR>
  }<BR>
  else {<BR>
    comboCount = 1;<BR>
  }<BR>
<BR>
  comboTimer = millis();<BR>
<BR>
  int previousTier = comboMultiplier;<BR>
<BR>
  comboMultiplier =<BR>
    1 + ((comboCount - 1) / 2);<BR>
<BR>
  if (comboMultiplier > 5) {<BR>
    comboMultiplier = 5;<BR>
  }<BR>
<BR>
  if (comboMultiplier > previousTier) {<BR>
    char comboMessage[20];<BR>
<BR>
    snprintf(<BR>
      comboMessage,<BR>
      sizeof(comboMessage),<BR>
      "COMBO TIER %d!",<BR>
      comboMultiplier<BR>
    );<BR>
<BR>
    startStatusToast(comboMessage);<BR>
<BR>
    spawnParticleBurst(<BR>
      snakeX[0] + 2,<BR>
      snakeY[0] + 2,<BR>
      6<BR>
    );<BR>
  }<BR>
<BR>
  if (comboCount > bestCombo) {<BR>
    bestCombo = comboCount;<BR>
    saveLifetimeStatistics();<BR>
  }<BR>
<BR>
  updateDailyComboProgress();<BR>
  updateSecretChallenges();<BR>
}<BR>
<BR>
void updateComboTimeout() {<BR>
  if (<BR>
    comboCount > 0 &&<BR>
    millis() - comboTimer > 4000<BR>
  ) {<BR>
    comboCount = 0;<BR>
    comboMultiplier = 1;<BR>
  }<BR>
}<BR>
<BR>
int getFoodDropStandardChance() {<BR>
  const byte chances[5] = {<BR>
    70, 60, 50, 40, 30<BR>
  };<BR>
<BR>
  int tier = comboMultiplier;<BR>
<BR>
  if (tier < 1) tier = 1;<BR>
  if (tier > 5) tier = 5;<BR>
<BR>
  return chances[tier - 1];<BR>
}<BR>
<BR>
int getFoodDropFivePointChance() {<BR>
  const byte chances[5] = {<BR>
    20, 27, 33, 40, 45<BR>
  };<BR>
<BR>
  int tier = comboMultiplier;<BR>
<BR>
  if (tier < 1) tier = 1;<BR>
  if (tier > 5) tier = 5;<BR>
<BR>
  return chances[tier - 1];<BR>
}<BR>
<BR>
int getPowerUpDropChance() {<BR>
  int tier = comboMultiplier;<BR>
<BR>
  if (tier < 1) tier = 1;<BR>
  if (tier > 5) tier = 5;<BR>
<BR>
  return (<BR>
    BASE_POWERUP_DROP_CHANCE +<BR>
    (tier - 1) * 10<BR>
  );<BR>
}<BR>
<BR>
void spawnFood(bool chooseRandomType) {<BR>
  if (chooseRandomType) {<BR>
    int roll = random(100);<BR>
<BR>
    int standardChance =<BR>
      getFoodDropStandardChance();<BR>
<BR>
    int fivePointChance =<BR>
      getFoodDropFivePointChance();<BR>
<BR>
    if (roll < standardChance) {<BR>
      foodType = 0;<BR>
    }<BR>
    else if (<BR>
      roll <<BR>
      standardChance + fivePointChance<BR>
    ) {<BR>
      foodType = 1;<BR>
    }<BR>
    else {<BR>
      foodType = 2;<BR>
    }<BR>
  }<BR>
  else {<BR>
    foodType = 0;<BR>
  }<BR>
<BR>
  bool valid = false;<BR>
  int attempts = 0;<BR>
<BR>
  int oldX = foodX;<BR>
  int oldY = foodY;<BR>
<BR>
  while (!valid && attempts < 500) {<BR>
    attempts++;<BR>
<BR>
    int candidateX = random(8, 120);<BR>
    int candidateY = random(16, 56);<BR>
<BR>
    candidateX = (candidateX / 4) * 4;<BR>
    candidateY = (candidateY / 4) * 4;<BR>
<BR>
    valid = true;<BR>
<BR>
    for (int i = 0; i < snakeLength; i++) {<BR>
      if (<BR>
        rectanglesOverlap(<BR>
          candidateX,<BR>
          candidateY,<BR>
          FOOD_SIZE,<BR>
          FOOD_SIZE,<BR>
          snakeX[i],<BR>
          snakeY[i],<BR>
          SNAKE_SEGMENT_SIZE,<BR>
          SNAKE_SEGMENT_SIZE<BR>
        )<BR>
      ) {<BR>
        valid = false;<BR>
        break;<BR>
      }<BR>
    }<BR>
<BR>
    if (<BR>
      valid &&<BR>
      isWorldObstacleCollision(<BR>
        candidateX,<BR>
        candidateY,<BR>
        FOOD_SIZE,<BR>
        FOOD_SIZE<BR>
      )<BR>
    ) {<BR>
      valid = false;<BR>
    }<BR>
<BR>
    if (<BR>
      valid &&<BR>
      powerUpActiveOnBoard &&<BR>
      rectanglesOverlap(<BR>
        candidateX,<BR>
        candidateY,<BR>
        FOOD_SIZE,<BR>
        FOOD_SIZE,<BR>
        powerUpX,<BR>
        powerUpY,<BR>
        POWERUP_HITBOX_SIZE,<BR>
        POWERUP_HITBOX_SIZE<BR>
      )<BR>
    ) {<BR>
      valid = false;<BR>
    }<BR>
<BR>
    if (valid) {<BR>
      foodX = candidateX;<BR>
      foodY = candidateY;<BR>
    }<BR>
  }<BR>
<BR>
  if (!valid) {<BR>
    foodX = oldX;<BR>
    foodY = oldY;<BR>
  }<BR>
<BR>
  foodAnimationTimer = millis();<BR>
}<BR>
<BR>
int getFoodPoints() {<BR>
  if (foodType == 1) return 5;<BR>
  if (foodType == 2) return 10;<BR>
<BR>
  return 1;<BR>
}<BR>
<BR>
void drawFood() {<BR>
  int x = foodX;<BR>
  int y = foodY;<BR>
<BR>
  if (foodType == 0) {<BR>
    display.fillCircle(<BR>
      x + 1,<BR>
      y + 1,<BR>
      1,<BR>
      SSD1306_WHITE<BR>
    );<BR>
  }<BR>
  else if (foodType == 1) {<BR>
    display.drawPixel(x + 1, y, SSD1306_WHITE);<BR>
    display.drawPixel(x, y + 1, SSD1306_WHITE);<BR>
    display.drawPixel(x + 1, y + 1, SSD1306_WHITE);<BR>
    display.drawPixel(x + 2, y + 1, SSD1306_WHITE);<BR>
    display.drawPixel(x + 1, y + 2, SSD1306_WHITE);<BR>
  }<BR>
  else {<BR>
    display.drawPixel(x, y, SSD1306_WHITE);<BR>
    display.drawPixel(x + 2, y, SSD1306_WHITE);<BR>
    display.drawPixel(x + 1, y + 1, SSD1306_WHITE);<BR>
    display.drawPixel(x, y + 2, SSD1306_WHITE);<BR>
    display.drawPixel(x + 2, y + 2, SSD1306_WHITE);<BR>
  }<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// POWER-UP SYSTEM<BR>
//========================================================================================================================<BR>
<BR>
void spawnPowerUp() {<BR>
  if (powerUpActiveOnBoard) return;<BR>
<BR>
  bool valid = false;<BR>
  int attempts = 0;<BR>
<BR>
  while (!valid && attempts < 100) {<BR>
    attempts++;<BR>
<BR>
    powerUpX = random(2, 30) * 4;<BR>
    powerUpY = random(4, 14) * 4;<BR>
<BR>
    valid = true;<BR>
<BR>
    for (int i = 0; i < snakeLength; i++) {<BR>
      if (<BR>
        rectanglesOverlap(<BR>
          powerUpX,<BR>
          powerUpY,<BR>
          POWERUP_HITBOX_SIZE,<BR>
          POWERUP_HITBOX_SIZE,<BR>
          snakeX[i],<BR>
          snakeY[i],<BR>
          SNAKE_SEGMENT_SIZE,<BR>
          SNAKE_SEGMENT_SIZE<BR>
        )<BR>
      ) {<BR>
        valid = false;<BR>
        break;<BR>
      }<BR>
    }<BR>
<BR>
    if (<BR>
      valid &&<BR>
      isWorldObstacleCollision(<BR>
        powerUpX,<BR>
        powerUpY,<BR>
        POWERUP_HITBOX_SIZE,<BR>
        POWERUP_HITBOX_SIZE<BR>
      )<BR>
    ) {<BR>
      valid = false;<BR>
    }<BR>
<BR>
    if (<BR>
      valid &&<BR>
      rectanglesOverlap(<BR>
        powerUpX,<BR>
        powerUpY,<BR>
        POWERUP_HITBOX_SIZE,<BR>
        POWERUP_HITBOX_SIZE,<BR>
        getFoodHitboxX(),<BR>
        getFoodHitboxY(),<BR>
        getFoodHitboxWidth(),<BR>
        getFoodHitboxHeight()<BR>
      )<BR>
    ) {<BR>
      valid = false;<BR>
    }<BR>
  }<BR>
<BR>
  if (!valid) return;<BR>
<BR>
  powerUpType = (PowerUpType)random(3);<BR>
  powerUpSpawnTime = millis();<BR>
  powerUpActiveOnBoard = true;<BR>
}<BR>
<BR>
void drawPowerUp() {<BR>
  if (!powerUpActiveOnBoard) return;<BR>
<BR>
  if (<BR>
    millis() - powerUpSpawnTime ><BR>
    POWERUP_BOARD_DURATION<BR>
  ) {<BR>
    powerUpActiveOnBoard = false;<BR>
    return;<BR>
  }<BR>
<BR>
  display.drawRect(<BR>
    powerUpX,<BR>
    powerUpY,<BR>
    8,<BR>
    8,<BR>
    SSD1306_WHITE<BR>
  );<BR>
<BR>
  display.setCursor(<BR>
    powerUpX + 1,<BR>
    powerUpY + 1<BR>
  );<BR>
<BR>
  if (powerUpType == SHIELD) {<BR>
    display.print("S");<BR>
  }<BR>
  else if (powerUpType == SLOW_MOTION) {<BR>
    display.print("T");<BR>
  }<BR>
  else {<BR>
    display.print("2");<BR>
  }<BR>
}<BR>
<BR>
void collectPowerUp() {<BR>
  powerUpActiveOnBoard = false;<BR>
  powerUpEffectStart = millis();<BR>
<BR>
  if (lifetimePowerUps < 65535) {<BR>
    lifetimePowerUps++;<BR>
  }<BR>
<BR>
  if (powerUpType == SHIELD) {<BR>
    shieldActive = true;<BR>
    startStatusToast("SHIELD ACTIVATED!");<BR>
  }<BR>
  else if (powerUpType == SLOW_MOTION) {<BR>
    slowMotionActive = true;<BR>
    startStatusToast("SLOW MOTION!");<BR>
  }<BR>
  else {<BR>
    doublePointsActive = true;<BR>
    startStatusToast("DOUBLE POINTS!");<BR>
  }<BR>
<BR>
  spawnParticleBurst(<BR>
    snakeX[0] + SNAKE_SEGMENT_SIZE / 2,<BR>
    snakeY[0] + SNAKE_SEGMENT_SIZE / 2,<BR>
    10<BR>
  );<BR>
<BR>
  updateDailyPowerUpProgress();<BR>
<BR>
  saveLifetimeStatistics();<BR>
  updateAchievements();<BR>
}<BR>
<BR>
void updateTimedEffects() {<BR>
  if (<BR>
    powerUpEffectStart != 0 &&<BR>
    millis() - powerUpEffectStart ><BR>
    POWERUP_EFFECT_DURATION<BR>
  ) {<BR>
    bool hadEffect =<BR>
      shieldActive ||<BR>
      slowMotionActive ||<BR>
      doublePointsActive;<BR>
<BR>
    shieldActive = false;<BR>
    slowMotionActive = false;<BR>
    doublePointsActive = false;<BR>
<BR>
    powerUpEffectStart = 0;<BR>
<BR>
    if (hadEffect) {<BR>
      startStatusToast("POWER-UP ENDED");<BR>
    }<BR>
  }<BR>
<BR>
  if (<BR>
    powerUpActiveOnBoard &&<BR>
    millis() - powerUpSpawnTime ><BR>
    POWERUP_BOARD_DURATION<BR>
  ) {<BR>
    powerUpActiveOnBoard = false;<BR>
  }<BR>
}<BR>
<BR>
void addScore(int points) {<BR>
  long newScore = (long)score + points;<BR>
<BR>
  if (newScore > MAX_SCORE) {<BR>
    newScore = MAX_SCORE;<BR>
  }<BR>
<BR>
  score = (int)newScore;<BR>
<BR>
  updateHighScore();<BR>
  updateSecretChallenges();<BR>
}<BR>
<BR>
void processFoodScore() {<BR>
  updateComboAfterFood();<BR>
<BR>
  int points = getFoodPoints();<BR>
<BR>
  if (doublePointsActive) {<BR>
    points *= 2;<BR>
  }<BR>
<BR>
  addScore(points);<BR>
<BR>
  startScorePopup(<BR>
    eatAnimationX,<BR>
    eatAnimationY,<BR>
    points<BR>
  );<BR>
<BR>
  spawnParticleBurst(<BR>
    eatAnimationX,<BR>
    eatAnimationY,<BR>
    8<BR>
  );<BR>
<BR>
  foodsEatenThisRun++;<BR>
<BR>
  currentLevel =<BR>
    1 + foodsEatenThisRun / 5;<BR>
<BR>
  if (gameMode == ENDLESS_MODE) {<BR>
    if (currentLevel > 9999) currentLevel = 9999;<BR>
  }<BR>
  else if (currentLevel > 10) {<BR>
    currentLevel = 10;<BR>
  }<BR>
<BR>
  if (<BR>
    gameMode == WORLD_MODE &&<BR>
    currentLevel >= 5 &&<BR>
    !bossEncounterStarted<BR>
  ) {<BR>
    beginWorldBoss();<BR>
  }<BR>
<BR>
  if (lifetimeFoods < 4294967295UL) {<BR>
    lifetimeFoods++;<BR>
  }<BR>
<BR>
  updateDailyFoodProgress();<BR>
<BR>
  if (foodsEatenThisRun % 5 == 0) {<BR>
    addScore(5);<BR>
<BR>
    if (bonusRewards < 65535) {<BR>
      bonusRewards++;<BR>
    }<BR>
<BR>
    startStatusToast("LEVEL UP! +10 BONUS");<BR>
<BR>
    spawnParticleBurst(<BR>
      eatAnimationX,<BR>
      eatAnimationY,<BR>
      10<BR>
    );<BR>
  }<BR>
<BR>
  if (<BR>
    foodsEatenThisRun % 5 == 0 &&<BR>
    currentLevel > 1<BR>
  ) {<BR>
    addScore(5);<BR>
  }<BR>
<BR>
  saveLifetimeStatistics();<BR>
  updateAchievements();<BR>
<BR>
  if (<BR>
    gameMode == WORLD_MODE &&<BR>
    bossActive &&<BR>
    bossHealth > 0<BR>
  ) {<BR>
    bossHealth--;<BR>
<BR>
    char bossMessage[16];<BR>
<BR>
    snprintf(<BR>
      bossMessage,<BR>
      sizeof(bossMessage),<BR>
      "BOSS HP %u",<BR>
      bossHealth<BR>
    );<BR>
<BR>
    startStatusToast(bossMessage);<BR>
<BR>
    if (bossHealth == 0) {<BR>
      completeCurrentWorld();<BR>
    }<BR>
  }<BR>
<BR>
  updateSecretChallenges();<BR>
}<BR>
<BR>
int getMovementInterval() {<BR>
  unsigned long interval =<BR>
    baseIntervals[selectedDifficulty];<BR>
<BR>
  unsigned long reduction =<BR>
    (unsigned long)score * 3UL;<BR>
<BR>
  if (interval > reduction) {<BR>
    interval -= reduction;<BR>
  }<BR>
  else {<BR>
    interval =<BR>
      minimumIntervals[selectedDifficulty];<BR>
  }<BR>
<BR>
  if (<BR>
    interval <<BR>
    minimumIntervals[selectedDifficulty]<BR>
  ) {<BR>
    interval =<BR>
      minimumIntervals[selectedDifficulty];<BR>
  }<BR>
<BR>
  if (slowMotionActive) {<BR>
    interval = interval * 3UL / 2UL;<BR>
  }<BR>
<BR>
  return (int)interval;<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// SNAKE SKIN DRAWING<BR>
//========================================================================================================================<BR>
<BR>
void drawAnimatedDailySkinSegment(<BR>
  int x,<BR>
  int y,<BR>
  int segmentIndex,<BR>
  byte style,<BR>
  byte frame<BR>
) {<BR>
  byte pulse = (frame + segmentIndex) & 3;<BR>
<BR>
  if (style == 3) {<BR>
    display.fillRect(<BR>
      x,<BR>
      y,<BR>
      SNAKE_SEGMENT_SIZE,<BR>
      SNAKE_SEGMENT_SIZE,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    if (pulse == 0) {<BR>
      display.drawLine(x + 1, y + 1, x + 1, y + 2, SSD1306_BLACK);<BR>
      display.drawPixel(x + 2, y + 2, SSD1306_BLACK);<BR>
    }<BR>
    else if (pulse == 1) {<BR>
      display.drawLine(x + 2, y + 1, x + 2, y + 2, SSD1306_BLACK);<BR>
      display.drawPixel(x + 1, y + 1, SSD1306_BLACK);<BR>
    }<BR>
    else if (pulse == 2) {<BR>
      display.drawLine(x + 1, y + 2, x + 2, y + 2, SSD1306_BLACK);<BR>
      display.drawPixel(x + 2, y + 1, SSD1306_BLACK);<BR>
    }<BR>
    else {<BR>
      display.drawLine(x + 1, y + 1, x + 2, y + 1, SSD1306_BLACK);<BR>
      display.drawPixel(x + 1, y + 2, SSD1306_BLACK);<BR>
    }<BR>
<BR>
    if (pulse == 0) {<BR>
      display.drawPixel(x + 1, y - 2, SSD1306_WHITE);<BR>
      display.drawPixel(x + 1, y - 1, SSD1306_WHITE);<BR>
      display.drawPixel(x + 3, y - 1, SSD1306_WHITE);<BR>
    }<BR>
    else if (pulse == 1) {<BR>
      display.drawPixel(x + 2, y - 2, SSD1306_WHITE);<BR>
      display.drawPixel(x + 2, y - 1, SSD1306_WHITE);<BR>
      display.drawPixel(x, y - 1, SSD1306_WHITE);<BR>
    }<BR>
    else if (pulse == 2) {<BR>
      display.drawPixel(x, y - 2, SSD1306_WHITE);<BR>
      display.drawPixel(x, y - 1, SSD1306_WHITE);<BR>
      display.drawPixel(x + 2, y - 1, SSD1306_WHITE);<BR>
    }<BR>
    else {<BR>
      display.drawPixel(x + 3, y - 2, SSD1306_WHITE);<BR>
      display.drawPixel(x + 3, y - 1, SSD1306_WHITE);<BR>
      display.drawPixel(x + 1, y - 1, SSD1306_WHITE);<BR>
    }<BR>
  }<BR>
  else if (style == 4) {<BR>
    display.drawRect(<BR>
      x,<BR>
      y,<BR>
      SNAKE_SEGMENT_SIZE,<BR>
      SNAKE_SEGMENT_SIZE,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    if (pulse & 1) {<BR>
      display.drawLine(x + 1, y + 1, x + 2, y + 2, SSD1306_WHITE);<BR>
      display.drawLine(x + 2, y + 1, x + 1, y + 2, SSD1306_WHITE);<BR>
    }<BR>
    else {<BR>
      display.drawLine(x + 1, y + 1, x + 2, y + 1, SSD1306_WHITE);<BR>
      display.drawLine(x + 1, y + 2, x + 2, y + 2, SSD1306_WHITE);<BR>
    }<BR>
<BR>
    if (pulse == 0) {<BR>
      display.drawPixel(x + 1, y - 2, SSD1306_WHITE);<BR>
      display.drawPixel(x + 2, y - 2, SSD1306_WHITE);<BR>
    }<BR>
    else if (pulse == 1) {<BR>
      display.drawPixel(x + 5, y + 1, SSD1306_WHITE);<BR>
      display.drawPixel(x + 5, y + 2, SSD1306_WHITE);<BR>
    }<BR>
    else if (pulse == 2) {<BR>
      display.drawPixel(x + 1, y + 5, SSD1306_WHITE);<BR>
      display.drawPixel(x + 2, y + 5, SSD1306_WHITE);<BR>
    }<BR>
    else {<BR>
      display.drawPixel(x - 2, y + 1, SSD1306_WHITE);<BR>
      display.drawPixel(x - 2, y + 2, SSD1306_WHITE);<BR>
    }<BR>
  }<BR>
  else if (style == 5) {<BR>
    display.fillRect(<BR>
      x,<BR>
      y,<BR>
      SNAKE_SEGMENT_SIZE,<BR>
      SNAKE_SEGMENT_SIZE,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    if (pulse & 1) {<BR>
      display.drawPixel(x + 1, y + 1, SSD1306_BLACK);<BR>
      display.drawPixel(x + 2, y + 2, SSD1306_BLACK);<BR>
    }<BR>
    else {<BR>
      display.drawPixel(x + 2, y + 1, SSD1306_BLACK);<BR>
      display.drawPixel(x + 1, y + 2, SSD1306_BLACK);<BR>
    }<BR>
<BR>
    if (pulse == 0) {<BR>
      display.drawCircle(x + 4, y - 1, 1, SSD1306_WHITE);<BR>
    }<BR>
    else if (pulse == 2) {<BR>
      display.drawCircle(x - 1, y - 2, 1, SSD1306_WHITE);<BR>
    }<BR>
    else if (pulse == 3) {<BR>
      display.drawPixel(x + 4, y - 3, SSD1306_WHITE);<BR>
    }<BR>
  }<BR>
  else if (style == 6) {<BR>
    display.drawRoundRect(<BR>
      x,<BR>
      y,<BR>
      SNAKE_SEGMENT_SIZE,<BR>
      SNAKE_SEGMENT_SIZE,<BR>
      1,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    display.drawPixel(x + 1, y + 1, SSD1306_WHITE);<BR>
    display.drawPixel(x + 2, y + 2, SSD1306_WHITE);<BR>
<BR>
    if (pulse == 0 || pulse == 2) {<BR>
      display.drawPixel(x + 1, y - 2, SSD1306_WHITE);<BR>
      display.drawPixel(x + 2, y - 1, SSD1306_WHITE);<BR>
      display.drawPixel(x + 3, y - 2, SSD1306_WHITE);<BR>
    }<BR>
  }<BR>
  else if (style == 7) {<BR>
    display.drawRoundRect(<BR>
      x,<BR>
      y,<BR>
      SNAKE_SEGMENT_SIZE,<BR>
      SNAKE_SEGMENT_SIZE,<BR>
      1,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    if (pulse & 1) {<BR>
      display.drawPixel(x + 1, y + 1, SSD1306_WHITE);<BR>
      display.drawPixel(x + 2, y + 1, SSD1306_WHITE);<BR>
    }<BR>
    else {<BR>
      display.drawPixel(x + 1, y + 2, SSD1306_WHITE);<BR>
      display.drawPixel(x + 2, y + 2, SSD1306_WHITE);<BR>
    }<BR>
<BR>
    if (pulse == 0) display.drawPixel(x + 2, y - 2, SSD1306_WHITE);<BR>
    else if (pulse == 1) display.drawPixel(x + 4, y + 1, SSD1306_WHITE);<BR>
    else if (pulse == 2) display.drawPixel(x + 1, y + 5, SSD1306_WHITE);<BR>
    else display.drawPixel(x - 2, y + 2, SSD1306_WHITE);<BR>
  }<BR>
  else {<BR>
    display.fillRect(<BR>
      x,<BR>
      y,<BR>
      SNAKE_SEGMENT_SIZE,<BR>
      SNAKE_SEGMENT_SIZE,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    display.drawPixel(x + 1, y + 1, SSD1306_BLACK);<BR>
    display.drawPixel(x + 2, y + 2, SSD1306_BLACK);<BR>
<BR>
    if (pulse == 0) {<BR>
      display.drawPixel(x + 1, y - 2, SSD1306_WHITE);<BR>
      display.drawPixel(x + 2, y - 1, SSD1306_WHITE);<BR>
      display.drawPixel(x + 3, y - 2, SSD1306_WHITE);<BR>
    }<BR>
    else if (pulse == 2) {<BR>
      display.drawPixel(x + 5, y + 1, SSD1306_WHITE);<BR>
      display.drawPixel(x + 4, y + 2, SSD1306_WHITE);<BR>
    }<BR>
  }<BR>
}<BR>
<BR>
void drawDailySkinPreview(<BR>
  byte style,<BR>
  int x,<BR>
  int y,<BR>
  byte frame<BR>
) {<BR>
  const int cellSize = 5;<BR>
  const int cellGap = 2;<BR>
<BR>
  for (byte i = 0; i < 3; i++) {<BR>
    int sx = x + i * (cellSize + cellGap);<BR>
<BR>
    byte pulse = (frame + i) & 3;<BR>
<BR>
    if (style == 0) {<BR>
      display.fillRect(sx, y, cellSize, cellSize, SSD1306_WHITE);<BR>
    }<BR>
    else if (style == 1) {<BR>
      display.fillCircle(sx + 2, y + 2, 2, SSD1306_WHITE);<BR>
    }<BR>
    else if (style == 2) {<BR>
      display.drawRect(sx, y, cellSize, cellSize, SSD1306_WHITE);<BR>
      display.drawPixel(sx + 2, y + 2, SSD1306_WHITE);<BR>
    }<BR>
    else if (style == 3) {<BR>
      display.fillRect(sx, y, cellSize, cellSize, SSD1306_WHITE);<BR>
<BR>
      if (pulse & 1) {<BR>
        display.drawLine(sx + 1, y + 1, sx + 1, y + 3, SSD1306_BLACK);<BR>
        display.drawPixel(sx + 3, y + 2, SSD1306_BLACK);<BR>
      }<BR>
      else {<BR>
        display.drawLine(sx + 3, y + 1, sx + 3, y + 3, SSD1306_BLACK);<BR>
        display.drawPixel(sx + 1, y + 2, SSD1306_BLACK);<BR>
      }<BR>
<BR>
      if (pulse == 0) display.drawPixel(sx + 2, y - 2, SSD1306_WHITE);<BR>
      else if (pulse == 1) display.drawPixel(sx + 3, y - 2, SSD1306_WHITE);<BR>
      else if (pulse == 2) display.drawPixel(sx, y - 2, SSD1306_WHITE);<BR>
      else display.drawPixel(sx + 4, y - 2, SSD1306_WHITE);<BR>
    }<BR>
    else if (style == 4) {<BR>
      display.drawRect(sx, y, cellSize, cellSize, SSD1306_WHITE);<BR>
<BR>
      if (pulse & 1) {<BR>
        display.drawLine(sx + 1, y + 1, sx + 3, y + 3, SSD1306_WHITE);<BR>
        display.drawLine(sx + 3, y + 1, sx + 1, y + 3, SSD1306_WHITE);<BR>
      }<BR>
      else {<BR>
        display.drawLine(sx + 2, y + 1, sx + 2, y + 3, SSD1306_WHITE);<BR>
        display.drawLine(sx + 1, y + 2, sx + 3, y + 2, SSD1306_WHITE);<BR>
      }<BR>
<BR>
      if (pulse == 0) display.drawPixel(sx + 2, y - 2, SSD1306_WHITE);<BR>
      else if (pulse == 1) display.drawPixel(sx + 6, y + 2, SSD1306_WHITE);<BR>
      else if (pulse == 2) display.drawPixel(sx + 2, y + 6, SSD1306_WHITE);<BR>
      else display.drawPixel(sx - 2, y + 2, SSD1306_WHITE);<BR>
    }<BR>
    else if (style == 5) {<BR>
      display.fillRect(sx, y, cellSize, cellSize, SSD1306_WHITE);<BR>
<BR>
      if (pulse & 1) {<BR>
        display.drawPixel(sx + 1, y + 1, SSD1306_BLACK);<BR>
        display.drawPixel(sx + 3, y + 3, SSD1306_BLACK);<BR>
      }<BR>
      else {<BR>
        display.drawPixel(sx + 3, y + 1, SSD1306_BLACK);<BR>
        display.drawPixel(sx + 1, y + 3, SSD1306_BLACK);<BR>
      }<BR>
<BR>
      if (pulse == 0) display.drawCircle(sx + 2, y - 1, 1, SSD1306_WHITE);<BR>
      if (pulse == 2) display.drawCircle(sx + 6, y + 2, 1, SSD1306_WHITE);<BR>
    }<BR>
    else if (style == 6) {<BR>
      display.drawRect(sx, y, cellSize, cellSize, SSD1306_WHITE);<BR>
      display.drawPixel(sx + 2, y + 2, SSD1306_WHITE);<BR>
<BR>
      if (pulse & 1) {<BR>
        display.drawPixel(sx + 1, y - 2, SSD1306_WHITE);<BR>
        display.drawPixel(sx + 2, y - 1, SSD1306_WHITE);<BR>
        display.drawPixel(sx + 3, y - 2, SSD1306_WHITE);<BR>
      }<BR>
      else {<BR>
        display.drawPixel(sx + 2, y - 2, SSD1306_WHITE);<BR>
        display.drawPixel(sx + 1, y - 1, SSD1306_WHITE);<BR>
        display.drawPixel(sx + 3, y - 1, SSD1306_WHITE);<BR>
      }<BR>
    }<BR>
    else if (style == 7) {<BR>
      display.drawRoundRect(sx, y, cellSize, cellSize, 1, SSD1306_WHITE);<BR>
<BR>
      if (pulse & 1) {<BR>
        display.drawFastVLine(sx + 2, y + 1, 3, SSD1306_WHITE);<BR>
      }<BR>
      else {<BR>
        display.drawFastHLine(sx + 1, y + 2, 3, SSD1306_WHITE);<BR>
      }<BR>
<BR>
      if (pulse == 0) display.drawPixel(sx + 2, y - 2, SSD1306_WHITE);<BR>
      if (pulse == 2) display.drawPixel(sx + 2, y + 6, SSD1306_WHITE);<BR>
    }<BR>
    else {<BR>
      display.fillRect(sx, y, cellSize, cellSize, SSD1306_WHITE);<BR>
      display.drawPixel(sx + 1, y + 1, SSD1306_BLACK);<BR>
      display.drawPixel(sx + 3, y + 3, SSD1306_BLACK);<BR>
<BR>
      if (pulse == 0) {<BR>
        display.drawPixel(sx + 2, y - 2, SSD1306_WHITE);<BR>
        display.drawPixel(sx + 1, y - 1, SSD1306_WHITE);<BR>
        display.drawPixel(sx + 3, y - 1, SSD1306_WHITE);<BR>
      }<BR>
      else if (pulse == 2) {<BR>
        display.drawPixel(sx + 2, y + 6, SSD1306_WHITE);<BR>
      }<BR>
    }<BR>
  }<BR>
}<BR>
<BR>
void drawSnake() {<BR>
  byte skinFrame = (byte)((millis() / 110UL) & 3);<BR>
<BR>
  for (int i = 1; i < snakeLength; i++) {<BR>
    int x = snakeX[i];<BR>
    int y = snakeY[i];<BR>
<BR>
    if (selectedSnakeStyle <= 2) {<BR>
      if (selectedSnakeStyle == 0) {<BR>
        display.fillRect(<BR>
          x, y,<BR>
          SNAKE_SEGMENT_SIZE,<BR>
          SNAKE_SEGMENT_SIZE,<BR>
          SSD1306_WHITE<BR>
        );<BR>
      }<BR>
      else if (selectedSnakeStyle == 1) {<BR>
        display.fillCircle(x + 2, y + 2, 1, SSD1306_WHITE);<BR>
      }<BR>
      else {<BR>
        display.drawRect(<BR>
          x, y,<BR>
          SNAKE_SEGMENT_SIZE,<BR>
          SNAKE_SEGMENT_SIZE,<BR>
          SSD1306_WHITE<BR>
        );<BR>
      }<BR>
    }<BR>
    else {<BR>
      drawAnimatedDailySkinSegment(<BR>
        x, y, i,<BR>
        (byte)selectedSnakeStyle,<BR>
        skinFrame<BR>
      );<BR>
    }<BR>
  }<BR>
<BR>
  int headX = snakeX[0];<BR>
  int headY = snakeY[0];<BR>
<BR>
  if (selectedSnakeStyle <= 2) {<BR>
    if (selectedSnakeStyle == 2) {<BR>
      display.drawRect(<BR>
        headX,<BR>
        headY,<BR>
        SNAKE_SEGMENT_SIZE,<BR>
        SNAKE_SEGMENT_SIZE,<BR>
        SSD1306_WHITE<BR>
      );<BR>
    }<BR>
    else {<BR>
      display.fillRect(<BR>
        headX,<BR>
        headY,<BR>
        SNAKE_SEGMENT_SIZE,<BR>
        SNAKE_SEGMENT_SIZE,<BR>
        SSD1306_WHITE<BR>
      );<BR>
    }<BR>
  }<BR>
  else {<BR>
    drawAnimatedDailySkinSegment(<BR>
      headX,<BR>
      headY,<BR>
      0,<BR>
      (byte)selectedSnakeStyle,<BR>
      skinFrame<BR>
    );<BR>
  }<BR>
<BR>
  if (selectedSnakeStyle == 3) {<BR>
    if (skinFrame == 0 || skinFrame == 2) {<BR>
      display.drawPixel(headX + 1, headY - 1, SSD1306_WHITE);<BR>
      display.drawPixel(headX + 2, headY - 2, SSD1306_WHITE);<BR>
    }<BR>
  }<BR>
  else if (selectedSnakeStyle == 4) {<BR>
    if (skinFrame == 0 || skinFrame == 3) {<BR>
      display.drawPixel(headX + 1, headY - 2, SSD1306_WHITE);<BR>
      display.drawPixel(headX + 2, headY - 1, SSD1306_WHITE);<BR>
    }<BR>
  }<BR>
  else if (selectedSnakeStyle == 5) {<BR>
    if (skinFrame == 1 || skinFrame == 3) {<BR>
      display.drawCircle(headX + 4, headY - 1, 1, SSD1306_WHITE);<BR>
    }<BR>
  }<BR>
<BR>
  if (<BR>
    equippedAccessory > 0 &&<BR>
    isAccessoryUnlocked(equippedAccessory)<BR>
  ) {<BR>
    drawAccessory(<BR>
      equippedAccessory,<BR>
      headX,<BR>
      headY,<BR>
      SSD1306_WHITE<BR>
    );<BR>
  }<BR>
<BR>
  drawPowerUpAura();<BR>
<BR>
  uint16_t eyeColor =<BR>
    (selectedSnakeStyle == 2)<BR>
    ? SSD1306_WHITE<BR>
    : SSD1306_BLACK;<BR>
<BR>
  if (dirX > 0) {<BR>
    display.drawPixel(headX + 2, headY + 1, eyeColor);<BR>
    display.drawPixel(headX + 2, headY + 2, eyeColor);<BR>
  }<BR>
  else if (dirX < 0) {<BR>
    display.drawPixel(headX + 1, headY + 1, eyeColor);<BR>
    display.drawPixel(headX + 1, headY + 2, eyeColor);<BR>
  }<BR>
  else if (dirY > 0) {<BR>
    display.drawPixel(headX + 1, headY + 2, eyeColor);<BR>
    display.drawPixel(headX + 2, headY + 2, eyeColor);<BR>
  }<BR>
  else if (dirY < 0) {<BR>
    display.drawPixel(headX + 1, headY + 1, eyeColor);<BR>
    display.drawPixel(headX + 2, headY + 1, eyeColor);<BR>
  }<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// PARTICLE EFFECTS<BR>
//========================================================================================================================<BR>
<BR>
void spawnParticleBurst(<BR>
  int x,<BR>
  int y,<BR>
  byte count<BR>
) {<BR>
  if (count > PARTICLE_COUNT) {<BR>
    count = PARTICLE_COUNT;<BR>
  }<BR>
<BR>
  for (byte n = 0; n < count; n++) {<BR>
    byte slot = 255;<BR>
<BR>
    for (byte i = 0; i < PARTICLE_COUNT; i++) {<BR>
      if (particleLife[i] == 0) {<BR>
        slot = i;<BR>
        break;<BR>
      }<BR>
    }<BR>
<BR>
    if (slot == 255) {<BR>
      slot = (byte)random(PARTICLE_COUNT);<BR>
    }<BR>
<BR>
    particleX[slot] = x;<BR>
    particleY[slot] = y;<BR>
<BR>
    particleVX[slot] = random(-2, 3);<BR>
    particleVY[slot] = random(-2, 3);<BR>
<BR>
    if (<BR>
      particleVX[slot] == 0 &&<BR>
      particleVY[slot] == 0<BR>
    ) {<BR>
      particleVY[slot] = -1;<BR>
    }<BR>
<BR>
    particleLife[slot] = (byte)random(4, 8);<BR>
  }<BR>
}<BR>
<BR>
void updateParticles() {<BR>
  unsigned long now = millis();<BR>
<BR>
  if (now - particleUpdateTimer < 38) {<BR>
    return;<BR>
  }<BR>
<BR>
  particleUpdateTimer = now;<BR>
<BR>
  for (byte i = 0; i < PARTICLE_COUNT; i++) {<BR>
    if (particleLife[i] == 0) continue;<BR>
<BR>
    particleX[i] += particleVX[i];<BR>
    particleY[i] += particleVY[i];<BR>
<BR>
    if (particleVY[i] < 2) {<BR>
      particleVY[i]++;<BR>
    }<BR>
<BR>
    particleLife[i]--;<BR>
<BR>
    if (<BR>
      particleX[i] < 1 ||<BR>
      particleX[i] >= SCREEN_WIDTH - 1 ||<BR>
      particleY[i] < 11 ||<BR>
      particleY[i] >= SCREEN_HEIGHT - 1<BR>
    ) {<BR>
      particleLife[i] = 0;<BR>
    }<BR>
  }<BR>
}<BR>
<BR>
void drawParticles() {<BR>
  for (byte i = 0; i < PARTICLE_COUNT; i++) {<BR>
    if (particleLife[i] == 0) continue;<BR>
<BR>
    display.drawPixel(<BR>
      particleX[i],<BR>
      particleY[i],<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    if (particleLife[i] >= 5) {<BR>
      display.drawPixel(<BR>
        particleX[i] + 1,<BR>
        particleY[i],<BR>
        SSD1306_WHITE<BR>
      );<BR>
    }<BR>
  }<BR>
}<BR>
<BR>
void startScorePopup(<BR>
  int x,<BR>
  int y,<BR>
  int points<BR>
) {<BR>
  snprintf(<BR>
    scorePopupText,<BR>
    sizeof(scorePopupText),<BR>
    "+%d",<BR>
    points<BR>
  );<BR>
<BR>
  scorePopupX = x - 5;<BR>
  scorePopupY = y - 5;<BR>
<BR>
  if (scorePopupX < 2) scorePopupX = 2;<BR>
  if (scorePopupX > 108) scorePopupX = 108;<BR>
<BR>
  if (scorePopupY < 13) scorePopupY = 13;<BR>
  if (scorePopupY > 54) scorePopupY = 54;<BR>
<BR>
  scorePopupStart = millis();<BR>
  scorePopupActive = true;<BR>
}<BR>
<BR>
void startStatusToast(const char *message) {<BR>
  snprintf(<BR>
    statusToastText,<BR>
    sizeof(statusToastText),<BR>
    "%s",<BR>
    message<BR>
  );<BR>
<BR>
  statusToastStart = millis();<BR>
  statusToastActive = true;<BR>
}<BR>
<BR>
void drawFloatingMessages() {<BR>
  unsigned long now = millis();<BR>
<BR>
  if (scorePopupActive) {<BR>
    unsigned long age = now - scorePopupStart;<BR>
<BR>
    if (age > 650) {<BR>
      scorePopupActive = false;<BR>
    }<BR>
    else {<BR>
      int rise = age / 110;<BR>
<BR>
      display.setTextColor(SSD1306_WHITE);<BR>
      display.setCursor(scorePopupX, scorePopupY - rise);<BR>
      display.print(scorePopupText);<BR>
    }<BR>
  }<BR>
<BR>
  if (statusToastActive) {<BR>
    unsigned long age = now - statusToastStart;<BR>
<BR>
    if (age > 900) {<BR>
      statusToastActive = false;<BR>
    }<BR>
    else {<BR>
      int16_t x1, y1;<BR>
      uint16_t w, h;<BR>
<BR>
      display.getTextBounds(<BR>
        statusToastText,<BR>
        0,<BR>
        0,<BR>
        &x1,<BR>
        &y1,<BR>
        &w,<BR>
        &h<BR>
      );<BR>
<BR>
      int boxWidth = (int)w + 10;<BR>
<BR>
      if (boxWidth > 118) {<BR>
        boxWidth = 118;<BR>
      }<BR>
<BR>
      int boxX = (SCREEN_WIDTH - boxWidth) / 2;<BR>
<BR>
      display.fillRect(boxX, 12, boxWidth, 11, SSD1306_BLACK);<BR>
      display.drawRect(boxX, 12, boxWidth, 11, SSD1306_WHITE);<BR>
<BR>
      display.setCursor(boxX + 5, 14);<BR>
      display.print(statusToastText);<BR>
    }<BR>
  }<BR>
}<BR>
<BR>
void drawPowerUpAura() {<BR>
  if (!shieldActive) return;<BR>
<BR>
  int cx = snakeX[0] + SNAKE_SEGMENT_SIZE / 2;<BR>
  int cy = snakeY[0] + SNAKE_SEGMENT_SIZE / 2;<BR>
<BR>
  byte pulse = (byte)((millis() / 100UL) & 1);<BR>
<BR>
  display.drawCircle(<BR>
    cx,<BR>
    cy,<BR>
    pulse ? 4 : 5,<BR>
    SSD1306_WHITE<BR>
  );<BR>
<BR>
  if (pulse) {<BR>
    display.drawPixel(cx, cy - 6, SSD1306_WHITE);<BR>
    display.drawPixel(cx, cy + 6, SSD1306_WHITE);<BR>
    display.drawPixel(cx - 6, cy, SSD1306_WHITE);<BR>
    display.drawPixel(cx + 6, cy, SSD1306_WHITE);<BR>
  }<BR>
}<BR>
<BR>
void drawGameHud() {<BR>
  display.fillRect(<BR>
    0,<BR>
    0,<BR>
    SCREEN_WIDTH,<BR>
    10,<BR>
    SSD1306_BLACK<BR>
  );<BR>
<BR>
  display.setTextSize(1);<BR>
  display.setTextColor(SSD1306_WHITE);<BR>
<BR>
  display.setCursor(1, 1);<BR>
  display.print("S");<BR>
  display.print(score);<BR>
<BR>
  display.setCursor(43, 1);<BR>
  display.print("L");<BR>
  display.print(currentLevel);<BR>
<BR>
  display.setCursor(72, 1);<BR>
  display.print("C");<BR>
  display.print(comboMultiplier);<BR>
<BR>
  display.setCursor(96, 1);<BR>
<BR>
  if (practiceMode) {<BR>
    display.print("P");<BR>
  }<BR>
  else if (gameMode == WORLD_MODE) {<BR>
    display.print("W");<BR>
  }<BR>
  else if (gameMode == ENDLESS_MODE) {<BR>
    display.print("\x7E");<BR>
  }<BR>
  else if (selectedDifficulty == 0) {<BR>
    display.print("E");<BR>
  }<BR>
  else if (selectedDifficulty == 1) {<BR>
    display.print("N");<BR>
  }<BR>
  else if (selectedDifficulty == 2) {<BR>
    display.print("H");<BR>
  }<BR>
  else {<BR>
    display.print("X");<BR>
  }<BR>
<BR>
  display.setCursor(116, 1);<BR>
<BR>
  if (shieldActive) {<BR>
    display.print("S");<BR>
  }<BR>
  else if (slowMotionActive) {<BR>
    display.print("T");<BR>
  }<BR>
  else if (doublePointsActive) {<BR>
    display.print("2");<BR>
  }<BR>
  else {<BR>
    display.print("-");<BR>
  }<BR>
<BR>
  display.drawRect(1, 8, 60, 2, SSD1306_WHITE);<BR>
<BR>
  if (comboCount > 0) {<BR>
    unsigned long elapsed = millis() - comboTimer;<BR>
<BR>
    if (elapsed < 4000UL) {<BR>
      int w = (int)((4000UL - elapsed) * 56UL / 4000UL);<BR>
<BR>
      if (w > 0) {<BR>
        display.fillRect(3, 9, w, 1, SSD1306_WHITE);<BR>
      }<BR>
    }<BR>
  }<BR>
<BR>
  display.drawRect(67, 8, 60, 2, SSD1306_WHITE);<BR>
<BR>
  int foodsIntoLevel = foodsEatenThisRun % 5;<BR>
<BR>
  int levelWidth =<BR>
    currentLevel >= 10<BR>
    ? 56<BR>
    : (foodsIntoLevel * 56 / 5);<BR>
<BR>
  if (levelWidth > 0) {<BR>
    display.fillRect(69, 9, levelWidth, 1, SSD1306_WHITE);<BR>
  }<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// ANIMATIONS<BR>
//========================================================================================================================<BR>
<BR>
void drawEatAnimation() {<BR>
  if (!eatAnimationActive) return;<BR>
<BR>
  unsigned long elapsed =<BR>
    millis() - eatAnimationStart;<BR>
<BR>
  if (elapsed > 250) {<BR>
    eatAnimationActive = false;<BR>
    return;<BR>
  }<BR>
<BR>
  int radius = 2 + elapsed / 60;<BR>
<BR>
  display.drawCircle(<BR>
    eatAnimationX,<BR>
    eatAnimationY,<BR>
    radius,<BR>
    SSD1306_WHITE<BR>
  );<BR>
}<BR>
<BR>
void drawVictoryFireworks() {<BR>
  unsigned long now = millis();<BR>
<BR>
  if (now - fireworksTimer >= 90) {<BR>
    fireworksTimer = now;<BR>
    resultAnimationFrame = (resultAnimationFrame + 1) % 8;<BR>
  }<BR>
<BR>
  byte phase = resultAnimationFrame;<BR>
  int radius = 3 + (phase % 4) * 2;<BR>
<BR>
  const int dx[8] = {<BR>
    1, 1, 0, -1, -1, -1, 0, 1<BR>
  };<BR>
<BR>
  const int dy[8] = {<BR>
    0, 1, 1, 1, 0, -1, -1, -1<BR>
  };<BR>
<BR>
  const int cx[2] = {<BR>
    18, 110<BR>
  };<BR>
<BR>
  for (byte burst = 0; burst < 2; burst++) {<BR>
    display.drawCircle(cx[burst], 28, radius, SSD1306_WHITE);<BR>
<BR>
    for (byte ray = 0; ray < 8; ray++) {<BR>
      display.drawLine(<BR>
        cx[burst] + dx[ray] * (radius + 1),<BR>
        28 + dy[ray] * (radius + 1),<BR>
        cx[burst] + dx[ray] * (radius + 4),<BR>
        28 + dy[ray] * (radius + 4),<BR>
        SSD1306_WHITE<BR>
      );<BR>
    }<BR>
  }<BR>
<BR>
  if (phase & 1) {<BR>
    display.drawPixel(42, 20, SSD1306_WHITE);<BR>
    display.drawPixel(84, 37, SSD1306_WHITE);<BR>
    display.drawPixel(64, 17, SSD1306_WHITE);<BR>
  }<BR>
  else {<BR>
    display.drawPixel(45, 38, SSD1306_WHITE);<BR>
    display.drawPixel(82, 19, SSD1306_WHITE);<BR>
    display.drawPixel(64, 42, SSD1306_WHITE);<BR>
  }<BR>
}<BR>
<BR>
void drawGameOverAnimation() {<BR>
  unsigned long now = millis();<BR>
<BR>
  if (now - resultAnimationTimer >= 100) {<BR>
    resultAnimationTimer = now;<BR>
    resultAnimationFrame = (resultAnimationFrame + 1) % 8;<BR>
  }<BR>
<BR>
  int cx = 64;<BR>
  int cy = 26;<BR>
<BR>
  int radius = 2 + (resultAnimationFrame % 4) * 2;<BR>
<BR>
  const int dx[8] = {<BR>
    1, 1, 0, -1, -1, -1, 0, 1<BR>
  };<BR>
<BR>
  const int dy[8] = {<BR>
    0, 1, 1, 1, 0, -1, -1, -1<BR>
  };<BR>
<BR>
  display.drawCircle(cx, cy, radius, SSD1306_WHITE);<BR>
<BR>
  for (byte ray = 0; ray < 8; ray++) {<BR>
    display.drawLine(<BR>
      cx + dx[ray] * (radius + 1),<BR>
      cy + dy[ray] * (radius + 1),<BR>
      cx + dx[ray] * (radius + 4),<BR>
      cy + dy[ray] * (radius + 4),<BR>
      SSD1306_WHITE<BR>
    );<BR>
  }<BR>
<BR>
  if (resultAnimationFrame & 1) {<BR>
    display.drawPixel(40, 27, SSD1306_WHITE);<BR>
    display.drawPixel(88, 27, SSD1306_WHITE);<BR>
    display.drawPixel(64, 12, SSD1306_WHITE);<BR>
  }<BR>
}<BR>
<BR>
void playCrashAnimation() {<BR>
  for (int i = 0; i < 4; i++) {<BR>
    display.clearDisplay();<BR>
<BR>
    display.setTextSize(2);<BR>
    display.setTextColor(SSD1306_WHITE);<BR>
<BR>
    drawCenteredText("CRASH!", 22);<BR>
<BR>
    display.display();<BR>
    delay(100);<BR>
<BR>
    display.clearDisplay();<BR>
    display.display();<BR>
<BR>
    delay(70);<BR>
  }<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// PAUSE MENU<BR>
//========================================================================================================================<BR>
<BR>
void drawPauseMenu(<BR>
  bool inGame,<BR>
  bool currentButtonState<BR>
) {<BR>
  drawArcadeFrame("PAUSED", "GAME HALTED");<BR>
<BR>
  display.drawRoundRect(<BR>
    10, 19,<BR>
    108, 11,<BR>
    3,<BR>
    SSD1306_WHITE<BR>
  );<BR>
<BR>
  if (inGame) {<BR>
    char info[24];<BR>
<BR>
    snprintf(<BR>
      info,<BR>
      sizeof(info),<BR>
      "SCORE %d   LEVEL %d",<BR>
      score,<BR>
      currentLevel<BR>
    );<BR>
<BR>
    drawCenteredText(info, 21);<BR>
  }<BR>
  else {<BR>
    drawCenteredText("TUTORIAL SESSION", 21);<BR>
  }<BR>
<BR>
  const char *normal[3] = {<BR>
    "RESUME",<BR>
    "QUIT",<BR>
    "PRACTICE"<BR>
  };<BR>
<BR>
  const char *practice[2] = {<BR>
    "RESUME",<BR>
    "EXIT PRACTICE"<BR>
  };<BR>
<BR>
  const char *tutorial[2] = {<BR>
    "RESUME",<BR>
    "QUIT"<BR>
  };<BR>
<BR>
  bool inTutorial = (returnState == TUTORIAL);<BR>
<BR>
  int count =<BR>
    (inTutorial || (inGame && practiceMode))<BR>
    ? 2<BR>
    : 3;<BR>
<BR>
  for (int i = 0; i < count; i++) {<BR>
    int y =<BR>
      count == 3<BR>
      ? 33 + i * 9<BR>
      : 36 + i * 12;<BR>
<BR>
    const char *label =<BR>
      inTutorial<BR>
      ? tutorial[i]<BR>
      : ((inGame && practiceMode) ? practice[i] : normal[i]);<BR>
<BR>
    drawArcadeButton(<BR>
      17,<BR>
      y,<BR>
      94,<BR>
      8,<BR>
      label,<BR>
      pauseSelection == i,<BR>
      currentButtonState<BR>
    );<BR>
  }<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// SETTINGS MENU<BR>
//========================================================================================================================<BR>
<BR>
void drawSettingsMenu(bool currentButtonState) {<BR>
  char page[8];<BR>
<BR>
  snprintf(<BR>
    page,<BR>
    sizeof(page),<BR>
    "%u/5",<BR>
    settingsPage + 1<BR>
  );<BR>
<BR>
  drawArcadeFrame("SETTINGS", page);<BR>
<BR>
  const char *labels0[3] = {<BR>
    "DIFFICULTY",<BR>
    "WORLDS",<BR>
    "DAILY TASKS"<BR>
  };<BR>
<BR>
  const char *labels1[3] = {<BR>
    "ACHIEVEMENTS",<BR>
    "STATISTICS",<BR>
    "SECRET QUESTS"<BR>
  };<BR>
<BR>
  const char *labels2[2] = {<BR>
    "SNAKE GARAGE",<BR>
    "RETURN TO MENU"<BR>
  };<BR>
<BR>
  const char *labels3[2] = {<BR>
    "MEDAL COLLECTION",<BR>
    "RETURN TO MENU"<BR>
  };<BR>
<BR>
  const char *labels4[3] = {<BR>
    "ACCOUNT",<BR>
    "DEVELOPER SETTINGS",<BR>
    "RETURN TO MENU"<BR>
  };<BR>
<BR>
  const char **labels =<BR>
    settingsPage == 0<BR>
    ? labels0<BR>
    : (<BR>
      settingsPage == 1<BR>
      ? labels1<BR>
      : (<BR>
        settingsPage == 2<BR>
        ? labels2<BR>
        : (<BR>
          settingsPage == 3<BR>
          ? labels3<BR>
          : labels4<BR>
        )<BR>
      )<BR>
    );<BR>
<BR>
  int count =<BR>
    (<BR>
      settingsPage == 0 ||<BR>
      settingsPage == 1 ||<BR>
      settingsPage == 4<BR>
    )<BR>
    ? 3<BR>
    : 2;<BR>
<BR>
  for (int i = 0; i < count; i++) {<BR>
    int y =<BR>
      count == 3<BR>
      ? 19 + i * 13<BR>
      : 23 + i * 18;<BR>
<BR>
    int height =<BR>
      count == 3<BR>
      ? 11<BR>
      : 14;<BR>
<BR>
    drawArcadeButton(<BR>
      10,<BR>
      y,<BR>
      108,<BR>
      height,<BR>
      labels[i],<BR>
      settingsSelection == i,<BR>
      currentButtonState<BR>
    );<BR>
  }<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
void drawModeSelectMenu(bool currentButtonState) {<BR>
  drawArcadeFrame("PLAY MODE", "");<BR>
<BR>
  const char *labels[4] = {<BR>
    "NORMAL GAME",<BR>
    "WORLD MODE",<BR>
    "ENDLESS",<BR>
    "BACK"<BR>
  };<BR>
<BR>
  for (byte i = 0; i < 4; i++) {<BR>
    int y = 17 + i * 10;<BR>
<BR>
    drawArcadeButton(<BR>
      13,<BR>
      y,<BR>
      102,<BR>
      9,<BR>
      labels[i],<BR>
      modeSelection == i,<BR>
      currentButtonState<BR>
    );<BR>
  }<BR>
<BR>
  display.setCursor(10, 58);<BR>
<BR>
  if (modeSelection == 0) {<BR>
    display.print("NORMAL BEST ");<BR>
    display.print((unsigned int)getDifficultyBestScore((byte)selectedDifficulty));<BR>
  }<BR>
  else if (modeSelection == 1) {<BR>
    display.print("EXPLORE WORLDS");<BR>
  }<BR>
  else if (modeSelection == 2) {<BR>
    display.print("ENDLESS BEST ");<BR>
    display.print((unsigned int)getEndlessBestScore((byte)selectedDifficulty));<BR>
  }<BR>
  else {<BR>
    display.print("BACK TO MAIN MENU");<BR>
  }<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
void drawSecretChallengesScreen(bool currentButtonState) {<BR>
  (void)currentButtonState;<BR>
<BR>
  const char *titles[3] = {<BR>
    "COMBO LEGEND",<BR>
    "BOSS SLAYER",<BR>
    "ENDLESS SURVIVOR"<BR>
  };<BR>
<BR>
  const char *hints[3] = {<BR>
    "10-FOOD COMBO",<BR>
    "BEAT A WORLD BOSS",<BR>
    "150 IN ENDLESS"<BR>
  };<BR>
<BR>
  if (secretPage > 2) secretPage = 2;<BR>
<BR>
  char pageText[8];<BR>
<BR>
  snprintf(<BR>
    pageText,<BR>
    sizeof(pageText),<BR>
    "%u/3",<BR>
    secretPage + 1<BR>
  );<BR>
<BR>
  drawArcadeFrame("SECRET QUEST", pageText);<BR>
<BR>
  bool complete =<BR>
    (secretChallengeFlags & (1U << secretPage)) != 0;<BR>
<BR>
  display.drawRoundRect(7, 19, 114, 35, 4, SSD1306_WHITE);<BR>
<BR>
  drawCenteredTextInBox(<BR>
    titles[secretPage],<BR>
    23,<BR>
    11,<BR>
    106<BR>
  );<BR>
<BR>
  display.drawFastHLine(14, 33, 100, SSD1306_WHITE);<BR>
<BR>
  drawCenteredTextInBox(<BR>
    hints[secretPage],<BR>
    37,<BR>
    11,<BR>
    106<BR>
  );<BR>
<BR>
  drawCenteredTextInBox(<BR>
    complete ? "SECRET FOUND!" : "STILL LOCKED",<BR>
    46,<BR>
    11,<BR>
    106<BR>
  );<BR>
<BR>
  display.setCursor(10, 57);<BR>
  display.print("L/R: CHANGE QUEST");<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
void drawWorldMenu(bool currentButtonState) {<BR>
  char page[8];<BR>
<BR>
  snprintf(<BR>
    page,<BR>
    sizeof(page),<BR>
    "%u/4",<BR>
    worldPage + 1<BR>
  );<BR>
<BR>
  drawArcadeFrame("WORLD SELECT", page);<BR>
<BR>
  bool unlocked = isWorldUnlocked(worldPage);<BR>
<BR>
  bool cleared =<BR>
    (worldCompletionFlags & (1U << worldPage)) != 0;<BR>
<BR>
  if (<BR>
    worldSelection == 0 &&<BR>
    currentButtonState == HIGH<BR>
  ) {<BR>
    display.fillRoundRect(6, 19, 116, 29, 3, SSD1306_WHITE);<BR>
    display.setTextColor(SSD1306_BLACK);<BR>
  }<BR>
  else {<BR>
    display.drawRoundRect(6, 19, 116, 29, 3, SSD1306_WHITE);<BR>
    display.setTextColor(SSD1306_WHITE);<BR>
  }<BR>
<BR>
  drawWorldIllustration(worldPage, 11, 21);<BR>
<BR>
  display.setCursor(51, 24);<BR>
  display.print(worldNames[worldPage]);<BR>
<BR>
  display.setCursor(51, 34);<BR>
<BR>
  if (!unlocked) {<BR>
    display.print("LOCKED ZONE");<BR>
  }<BR>
  else if (cleared) {<BR>
    display.print("BOSS DEFEATED");<BR>
  }<BR>
  else {<BR>
    display.print("BOSS WAITING");<BR>
  }<BR>
<BR>
  display.setCursor(51, 41);<BR>
<BR>
  display.print(<BR>
    unlocked<BR>
    ? (cleared ? "REPLAY" : "PLAY WORLD")<BR>
    : getWorldUnlockRequirement(worldPage)<BR>
  );<BR>
<BR>
  display.setTextColor(SSD1306_WHITE);<BR>
<BR>
  display.setCursor(10, 49);<BR>
  display.print("WORLDS ");<BR>
<BR>
  byte completed = 0;<BR>
<BR>
  for (byte i = 0; i < WORLD_COUNT; i++) {<BR>
    if (worldCompletionFlags & (1U << i)) {<BR>
      completed++;<BR>
    }<BR>
  }<BR>
<BR>
  display.print(completed);<BR>
  display.print("/4 CLEARED");<BR>
<BR>
  drawArcadeButton(5, 54, 36, 8, "PREV", worldSelection == 1, currentButtonState);<BR>
  drawArcadeButton(46, 54, 36, 8, "NEXT", worldSelection == 2, currentButtonState);<BR>
  drawArcadeButton(87, 54, 36, 8, "BACK", worldSelection == 3, currentButtonState);<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
void drawDifficultyMenu(bool currentButtonState) {<BR>
  drawArcadeFrame("DIFFICULTY", "CHOOSE MODE");<BR>
<BR>
  for (int i = 0; i < 4; i++) {<BR>
    int y = 18 + i * 9;<BR>
<BR>
    char label[18];<BR>
<BR>
    snprintf(<BR>
      label,<BR>
      sizeof(label),<BR>
      "%s",<BR>
      difficultyNames[i]<BR>
    );<BR>
<BR>
    drawArcadeButton(<BR>
      12,<BR>
      y,<BR>
      104,<BR>
      8,<BR>
      label,<BR>
      difficultySelection == i,<BR>
      currentButtonState<BR>
    );<BR>
  }<BR>
<BR>
  display.setCursor(10, 57);<BR>
  display.print("BEST: ");<BR>
  display.print((unsigned int)getDifficultyBestScore((byte)difficultySelection));<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
void drawAchievementsScreen(<BR>
  bool currentButtonState,<BR>
  byte page<BR>
) {<BR>
  (void)currentButtonState;<BR>
<BR>
  if (page >= TOTAL_ACHIEVEMENTS) {<BR>
    page = TOTAL_ACHIEVEMENTS - 1;<BR>
  }<BR>
<BR>
  const char *descriptions[TOTAL_ACHIEVEMENTS] = {<BR>
    "Eat your first food",<BR>
    "Eat 50 foods",<BR>
    "Reach 50 points",<BR>
    "Reach 100 points",<BR>
    "Collect 5 powerups",<BR>
    "Make a 5-food combo",<BR>
    "Reach level 10",<BR>
    "Play 25 games",<BR>
    "Beat all 4 difficulties"<BR>
  };<BR>
<BR>
  char pageText[8];<BR>
<BR>
  snprintf(<BR>
    pageText,<BR>
    sizeof(pageText),<BR>
    "%u/9",<BR>
    page + 1<BR>
  );<BR>
<BR>
  drawArcadeFrame("ACHIEVEMENT", pageText);<BR>
<BR>
  bool unlocked = isAchievementUnlocked(page);<BR>
<BR>
  unsigned long progress = 0;<BR>
  unsigned long target = 1;<BR>
<BR>
  switch (page) {<BR>
    case 0:<BR>
      progress = lifetimeFoods;<BR>
      target = 1;<BR>
      break;<BR>
<BR>
    case 1:<BR>
      progress = lifetimeFoods;<BR>
      target = 50;<BR>
      break;<BR>
<BR>
    case 2:<BR>
      progress = score;<BR>
      target = 50;<BR>
      break;<BR>
<BR>
    case 3:<BR>
      progress = score;<BR>
      target = 100;<BR>
      break;<BR>
<BR>
    case 4:<BR>
      progress = lifetimePowerUps;<BR>
      target = 5;<BR>
      break;<BR>
<BR>
    case 5:<BR>
      progress = comboCount;<BR>
      target = 5;<BR>
      break;<BR>
<BR>
    case 6:<BR>
      progress = currentLevel;<BR>
      target = 10;<BR>
      break;<BR>
<BR>
    case 7:<BR>
      progress = gamesPlayed;<BR>
      target = 25;<BR>
      break;<BR>
<BR>
    case 8:<BR>
      progress = 0;<BR>
<BR>
      for (byte bit = 0; bit < 4; bit++) {<BR>
        if (difficultyClearFlags & (1U << bit)) {<BR>
          progress++;<BR>
        }<BR>
      }<BR>
<BR>
      target = 4;<BR>
      break;<BR>
  }<BR>
<BR>
  if (progress > target) {<BR>
    progress = target;<BR>
  }<BR>
<BR>
  display.drawRoundRect(8, 20, 112, 27, 4, SSD1306_WHITE);<BR>
<BR>
  display.drawCircle(23, 33, 8, SSD1306_WHITE);<BR>
<BR>
  if (unlocked) {<BR>
    display.drawLine(18, 33, 22, 37, SSD1306_WHITE);<BR>
    display.drawLine(22, 37, 29, 28, SSD1306_WHITE);<BR>
  }<BR>
  else {<BR>
    display.drawLine(19, 29, 27, 37, SSD1306_WHITE);<BR>
    display.drawLine(27, 29, 19, 37, SSD1306_WHITE);<BR>
  }<BR>
<BR>
  display.setCursor(37, 25);<BR>
  display.print(achievementNames[page]);<BR>
<BR>
  display.setCursor(37, 36);<BR>
  display.print(unlocked ? "UNLOCKED" : "IN PROGRESS");<BR>
<BR>
  display.setCursor(10, 50);<BR>
  display.print(descriptions[page]);<BR>
<BR>
  display.drawRoundRect(10, 56, 108, 4, 1, SSD1306_WHITE);<BR>
<BR>
  int bar =<BR>
    target<BR>
    ? (int)(progress * 104UL / target)<BR>
    : 0;<BR>
<BR>
  if (bar > 0) {<BR>
    display.fillRect(12, 57, bar, 2, SSD1306_WHITE);<BR>
  }<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
void drawStatisticsScreen(bool currentButtonState) {<BR>
  (void)currentButtonState;<BR>
<BR>
  char page[8];<BR>
<BR>
  snprintf(<BR>
    page,<BR>
    sizeof(page),<BR>
    "%u/2",<BR>
    statisticsPage + 1<BR>
  );<BR>
<BR>
  drawArcadeFrame("PLAYER RECORDS", page);<BR>
<BR>
  const char *labels0[3] = {<BR>
    "TOTAL FOODS",<BR>
    "POWER-UPS",<BR>
    "GAMES PLAYED"<BR>
  };<BR>
<BR>
  const char *labels1[3] = {<BR>
    "BEST COMBO",<BR>
    "BONUS REWARDS",<BR>
    "ACTIVE WORLD"<BR>
  };<BR>
<BR>
  unsigned long values0[3] = {<BR>
    lifetimeFoods,<BR>
    lifetimePowerUps,<BR>
    gamesPlayed<BR>
  };<BR>
<BR>
  unsigned long values1[3] = {<BR>
    bestCombo,<BR>
    bonusRewards,<BR>
    0<BR>
  };<BR>
<BR>
  for (byte i = 0; i < 3; i++) {<BR>
    int y = 20 + i * 12;<BR>
<BR>
    display.drawRoundRect(9, y, 110, 10, 2, SSD1306_WHITE);<BR>
<BR>
    display.setCursor(14, y + 1);<BR>
<BR>
    display.print(<BR>
      statisticsPage == 0<BR>
      ? labels0[i]<BR>
      : labels1[i]<BR>
    );<BR>
<BR>
    if (<BR>
      statisticsPage == 1 &&<BR>
      i == 2<BR>
    ) {<BR>
      const char *shortWorlds[WORLD_COUNT] = {<BR>
        "JUNGLE",<BR>
        "DESERT",<BR>
        "NEON",<BR>
        "SPACE"<BR>
      };<BR>
<BR>
      display.setCursor(82, y + 1);<BR>
<BR>
      display.print(<BR>
        shortWorlds[<BR>
          selectedWorld < WORLD_COUNT<BR>
          ? selectedWorld<BR>
          : 0<BR>
        ]<BR>
      );<BR>
    }<BR>
    else {<BR>
      display.setCursor(92, y + 1);<BR>
<BR>
      display.print(<BR>
        statisticsPage == 0<BR>
        ? values0[i]<BR>
        : values1[i]<BR>
      );<BR>
    }<BR>
  }<BR>
<BR>
  display.setCursor(10, 57);<BR>
  display.print("LEFT / RIGHT TO TURN PAGE");<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// SNAKE GARAGE<BR>
//========================================================================================================================<BR>
<BR>
void drawSnakeStyleMenu(bool currentButtonState) {<BR>
  if (snakeStylePage > 5) {<BR>
    snakeStylePage = 5;<BR>
  }<BR>
<BR>
  if (snakeStylePage == 5) {<BR>
    drawAccessoryGarage(currentButtonState);<BR>
    return;<BR>
  }<BR>
<BR>
  char page[8];<BR>
<BR>
  snprintf(<BR>
    page,<BR>
    sizeof(page),<BR>
    "%u/6",<BR>
    snakeStylePage + 1<BR>
  );<BR>
<BR>
  drawArcadeFrame("SNAKE GARAGE", page);<BR>
<BR>
  const char *names[9] = {<BR>
    "CLASSIC",<BR>
    "DOTTED",<BR>
    "OUTLINE",<BR>
    "FLAME",<BR>
    "FROST",<BR>
    "TOXIC",<BR>
    "CHAMPION",<BR>
    "PHANTOM",<BR>
    "WORLD MASTER"<BR>
  };<BR>
<BR>
  byte count =<BR>
    snakeStylePage == 4<BR>
    ? 1<BR>
    : 2;<BR>
<BR>
  byte frame = (byte)((millis() / 130UL) & 3);<BR>
<BR>
  for (byte slot = 0; slot < count; slot++) {<BR>
    byte style =<BR>
      (byte)(snakeStylePage * 2 + slot);<BR>
<BR>
    int y =<BR>
      count == 1<BR>
      ? 25<BR>
      : 18 + slot * 20;<BR>
<BR>
    bool selected =<BR>
      snakeStyleSelection == slot;<BR>
<BR>
    bool unlocked =<BR>
      isSnakeSkinUnlocked(style);<BR>
<BR>
    if (<BR>
      selected &&<BR>
      currentButtonState == HIGH<BR>
    ) {<BR>
      display.fillRoundRect(7, y, 114, 17, 3, SSD1306_WHITE);<BR>
      display.setTextColor(SSD1306_BLACK);<BR>
    }<BR>
    else {<BR>
      display.drawRoundRect(7, y, 114, 17, 3, SSD1306_WHITE);<BR>
      display.setTextColor(SSD1306_WHITE);<BR>
    }<BR>
<BR>
    drawDailySkinPreview(<BR>
      style,<BR>
      11,<BR>
      y + 6,<BR>
      frame<BR>
    );<BR>
<BR>
    display.drawFastVLine(<BR>
      33,<BR>
      y + 3,<BR>
      11,<BR>
      (selected && currentButtonState == HIGH)<BR>
      ? SSD1306_BLACK<BR>
      : SSD1306_WHITE<BR>
    );<BR>
<BR>
    display.setCursor(37, y + 1);<BR>
    display.print(names[style]);<BR>
<BR>
    display.setCursor(37, y + 9);<BR>
<BR>
    if (selectedSnakeStyle == style) {<BR>
      display.print("EQUIPPED");<BR>
    }<BR>
    else if (unlocked && style == 6) {<BR>
      display.print("MASTER CLEAR");<BR>
    }<BR>
    else if (unlocked && style == 7) {<BR>
      display.print("QUESTS COMPLETE");<BR>
    }<BR>
    else if (unlocked && style == 8) {<BR>
      display.print("WORLDS COMPLETE");<BR>
    }<BR>
    else if (unlocked && style >= 3) {<BR>
      display.print("UNLOCKED TODAY");<BR>
    }<BR>
    else if (unlocked) {<BR>
      display.print("PERMANENT");<BR>
    }<BR>
    else if (style == 6) {<BR>
      display.print("9 ACHIEVEMENTS");<BR>
    }<BR>
    else if (style == 7) {<BR>
      display.print("3 SECRET QUESTS");<BR>
    }<BR>
    else if (style == 8) {<BR>
      display.print("CLEAR 4 WORLDS");<BR>
    }<BR>
    else {<BR>
      display.print("LOCKED");<BR>
    }<BR>
<BR>
    display.setTextColor(SSD1306_WHITE);<BR>
  }<BR>
<BR>
  display.setCursor(9, 57);<BR>
<BR>
  if (snakeStylePage == 4) {<BR>
    display.print("RIGHT: ACCESSORIES");<BR>
  }<BR>
  else {<BR>
    display.print("L/R: CHANGE PAGE");<BR>
  }<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// TUTORIAL<BR>
//========================================================================================================================<BR>
<BR>
void initTutorialStep(int step) {<BR>
  tutorialStep = step;<BR>
  tutorialTimer = millis();<BR>
<BR>
  resetSnakeToCenter();<BR>
<BR>
  score = 0;<BR>
<BR>
  spawnFood(false);<BR>
}<BR>
<BR>
void handleTutorial(<BR>
  bool buttonPressed,<BR>
  bool buttonReleased,<BR>
  bool currentButtonState<BR>
) {<BR>
  if (buttonPressed && tutorialStep < 3) {<BR>
    returnState = TUTORIAL;<BR>
<BR>
    pauseSelection = 0;<BR>
    pauseJoystickReady = true;<BR>
<BR>
    state = PAUSED;<BR>
    pauseEnteredLow = true;<BR>
<BR>
    delay(200);<BR>
<BR>
    return;<BR>
  }<BR>
<BR>
  if (tutorialStep == 3) {<BR>
    display.clearDisplay();<BR>
<BR>
    display.drawRect(<BR>
      2, 2,<BR>
      SCREEN_WIDTH - 4,<BR>
      SCREEN_HEIGHT - 4,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    display.setTextSize(1);<BR>
    display.setTextColor(SSD1306_WHITE);<BR>
<BR>
    drawCenteredText("TUTORIAL", 5);<BR>
    drawCenteredText("Tutorial Completed!", 16);<BR>
<BR>
    if (currentButtonState == LOW) {<BR>
      display.drawRect(16, 38, 96, 16, SSD1306_WHITE);<BR>
      display.setTextColor(SSD1306_WHITE);<BR>
    }<BR>
    else {<BR>
      display.fillRect(16, 38, 96, 16, SSD1306_WHITE);<BR>
      display.setTextColor(SSD1306_BLACK);<BR>
    }<BR>
<BR>
    drawCenteredTextInBox(<BR>
      "To menu",<BR>
      42,<BR>
      16,<BR>
      96<BR>
    );<BR>
<BR>
    display.setTextColor(SSD1306_WHITE);<BR>
    display.display();<BR>
<BR>
    if (buttonReleased) {<BR>
      startSelection = 0;<BR>
      startJoystickReady = true;<BR>
      pauseSelection = 0;<BR>
      pauseEnteredLow = false;<BR>
<BR>
      state = START;<BR>
    }<BR>
<BR>
    return;<BR>
  }<BR>
<BR>
  unsigned long currentMillis = millis();<BR>
<BR>
  if (<BR>
    tutorialStep == 0 &&<BR>
    currentMillis - tutorialTimer >= 5000<BR>
  ) {<BR>
    initTutorialStep(1);<BR>
  }<BR>
  else if (<BR>
    tutorialStep == 1 &&<BR>
    currentMillis - tutorialTimer >= 4000<BR>
  ) {<BR>
    initTutorialStep(2);<BR>
  }<BR>
<BR>
  if (tutorialStep == 0) {<BR>
    if (snakeX[0] >= 100 && dirX > 0) {<BR>
      dirX = 0;<BR>
      dirY = 4;<BR>
    }<BR>
    else if (snakeY[0] >= 48 && dirY > 0) {<BR>
      dirX = -4;<BR>
      dirY = 0;<BR>
    }<BR>
    else if (snakeX[0] <= 20 && dirX < 0) {<BR>
      dirX = 0;<BR>
      dirY = -4;<BR>
    }<BR>
    else if (snakeY[0] <= 20 && dirY < 0) {<BR>
      dirX = 4;<BR>
      dirY = 0;<BR>
    }<BR>
  }<BR>
  else if (tutorialStep == 1) {<BR>
    unsigned long elapsed =<BR>
      currentMillis - tutorialTimer;<BR>
<BR>
    if (elapsed < 800) {<BR>
      dirX = 0;<BR>
      dirY = -4;<BR>
    }<BR>
    else if (elapsed < 1600) {<BR>
      dirX = 4;<BR>
      dirY = 0;<BR>
    }<BR>
    else if (elapsed < 2400) {<BR>
      dirX = 0;<BR>
      dirY = 4;<BR>
    }<BR>
    else {<BR>
      dirX = -4;<BR>
      dirY = 0;<BR>
    }<BR>
  }<BR>
  else if (tutorialStep == 2) {<BR>
    updateJoystick();<BR>
  }<BR>
<BR>
  if (currentMillis - lastMoveTime >= 250) {<BR>
    lastMoveTime = currentMillis;<BR>
<BR>
    if (tutorialStep == 2) {<BR>
      dirX = nextDirX;<BR>
      dirY = nextDirY;<BR>
    }<BR>
<BR>
    for (<BR>
      int i = snakeLength - 1;<BR>
      i > 0;<BR>
      i--<BR>
    ) {<BR>
      snakeX[i] = snakeX[i - 1];<BR>
      snakeY[i] = snakeY[i - 1];<BR>
    }<BR>
<BR>
    snakeX[0] += dirX;<BR>
    snakeY[0] += dirY;<BR>
<BR>
    bool collision =<BR>
      snakeHeadHitsWall(10) ||<BR>
      snakeHeadHitsBody();<BR>
<BR>
    if (collision) {<BR>
      resetSnakeToCenter();<BR>
    }<BR>
<BR>
    if (<BR>
      tutorialStep == 2 &&<BR>
      snakeHeadTouchesFood()<BR>
    ) {<BR>
      if (snakeLength < MAX_SNAKE_LENGTH) {<BR>
        snakeLength++;<BR>
      }<BR>
<BR>
      score++;<BR>
<BR>
      spawnFood(false);<BR>
<BR>
      if (score >= 2) {<BR>
        tutorialStep = 3;<BR>
      }<BR>
    }<BR>
  }<BR>
<BR>
  display.clearDisplay();<BR>
<BR>
  display.setTextSize(1);<BR>
  display.setTextColor(SSD1306_WHITE);<BR>
<BR>
  display.setCursor(0, 0);<BR>
<BR>
  if (tutorialStep == 0) {<BR>
    display.print("1: Avoid Walls");<BR>
  }<BR>
  else if (tutorialStep == 1) {<BR>
    display.print("2: Avoid Body");<BR>
  }<BR>
  else {<BR>
    display.print("3: Eat Food: ");<BR>
    display.print(score);<BR>
  }<BR>
<BR>
  display.drawLine(<BR>
    0, 9,<BR>
    SCREEN_WIDTH, 9,<BR>
    SSD1306_WHITE<BR>
  );<BR>
<BR>
  drawWorldBorder();<BR>
<BR>
  if (tutorialStep == 2) {<BR>
    drawFood();<BR>
  }<BR>
<BR>
  drawSnake();<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// ACCOUNT SYSTEM<BR>
//========================================================================================================================<BR>
<BR>
int accountRecordAddress(byte slot) {<BR>
  return ACCOUNT_META_BASE +<BR>
         (int)slot * ACCOUNT_META_RECORD_SIZE;<BR>
}<BR>
<BR>
void initAccountDirectory() {<BR>
  if (<BR>
    EEPROM.read(ACCOUNT_DIRECTORY_MAGIC_ADDRESS)<BR>
    != ACCOUNT_DIRECTORY_MAGIC<BR>
  ) {<BR>
    for (byte i = 0; i < ACCOUNT_MAX_COUNT; i++) {<BR>
      EEPROM.update(accountRecordAddress(i), 0);<BR>
    }<BR>
<BR>
    EEPROM.update(<BR>
      ACCOUNT_DIRECTORY_MAGIC_ADDRESS,<BR>
      ACCOUNT_DIRECTORY_MAGIC<BR>
    );<BR>
  }<BR>
}<BR>
<BR>
bool accountExists(byte slot) {<BR>
  if (slot >= ACCOUNT_MAX_COUNT) return false;<BR>
<BR>
  return (<BR>
    EEPROM.read(accountRecordAddress(slot))<BR>
    == ACCOUNT_RECORD_MAGIC<BR>
  );<BR>
}<BR>
<BR>
byte countAccounts() {<BR>
  byte count = 0;<BR>
<BR>
  for (byte i = 0; i < ACCOUNT_MAX_COUNT; i++) {<BR>
    if (accountExists(i)) {<BR>
      count++;<BR>
    }<BR>
  }<BR>
<BR>
  return count;<BR>
}<BR>
<BR>
int findFreeAccountSlot() {<BR>
  for (byte i = 0; i < ACCOUNT_MAX_COUNT; i++) {<BR>
    if (!accountExists(i)) {<BR>
      return (int)i;<BR>
    }<BR>
  }<BR>
<BR>
  return -1;<BR>
}<BR>
<BR>
void readAccountText(<BR>
  byte slot,<BR>
  byte offset,<BR>
  char *buffer,<BR>
  byte bufferSize<BR>
) {<BR>
  if (<BR>
    !buffer ||<BR>
    bufferSize == 0 ||<BR>
    slot >= ACCOUNT_MAX_COUNT<BR>
  ) {<BR>
    return;<BR>
  }<BR>
<BR>
  int address =<BR>
    accountRecordAddress(slot) + offset;<BR>
<BR>
  byte last = bufferSize - 1;<BR>
<BR>
  for (byte i = 0; i < last; i++) {<BR>
    buffer[i] =<BR>
      (char)EEPROM.read(address + i);<BR>
  }<BR>
<BR>
  buffer[last] = '\0';<BR>
  buffer[bufferSize - 1] = '\0';<BR>
}<BR>
<BR>
uint16_t readAccountPlayerId(byte slot) {<BR>
  if (slot >= ACCOUNT_MAX_COUNT) return 0;<BR>
<BR>
  uint16_t value = 0;<BR>
<BR>
  EEPROM.get(<BR>
    accountRecordAddress(slot) + 1,<BR>
    value<BR>
  );<BR>
<BR>
  return value;<BR>
}<BR>
<BR>
uint32_t readAccountPasswordHash(byte slot) {<BR>
  if (slot >= ACCOUNT_MAX_COUNT) return 0;<BR>
<BR>
  uint32_t value = 0;<BR>
<BR>
  EEPROM.get(<BR>
    accountRecordAddress(slot) + 25,<BR>
    value<BR>
  );<BR>
<BR>
  return value;<BR>
}<BR>
<BR>
uint32_t hashAccountPassword(<BR>
  const char *password,<BR>
  uint16_t playerId<BR>
) {<BR>
  uint32_t hash =<BR>
    2166136261UL ^ (uint32_t)playerId;<BR>
<BR>
  if (!password) return hash;<BR>
<BR>
  for (byte i = 0; password[i] != '\0'; i++) {<BR>
    hash ^= (byte)password[i];<BR>
    hash *= 16777619UL;<BR>
  }<BR>
<BR>
  hash ^= (uint32_t)playerId << 16;<BR>
  hash *= 16777619UL;<BR>
<BR>
  return hash;<BR>
}<BR>
<BR>
bool playerIdAlreadyUsed(uint16_t playerId) {<BR>
  for (byte i = 0; i < ACCOUNT_MAX_COUNT; i++) {<BR>
    if (<BR>
      accountExists(i) &&<BR>
      readAccountPlayerId(i) == playerId<BR>
    ) {<BR>
      return true;<BR>
    }<BR>
  }<BR>
<BR>
  return false;<BR>
}<BR>
<BR>
uint16_t generatePlayerId() {<BR>
  for (byte attempt = 0; attempt < 120; attempt++) {<BR>
    uint16_t candidate =<BR>
      (uint16_t)random(1000L, 10000L);<BR>
<BR>
    if (!playerIdAlreadyUsed(candidate)) {<BR>
      return candidate;<BR>
    }<BR>
  }<BR>
<BR>
  for (uint16_t candidate = 1000; candidate < 10000; candidate++) {<BR>
    if (!playerIdAlreadyUsed(candidate)) {<BR>
      return candidate;<BR>
    }<BR>
  }<BR>
<BR>
  return 0;<BR>
}<BR>
<BR>
int findAccountByUsername(const char *username) {<BR>
  if (!username || !username[0]) {<BR>
    return -1;<BR>
  }<BR>
<BR>
  char storedUsername[11];<BR>
<BR>
  for (byte i = 0; i < ACCOUNT_MAX_COUNT; i++) {<BR>
    if (!accountExists(i)) continue;<BR>
<BR>
    readAccountText(<BR>
      i,<BR>
      3,<BR>
      storedUsername,<BR>
      sizeof(storedUsername)<BR>
    );<BR>
<BR>
    if (strcmp(storedUsername, username) == 0) {<BR>
      return (int)i;<BR>
    }<BR>
  }<BR>
<BR>
  return -1;<BR>
}<BR>
<BR>
void writeAccountRecord(<BR>
  byte slot,<BR>
  const char *username,<BR>
  const char *displayName,<BR>
  uint16_t playerId,<BR>
  uint32_t passwordHash<BR>
) {<BR>
  if (slot >= ACCOUNT_MAX_COUNT) return;<BR>
<BR>
  int base = accountRecordAddress(slot);<BR>
<BR>
  EEPROM.update(base, 0);<BR>
<BR>
  EEPROM.put(base + 1, playerId);<BR>
<BR>
  for (byte i = 0; i < 11; i++) {<BR>
    char userChar =<BR>
      (username && i < 10)<BR>
      ? username[i]<BR>
      : '\0';<BR>
<BR>
    char displayChar =<BR>
      (displayName && i < 10)<BR>
      ? displayName[i]<BR>
      : '\0';<BR>
<BR>
    EEPROM.update(<BR>
      base + 3 + i,<BR>
      (byte)userChar<BR>
    );<BR>
<BR>
    EEPROM.update(<BR>
      base + 14 + i,<BR>
      (byte)displayChar<BR>
    );<BR>
  }<BR>
<BR>
  EEPROM.put(<BR>
    base + 25,<BR>
    passwordHash<BR>
  );<BR>
<BR>
  EEPROM.update(<BR>
    base,<BR>
    ACCOUNT_RECORD_MAGIC<BR>
  );<BR>
}<BR>
<BR>
uint16_t makePlayerId() {<BR>
  return generatePlayerId();<BR>
}<BR>
<BR>
void saveCurrentAccountData() {<BR>
  if (!accountSessionActive) return;<BR>
<BR>
  saveLifetimeStatistics();<BR>
  saveGameProgression();<BR>
  saveFeatureProgress();<BR>
  saveDailyChallenges();<BR>
<BR>
  if (snakeStyleStorageReady) {<BR>
    saveSelectedSnakeStyle();<BR>
  }<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_WORLD_ADDRESS,<BR>
    selectedWorld<BR>
  );<BR>
}<BR>
<BR>
void loadDeveloperUnlockFlags() {<BR>
  if (<BR>
    EEPROM.read(EEPROM_DEVELOPER_UNLOCK_MAGIC_ADDRESS)<BR>
    != EEPROM_DEVELOPER_UNLOCK_MAGIC<BR>
  ) {<BR>
    developerUnlockFlags = 0;<BR>
<BR>
    EEPROM.update(<BR>
      EEPROM_DEVELOPER_UNLOCK_FLAGS_ADDRESS,<BR>
      0<BR>
    );<BR>
<BR>
    EEPROM.update(<BR>
      EEPROM_DEVELOPER_UNLOCK_MAGIC_ADDRESS,<BR>
      EEPROM_DEVELOPER_UNLOCK_MAGIC<BR>
    );<BR>
  }<BR>
  else {<BR>
    developerUnlockFlags =<BR>
      EEPROM.read(EEPROM_DEVELOPER_UNLOCK_FLAGS_ADDRESS) & 0x07;<BR>
  }<BR>
}<BR>
<BR>
void saveDeveloperUnlockFlags() {<BR>
  EEPROM.update(<BR>
    EEPROM_DEVELOPER_UNLOCK_FLAGS_ADDRESS,<BR>
    developerUnlockFlags & 0x07<BR>
  );<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_DEVELOPER_UNLOCK_MAGIC_ADDRESS,<BR>
    EEPROM_DEVELOPER_UNLOCK_MAGIC<BR>
  );<BR>
}<BR>
<BR>
void activateAccount(byte slot) {<BR>
  if (<BR>
    slot >= ACCOUNT_MAX_COUNT ||<BR>
    !accountExists(slot)<BR>
  ) {<BR>
    return;<BR>
  }<BR>
<BR>
  activeAccountSlot = slot;<BR>
<BR>
  activeAccountDataBase =<BR>
    (int)slot * ACCOUNT_DATA_SLOT_SIZE;<BR>
<BR>
  activePlayerId = readAccountPlayerId(slot);<BR>
<BR>
  readAccountText(<BR>
    slot,<BR>
    3,<BR>
    activeUsername,<BR>
    sizeof(activeUsername)<BR>
  );<BR>
<BR>
  readAccountText(<BR>
    slot,<BR>
    14,<BR>
    activeDisplayName,<BR>
    sizeof(activeDisplayName)<BR>
  );<BR>
<BR>
  accountSessionActive = true;<BR>
  snakeStyleStorageReady = false;<BR>
<BR>
  selectedDifficulty = 1;<BR>
  selectedWorld = 0;<BR>
<BR>
  loadAchievements();<BR>
  loadGameProgression();<BR>
  loadDeveloperUnlockFlags();<BR>
  loadFeatureProgress();<BR>
<BR>
  selectedWorld =<BR>
    EEPROM.read(EEPROM_WORLD_ADDRESS);<BR>
<BR>
  if (<BR>
    selectedWorld >= WORLD_COUNT ||<BR>
    !isWorldUnlocked(selectedWorld)<BR>
  ) {<BR>
    selectedWorld = 0;<BR>
  }<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_WORLD_ADDRESS,<BR>
    selectedWorld<BR>
  );<BR>
<BR>
  loadDailyChallenges();<BR>
<BR>
  applyPersonalUnlocks();<BR>
  updateSurvivalMedals();<BR>
<BR>
  loadSelectedSnakeStyle();<BR>
<BR>
  resetGame(false);<BR>
<BR>
  startSelection = 0;<BR>
  startJoystickReady = true;<BR>
<BR>
  settingsPage = 0;<BR>
  settingsSelection = 0;<BR>
<BR>
  accountNotice[0] = '\0';<BR>
<BR>
  state = START;<BR>
}<BR>
<BR>
void returnToAccountGate() {<BR>
  saveCurrentAccountData();<BR>
<BR>
  accountSessionActive = false;<BR>
<BR>
  activePlayerId = 0;<BR>
<BR>
  activeUsername[0] = '\0';<BR>
  activeDisplayName[0] = '\0';<BR>
<BR>
  signupUsername[0] = '\0';<BR>
  signupPassword[0] = '\0';<BR>
  signupConfirmPassword[0] = '\0';<BR>
<BR>
  loginUsername[0] = '\0';<BR>
  loginPassword[0] = '\0';<BR>
<BR>
  pendingNewPassword[0] = '\0';<BR>
<BR>
  accountGateSelection =<BR>
    countAccounts() == 0<BR>
    ? 0<BR>
    : 1;<BR>
<BR>
  accountGateJoystickReady = true;<BR>
<BR>
  loginSelection = 0;<BR>
  loginJoystickReady = true;<BR>
<BR>
  state = ACCOUNT_GATE;<BR>
<BR>
  accountNotice[0] = '\0';<BR>
}<BR>
<BR>
void startAccountTextEntry(<BR>
  byte target,<BR>
  GameState returnTo,<BR>
  const char *title<BR>
) {<BR>
  accountNotice[0] = '\0';<BR>
<BR>
  accountTextTarget = target;<BR>
  accountTextReturnState = (int)returnTo;<BR>
<BR>
  accountTextTitle =<BR>
    title ? title : "ENTER TEXT";<BR>
<BR>
  accountTextBuffer[0] = '\0';<BR>
  accountTextCharacter = 0;<BR>
<BR>
  accountTextJoystickReady = true;<BR>
<BR>
  state = ACCOUNT_TEXT_ENTRY;<BR>
}<BR>
<BR>
void finishAccountTextEntry() {<BR>
  switch (accountTextTarget) {<BR>
    case ACCOUNT_TEXT_SIGNUP_USERNAME:<BR>
      strncpy(signupUsername, accountTextBuffer, 10);<BR>
      signupUsername[10] = '\0';<BR>
      state = ACCOUNT_SIGNUP;<BR>
      break;<BR>
<BR>
    case ACCOUNT_TEXT_SIGNUP_PASSWORD:<BR>
      strncpy(signupPassword, accountTextBuffer, 10);<BR>
      signupPassword[10] = '\0';<BR>
      state = ACCOUNT_SIGNUP;<BR>
      break;<BR>
<BR>
    case ACCOUNT_TEXT_SIGNUP_CONFIRM:<BR>
      strncpy(signupConfirmPassword, accountTextBuffer, 10);<BR>
      signupConfirmPassword[10] = '\0';<BR>
      state = ACCOUNT_SIGNUP;<BR>
      break;<BR>
<BR>
    case ACCOUNT_TEXT_LOGIN_USERNAME:<BR>
      strncpy(loginUsername, accountTextBuffer, 10);<BR>
      loginUsername[10] = '\0';<BR>
      state = ACCOUNT_LOGIN;<BR>
      break;<BR>
<BR>
    case ACCOUNT_TEXT_LOGIN_PASSWORD:<BR>
      strncpy(loginPassword, accountTextBuffer, 10);<BR>
      loginPassword[10] = '\0';<BR>
      state = ACCOUNT_LOGIN;<BR>
      break;<BR>
<BR>
    case ACCOUNT_TEXT_DISPLAY_NAME:<BR>
      if (!accountTextBuffer[0]) {<BR>
        strncpy(<BR>
          accountNotice,<BR>
          "NAME REQUIRED",<BR>
          sizeof(accountNotice) - 1<BR>
        );<BR>
      }<BR>
      else {<BR>
        int base =<BR>
          accountRecordAddress(activeAccountSlot);<BR>
<BR>
        for (byte i = 0; i < 11; i++) {<BR>
          char c =<BR>
            i < 10<BR>
            ? accountTextBuffer[i]<BR>
            : '\0';<BR>
<BR>
          EEPROM.update(<BR>
            base + 14 + i,<BR>
            (byte)c<BR>
          );<BR>
        }<BR>
<BR>
        strncpy(<BR>
          activeDisplayName,<BR>
          accountTextBuffer,<BR>
          10<BR>
        );<BR>
<BR>
        activeDisplayName[10] = '\0';<BR>
<BR>
        strncpy(<BR>
          accountNotice,<BR>
          "NAME UPDATED",<BR>
          sizeof(accountNotice) - 1<BR>
        );<BR>
      }<BR>
<BR>
      state = ACCOUNT_SETTINGS;<BR>
      break;<BR>
<BR>
    case ACCOUNT_TEXT_NEW_PASSWORD:<BR>
      if (<BR>
        strlen(accountTextBuffer) <<BR>
        ACCOUNT_PASSWORD_MIN_LENGTH<BR>
      ) {<BR>
        strncpy(<BR>
          accountNotice,<BR>
          "MIN 4 CHARACTERS",<BR>
          sizeof(accountNotice) - 1<BR>
        );<BR>
<BR>
        state = ACCOUNT_SETTINGS;<BR>
      }<BR>
      else {<BR>
        strncpy(<BR>
          pendingNewPassword,<BR>
          accountTextBuffer,<BR>
          10<BR>
        );<BR>
<BR>
        pendingNewPassword[10] = '\0';<BR>
<BR>
        startAccountTextEntry(<BR>
          ACCOUNT_TEXT_CONFIRM_NEW_PASSWORD,<BR>
          ACCOUNT_SETTINGS,<BR>
          "CONFIRM PASSWORD"<BR>
        );<BR>
<BR>
        return;<BR>
      }<BR>
      break;<BR>
<BR>
    case ACCOUNT_TEXT_CONFIRM_NEW_PASSWORD:<BR>
      if (<BR>
        strcmp(<BR>
          pendingNewPassword,<BR>
          accountTextBuffer<BR>
        ) != 0<BR>
      ) {<BR>
        strncpy(<BR>
          accountNotice,<BR>
          "PASSWORDS DIFFER",<BR>
          sizeof(accountNotice) - 1<BR>
        );<BR>
      }<BR>
      else {<BR>
        uint32_t newHash =<BR>
          hashAccountPassword(<BR>
            pendingNewPassword,<BR>
            activePlayerId<BR>
          );<BR>
<BR>
        EEPROM.put(<BR>
          accountRecordAddress(activeAccountSlot) + 25,<BR>
          newHash<BR>
        );<BR>
<BR>
        strncpy(<BR>
          accountNotice,<BR>
          "PASSWORD UPDATED",<BR>
          sizeof(accountNotice) - 1<BR>
        );<BR>
      }<BR>
<BR>
      pendingNewPassword[0] = '\0';<BR>
<BR>
      state = ACCOUNT_SETTINGS;<BR>
      break;<BR>
  }<BR>
<BR>
  accountNotice[sizeof(accountNotice) - 1] = '\0';<BR>
<BR>
  accountSettingsJoystickReady = true;<BR>
  signupJoystickReady = true;<BR>
  loginJoystickReady = true;<BR>
}<BR>
<BR>
void attemptAccountLogin() {<BR>
  if (<BR>
    !loginUsername[0] ||<BR>
    !loginPassword[0]<BR>
  ) {<BR>
    strncpy(<BR>
      accountNotice,<BR>
      "ENTER BOTH FIELDS",<BR>
      sizeof(accountNotice) - 1<BR>
    );<BR>
<BR>
    return;<BR>
  }<BR>
<BR>
  int slot =<BR>
    findAccountByUsername(loginUsername);<BR>
<BR>
  if (slot < 0) {<BR>
    strncpy(<BR>
      accountNotice,<BR>
      "ACCOUNT NOT FOUND",<BR>
      sizeof(accountNotice) - 1<BR>
    );<BR>
<BR>
    loginPassword[0] = '\0';<BR>
<BR>
    return;<BR>
  }<BR>
<BR>
  uint16_t playerId =<BR>
    readAccountPlayerId((byte)slot);<BR>
<BR>
  uint32_t expected =<BR>
    readAccountPasswordHash((byte)slot);<BR>
<BR>
  uint32_t supplied =<BR>
    hashAccountPassword(<BR>
      loginPassword,<BR>
      playerId<BR>
    );<BR>
<BR>
  loginPassword[0] = '\0';<BR>
<BR>
  if (expected != supplied) {<BR>
    strncpy(<BR>
      accountNotice,<BR>
      "WRONG PASSWORD",<BR>
      sizeof(accountNotice) - 1<BR>
    );<BR>
<BR>
    return;<BR>
  }<BR>
<BR>
  activateAccount((byte)slot);<BR>
}<BR>
<BR>
void attemptAccountCreation() {<BR>
  if (countAccounts() >= ACCOUNT_MAX_COUNT) {<BR>
    strncpy(<BR>
      accountNotice,<BR>
      "ACCOUNT LIMIT 6",<BR>
      sizeof(accountNotice) - 1<BR>
    );<BR>
<BR>
    return;<BR>
  }<BR>
<BR>
  if (!signupUsername[0]) {<BR>
    strncpy(<BR>
      accountNotice,<BR>
      "USERNAME REQUIRED",<BR>
      sizeof(accountNotice) - 1<BR>
    );<BR>
<BR>
    return;<BR>
  }<BR>
<BR>
  if (strlen(signupUsername) < 3) {<BR>
    strncpy(<BR>
      accountNotice,<BR>
      "USERNAME MIN 3",<BR>
      sizeof(accountNotice) - 1<BR>
    );<BR>
<BR>
    return;<BR>
  }<BR>
<BR>
  if (<BR>
    strlen(signupPassword) <<BR>
    ACCOUNT_PASSWORD_MIN_LENGTH<BR>
  ) {<BR>
    strncpy(<BR>
      accountNotice,<BR>
      "PASSWORD MIN 4",<BR>
      sizeof(accountNotice) - 1<BR>
    );<BR>
<BR>
    return;<BR>
  }<BR>
<BR>
  if (<BR>
    strcmp(<BR>
      signupPassword,<BR>
      signupConfirmPassword<BR>
    ) != 0<BR>
  ) {<BR>
    strncpy(<BR>
      accountNotice,<BR>
      "PASSWORDS DIFFER",<BR>
      sizeof(accountNotice) - 1<BR>
    );<BR>
<BR>
    signupConfirmPassword[0] = '\0';<BR>
<BR>
    return;<BR>
  }<BR>
<BR>
  if (findAccountByUsername(signupUsername) >= 0) {<BR>
    strncpy(<BR>
      accountNotice,<BR>
      "USERNAME TAKEN",<BR>
      sizeof(accountNotice) - 1<BR>
    );<BR>
<BR>
    return;<BR>
  }<BR>
<BR>
  int freeSlot = findFreeAccountSlot();<BR>
<BR>
  if (freeSlot < 0) {<BR>
    strncpy(<BR>
      accountNotice,<BR>
      "NO EMPTY ACCOUNT",<BR>
      sizeof(accountNotice) - 1<BR>
    );<BR>
<BR>
    return;<BR>
  }<BR>
<BR>
  byte slot = (byte)freeSlot;<BR>
<BR>
  // Slot 0 may contain the old V1.1 single-player save.<BR>
  // Preserve it as the first account's starting progress.<BR>
  // New slots start completely clean.<BR>
<BR>
  if (slot != 0) {<BR>
    int profileBase =<BR>
      (int)slot * ACCOUNT_DATA_SLOT_SIZE;<BR>
<BR>
    for (byte i = 0; i < ACCOUNT_DATA_SLOT_SIZE; i++) {<BR>
      EEPROM.update(<BR>
        profileBase + i,<BR>
        0xFF<BR>
      );<BR>
    }<BR>
  }<BR>
<BR>
  uint16_t playerId = makePlayerId();<BR>
<BR>
  writeAccountRecord(<BR>
    slot,<BR>
    signupUsername,<BR>
    signupUsername,<BR>
    playerId,<BR>
    hashAccountPassword(signupPassword, playerId)<BR>
  );<BR>
<BR>
  signupPassword[0] = '\0';<BR>
  signupConfirmPassword[0] = '\0';<BR>
<BR>
  activateAccount(slot);<BR>
}<BR>
<BR>
void drawAccountNotice() {<BR>
  if (accountNotice[0]) {<BR>
    display.setTextColor(SSD1306_WHITE);<BR>
    display.setCursor(8, 57);<BR>
    display.print(accountNotice);<BR>
  }<BR>
}<BR>
<BR>
void drawAccountGate(bool buttonState) {<BR>
  drawArcadeFrame("JDAKE ACCOUNT", "");<BR>
<BR>
  drawCenteredText("WELCOME PLAYER", 19);<BR>
<BR>
  drawArcadeButton(<BR>
    14, 29,<BR>
    100, 10,<BR>
    "SIGN UP",<BR>
    accountGateSelection == 0,<BR>
    buttonState<BR>
  );<BR>
<BR>
  drawArcadeButton(<BR>
    14, 42,<BR>
    100, 10,<BR>
    "LOG IN",<BR>
    accountGateSelection == 1,<BR>
    buttonState<BR>
  );<BR>
<BR>
  char countText[16];<BR>
<BR>
  snprintf(<BR>
    countText,<BR>
    sizeof(countText),<BR>
    "ACCOUNTS %u/6",<BR>
    countAccounts()<BR>
  );<BR>
<BR>
  drawCenteredText(countText, 55);<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
void drawAccountSignup(bool buttonState) {<BR>
  drawArcadeFrame("CREATE ACCOUNT", "SIGN UP");<BR>
<BR>
  const char *labels[5] = {<BR>
    "USERNAME",<BR>
    "PASSWORD",<BR>
    "CONFIRM PASS",<BR>
    "CREATE ACCOUNT",<BR>
    "BACK"<BR>
  };<BR>
<BR>
  for (byte i = 0; i < 5; i++) {<BR>
    char label[24];<BR>
<BR>
    if (i == 0) {<BR>
      snprintf(<BR>
        label,<BR>
        sizeof(label),<BR>
        "USER: %s",<BR>
        signupUsername[0] ? "SET" : "EMPTY"<BR>
      );<BR>
    }<BR>
    else if (i == 1) {<BR>
      snprintf(<BR>
        label,<BR>
        sizeof(label),<BR>
        "PASSWORD: %s",<BR>
        signupPassword[0] ? "SET" : "EMPTY"<BR>
      );<BR>
    }<BR>
    else if (i == 2) {<BR>
      snprintf(<BR>
        label,<BR>
        sizeof(label),<BR>
        "CONFIRM: %s",<BR>
        signupConfirmPassword[0] ? "SET" : "EMPTY"<BR>
      );<BR>
    }<BR>
    else {<BR>
      snprintf(<BR>
        label,<BR>
        sizeof(label),<BR>
        "%s",<BR>
        labels[i]<BR>
      );<BR>
    }<BR>
<BR>
    drawArcadeButton(<BR>
      7,<BR>
      18 + i * 8,<BR>
      114,<BR>
      7,<BR>
      label,<BR>
      signupSelection == i,<BR>
      buttonState<BR>
    );<BR>
  }<BR>
<BR>
  drawAccountNotice();<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
void drawAccountLogin(bool buttonState) {<BR>
  drawArcadeFrame("ACCOUNT LOGIN", "");<BR>
<BR>
  const char *labels[4] = {<BR>
    "USERNAME",<BR>
    "PASSWORD",<BR>
    "LOG IN",<BR>
    "BACK"<BR>
  };<BR>
<BR>
  for (byte i = 0; i < 4; i++) {<BR>
    char label[24];<BR>
<BR>
    if (i == 0) {<BR>
      snprintf(<BR>
        label,<BR>
        sizeof(label),<BR>
        "USER: %s",<BR>
        loginUsername[0] ? loginUsername : "EMPTY"<BR>
      );<BR>
    }<BR>
    else if (i == 1) {<BR>
      snprintf(<BR>
        label,<BR>
        sizeof(label),<BR>
        "PASSWORD: %s",<BR>
        loginPassword[0] ? "SET" : "EMPTY"<BR>
      );<BR>
    }<BR>
    else {<BR>
      snprintf(<BR>
        label,<BR>
        sizeof(label),<BR>
        "%s",<BR>
        labels[i]<BR>
      );<BR>
    }<BR>
<BR>
    drawArcadeButton(<BR>
      7,<BR>
      19 + i * 9,<BR>
      114,<BR>
      8,<BR>
      label,<BR>
      loginSelection == i,<BR>
      buttonState<BR>
    );<BR>
  }<BR>
<BR>
  drawAccountNotice();<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
void drawAccountTextEntry() {<BR>
  drawArcadeFrame(accountTextTitle, "");<BR>
<BR>
  display.setCursor(9, 22);<BR>
  display.print("TEXT:");<BR>
<BR>
  display.drawRoundRect(<BR>
    8, 31,<BR>
    112, 12,<BR>
    2,<BR>
    SSD1306_WHITE<BR>
  );<BR>
<BR>
  display.setCursor(13, 34);<BR>
<BR>
  if (<BR>
    accountTextTarget == ACCOUNT_TEXT_SIGNUP_PASSWORD ||<BR>
    accountTextTarget == ACCOUNT_TEXT_SIGNUP_CONFIRM ||<BR>
    accountTextTarget == ACCOUNT_TEXT_LOGIN_PASSWORD ||<BR>
    accountTextTarget == ACCOUNT_TEXT_NEW_PASSWORD ||<BR>
    accountTextTarget == ACCOUNT_TEXT_CONFIRM_NEW_PASSWORD<BR>
  ) {<BR>
    for (byte i = 0; i < strlen(accountTextBuffer); i++) {<BR>
      display.print('*');<BR>
    }<BR>
  }<BR>
  else {<BR>
    display.print(accountTextBuffer);<BR>
  }<BR>
<BR>
  display.setCursor(9, 48);<BR>
  display.print("CHAR: ");<BR>
<BR>
  if (accountTextCharacter < 38) {<BR>
    const char characterSet[] =<BR>
      "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789_-";<BR>
<BR>
    display.print(characterSet[accountTextCharacter]);<BR>
  }<BR>
  else if (accountTextCharacter == 38) {<BR>
    display.print("BKSP");<BR>
  }<BR>
  else {<BR>
    display.print("DONE");<BR>
  }<BR>
<BR>
  display.setCursor(9, 58);<BR>
  display.print("L/R CHAR  PRESS ADD");<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
void drawAccountSettings(bool buttonState) {<BR>
  char page[8];<BR>
<BR>
  snprintf(<BR>
    page,<BR>
    sizeof(page),<BR>
    "%u/2",<BR>
    accountSettingsPage + 1<BR>
  );<BR>
<BR>
  drawArcadeFrame("ACCOUNT SETTINGS", page);<BR>
<BR>
  const char *page0[3] = {<BR>
    "DISPLAY NAME",<BR>
    "CHANGE PASSWORD",<BR>
    "ACCOUNT INFO"<BR>
  };<BR>
<BR>
  const char *page1[3] = {<BR>
    "SWITCH ACCOUNT",<BR>
    "LOG OUT",<BR>
    "BACK"<BR>
  };<BR>
<BR>
  const char **labels =<BR>
    accountSettingsPage == 0<BR>
    ? page0<BR>
    : page1;<BR>
<BR>
  for (byte i = 0; i < 3; i++) {<BR>
    drawArcadeButton(<BR>
      9,<BR>
      19 + i * 12,<BR>
      110,<BR>
      10,<BR>
      labels[i],<BR>
      accountSettingsSelection == i,<BR>
      buttonState<BR>
    );<BR>
  }<BR>
<BR>
  display.setCursor(8, 57);<BR>
<BR>
  if (accountNotice[0]) {<BR>
    display.print(accountNotice);<BR>
  }<BR>
  else {<BR>
    display.print("L/R PAGE  U/D MOVE");<BR>
  }<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
void drawAccountInfo() {<BR>
  drawArcadeFrame("ACCOUNT INFO", "");<BR>
<BR>
  display.setCursor(9, 22);<BR>
  display.print("USER: ");<BR>
  display.print(activeUsername);<BR>
<BR>
  display.setCursor(9, 34);<BR>
  display.print("NAME: ");<BR>
  display.print(activeDisplayName);<BR>
<BR>
  display.setCursor(9, 46);<BR>
  display.print("PLAYER ID: ");<BR>
  display.print(activePlayerId);<BR>
<BR>
  drawArcadeButton(<BR>
    34,<BR>
    54,<BR>
    60,<BR>
    8,<BR>
    "BACK",<BR>
    true,<BR>
    digitalRead(joyButton)<BR>
  );<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
void drawDeveloperSettings(bool buttonState) {<BR>
  drawArcadeFrame("DEVELOPER", "GAME CONTROL");<BR>
<BR>
  const char *labels[5] = {<BR>
    "UNLOCK ALL LEVELS",<BR>
    "UNLOCK ALL SKINS",<BR>
    "ALL ACHIEVEMENTS",<BR>
    "RESET PROGRESS",<BR>
    "BACK"<BR>
  };<BR>
<BR>
  for (byte i = 0; i < 5; i++) {<BR>
    drawArcadeButton(<BR>
      7,<BR>
      17 + i * 8,<BR>
      114,<BR>
      7,<BR>
      labels[i],<BR>
      developerSettingsSelection == i,<BR>
      buttonState<BR>
    );<BR>
  }<BR>
<BR>
  display.setCursor(8, 58);<BR>
<BR>
  if (accountNotice[0]) {<BR>
    display.print(accountNotice);<BR>
  }<BR>
  else {<BR>
    display.print("UP/DOWN SELECT");<BR>
  }<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
void drawDeveloperResetConfirm(bool buttonState) {<BR>
  drawArcadeFrame("RESET PROGRESS", "");<BR>
<BR>
  drawCenteredText("RESET THIS ACCOUNT?", 22);<BR>
  drawCenteredText("SAVES AND UNLOCKS", 32);<BR>
  drawCenteredText("WILL BE CLEARED", 41);<BR>
<BR>
  drawArcadeButton(<BR>
    12, 51,<BR>
    48, 9,<BR>
    "NO",<BR>
    developerResetSelection == 1,<BR>
    buttonState<BR>
  );<BR>
<BR>
  drawArcadeButton(<BR>
    68, 51,<BR>
    48, 9,<BR>
    "YES",<BR>
    developerResetSelection == 0,<BR>
    buttonState<BR>
  );<BR>
<BR>
  display.display();<BR>
}<BR>
<BR>
void applyDeveloperAction(byte action) {<BR>
  if (action == 0) {<BR>
    developerUnlockFlags |= 0x01;<BR>
<BR>
    saveDeveloperUnlockFlags();<BR>
<BR>
    strncpy(<BR>
      accountNotice,<BR>
      "LEVELS UNLOCKED",<BR>
      sizeof(accountNotice) - 1<BR>
    );<BR>
  }<BR>
  else if (action == 1) {<BR>
    developerUnlockFlags |= 0x02;<BR>
<BR>
    saveDeveloperUnlockFlags();<BR>
<BR>
    strncpy(<BR>
      accountNotice,<BR>
      "ALL SKINS UNLOCKED",<BR>
      sizeof(accountNotice) - 1<BR>
    );<BR>
  }<BR>
  else if (action == 2) {<BR>
    developerUnlockFlags |= 0x04;<BR>
<BR>
    saveDeveloperUnlockFlags();<BR>
<BR>
    strncpy(<BR>
      accountNotice,<BR>
      "ACHIEVEMENTS OPEN",<BR>
      sizeof(accountNotice) - 1<BR>
    );<BR>
  }<BR>
<BR>
  accountNotice[sizeof(accountNotice) - 1] = '\0';<BR>
}<BR>
<BR>
void resetActiveAccountProgress() {<BR>
  if (!accountSessionActive) return;<BR>
<BR>
  lifetimeFoods = 0;<BR>
  lifetimePowerUps = 0;<BR>
  gamesPlayed = 0;<BR>
  bonusRewards = 0;<BR>
  bestCombo = 0;<BR>
<BR>
  achievementFlags = 0;<BR>
  difficultyClearFlags = 0;<BR>
  worldCompletionFlags = 0;<BR>
  secretChallengeFlags = 0;<BR>
<BR>
  survivalMedalFlags = 0;<BR>
  developerUnlockFlags = 0;<BR>
<BR>
  equippedAccessory = 0;<BR>
<BR>
  selectedSnakeStyle = 0;<BR>
  snakeStyleStorageReady = true;<BR>
<BR>
  selectedWorld = 0;<BR>
  selectedDifficulty = 1;<BR>
<BR>
  dailyFoodsProgress = 0;<BR>
  dailyPowerUpsProgress = 0;<BR>
  dailyBestComboTier = 0;<BR>
  dailyCompletedFlags = 0;<BR>
<BR>
  dailyElapsedMs = 0;<BR>
  dailyLastTickMillis = millis();<BR>
  dailyLastSaveMillis = millis();<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_MAGIC_ADDRESS,<BR>
    EEPROM_MAGIC<BR>
  );<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_DIFFICULTY_CLEAR_ADDRESS,<BR>
    0<BR>
  );<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_DIFFICULTY_CLEAR_MAGIC_ADDRESS,<BR>
    EEPROM_DIFFICULTY_CLEAR_MAGIC<BR>
  );<BR>
<BR>
  for (byte i = 0; i < 4; i++) {<BR>
    unsigned int zeroScore = 0;<BR>
<BR>
    EEPROM.put(<BR>
      EEPROM_HIGH_SCORE_ADDRESS + i * 2,<BR>
      zeroScore<BR>
    );<BR>
<BR>
    EEPROM.put(<BR>
      EEPROM_ENDLESS_HIGHSCORE_ADDRESS + i * 2,<BR>
      zeroScore<BR>
    );<BR>
  }<BR>
<BR>
  saveLifetimeStatistics();<BR>
  saveGameProgression();<BR>
  saveFeatureProgress();<BR>
  saveDeveloperUnlockFlags();<BR>
  saveDailyChallenges();<BR>
  saveSelectedSnakeStyle();<BR>
<BR>
  EEPROM.update(<BR>
    EEPROM_WORLD_ADDRESS,<BR>
    0<BR>
  );<BR>
<BR>
  resetGame(false);<BR>
<BR>
  strncpy(<BR>
    accountNotice,<BR>
    "PROGRESS RESET",<BR>
    sizeof(accountNotice) - 1<BR>
  );<BR>
<BR>
  accountNotice[sizeof(accountNotice) - 1] = '\0';<BR>
}<BR>
<BR>
//========================================================================================================================<BR>
// MAIN LOOP<BR>
//========================================================================================================================<BR>
<BR>
void loop() {<BR>
  updateDailyChallengesClock();<BR>
  updateParticles();<BR>
<BR>
  bool currentButtonState =<BR>
    digitalRead(joyButton);<BR>
<BR>
  bool buttonPressed =<BR>
    lastButtonState == HIGH &&<BR>
    currentButtonState == LOW;<BR>
<BR>
  bool buttonReleased =<BR>
    lastButtonState == LOW &&<BR>
    currentButtonState == HIGH;<BR>
<BR>
  lastButtonState = currentButtonState;<BR>
<BR>
  // ACCOUNT GATE<BR>
<BR>
  if (state == ACCOUNT_GATE) {<BR>
    updateMenuSelection(<BR>
      accountGateSelection,<BR>
      1,<BR>
      accountGateJoystickReady<BR>
    );<BR>
<BR>
    drawAccountGate(currentButtonState);<BR>
<BR>
    if (buttonReleased) {<BR>
      accountNotice[0] = '\0';<BR>
<BR>
      if (accountGateSelection == 0) {<BR>
        signupUsername[0] = '\0';<BR>
        signupPassword[0] = '\0';<BR>
        signupConfirmPassword[0] = '\0';<BR>
<BR>
        signupSelection = 0;<BR>
        signupJoystickReady = true;<BR>
<BR>
        state = ACCOUNT_SIGNUP;<BR>
      }<BR>
      else {<BR>
        loginUsername[0] = '\0';<BR>
        loginPassword[0] = '\0';<BR>
<BR>
        loginSelection = 0;<BR>
        loginJoystickReady = true;<BR>
<BR>
        state = ACCOUNT_LOGIN;<BR>
      }<BR>
    }<BR>
  }<BR>
<BR>
  // SIGN UP<BR>
<BR>
  else if (state == ACCOUNT_SIGNUP) {<BR>
    updateMenuSelection(<BR>
      signupSelection,<BR>
      4,<BR>
      signupJoystickReady<BR>
    );<BR>
<BR>
    drawAccountSignup(currentButtonState);<BR>
<BR>
    if (buttonReleased) {<BR>
      if (signupSelection == 0) {<BR>
        startAccountTextEntry(<BR>
          ACCOUNT_TEXT_SIGNUP_USERNAME,<BR>
          ACCOUNT_SIGNUP,<BR>
          "USERNAME"<BR>
        );<BR>
      }<BR>
      else if (signupSelection == 1) {<BR>
        startAccountTextEntry(<BR>
          ACCOUNT_TEXT_SIGNUP_PASSWORD,<BR>
          ACCOUNT_SIGNUP,<BR>
          "PASSWORD"<BR>
        );<BR>
      }<BR>
      else if (signupSelection == 2) {<BR>
        startAccountTextEntry(<BR>
          ACCOUNT_TEXT_SIGNUP_CONFIRM,<BR>
          ACCOUNT_SIGNUP,<BR>
          "CONFIRM PASS"<BR>
        );<BR>
      }<BR>
      else if (signupSelection == 3) {<BR>
        attemptAccountCreation();<BR>
      }<BR>
      else {<BR>
        state = ACCOUNT_GATE;<BR>
        accountGateJoystickReady = true;<BR>
      }<BR>
    }<BR>
  }<BR>
<BR>
  // LOG IN<BR>
<BR>
  else if (state == ACCOUNT_LOGIN) {<BR>
    updateMenuSelection(<BR>
      loginSelection,<BR>
      3,<BR>
      loginJoystickReady<BR>
    );<BR>
<BR>
    drawAccountLogin(currentButtonState);<BR>
<BR>
    if (buttonReleased) {<BR>
      if (loginSelection == 0) {<BR>
        startAccountTextEntry(<BR>
          ACCOUNT_TEXT_LOGIN_USERNAME,<BR>
          ACCOUNT_LOGIN,<BR>
          "USERNAME"<BR>
        );<BR>
      }<BR>
      else if (loginSelection == 1) {<BR>
        startAccountTextEntry(<BR>
          ACCOUNT_TEXT_LOGIN_PASSWORD,<BR>
          ACCOUNT_LOGIN,<BR>
          "PASSWORD"<BR>
        );<BR>
      }<BR>
      else if (loginSelection == 2) {<BR>
        attemptAccountLogin();<BR>
      }<BR>
      else {<BR>
        state = ACCOUNT_GATE;<BR>
        accountGateJoystickReady = true;<BR>
      }<BR>
    }<BR>
  }<BR>
<BR>
  // ON-SCREEN KEYBOARD<BR>
<BR>
  else if (state == ACCOUNT_TEXT_ENTRY) {<BR>
    int xVal = analogRead(joyX);<BR>
<BR>
    if (<BR>
      xVal > JOYSTICK_LOW &&<BR>
      xVal < JOYSTICK_HIGH<BR>
    ) {<BR>
      accountTextJoystickReady = true;<BR>
    }<BR>
<BR>
    if (accountTextJoystickReady) {<BR>
      if (xVal < JOYSTICK_LOW) {<BR>
        accountTextCharacter =<BR>
          (accountTextCharacter + 1) %<BR>
          ACCOUNT_TEXT_CHARACTER_COUNT;<BR>
<BR>
        accountTextJoystickReady = false;<BR>
      }<BR>
      else if (xVal > JOYSTICK_HIGH) {<BR>
        accountTextCharacter =<BR>
          accountTextCharacter == 0<BR>
          ? ACCOUNT_TEXT_CHARACTER_COUNT - 1<BR>
          : accountTextCharacter - 1;<BR>
<BR>
        accountTextJoystickReady = false;<BR>
      }<BR>
    }<BR>
<BR>
    drawAccountTextEntry();<BR>
<BR>
    if (buttonReleased) {<BR>
      if (accountTextCharacter == 39) {<BR>
        finishAccountTextEntry();<BR>
      }<BR>
      else if (accountTextCharacter == 38) {<BR>
        byte length =<BR>
          (byte)strlen(accountTextBuffer);<BR>
<BR>
        if (length > 0) {<BR>
          accountTextBuffer[length - 1] = '\0';<BR>
        }<BR>
      }<BR>
      else {<BR>
        const char characterSet[] =<BR>
          "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789_-";<BR>
<BR>
        byte length =<BR>
          (byte)strlen(accountTextBuffer);<BR>
<BR>
        if (length < ACCOUNT_INPUT_MAX_LENGTH) {<BR>
          accountTextBuffer[length] =<BR>
            characterSet[accountTextCharacter];<BR>
<BR>
          accountTextBuffer[length + 1] = '\0';<BR>
        }<BR>
      }<BR>
    }<BR>
  }<BR>
<BR>
  // ACCOUNT SETTINGS<BR>
<BR>
  else if (state == ACCOUNT_SETTINGS) {<BR>
    int xVal = analogRead(joyX);<BR>
<BR>
    if (<BR>
      xVal > JOYSTICK_LOW &&<BR>
      xVal < JOYSTICK_HIGH<BR>
    ) {<BR>
      accountSettingsPageJoystickReady = true;<BR>
    }<BR>
<BR>
    if (accountSettingsPageJoystickReady) {<BR>
      if (<BR>
        xVal < JOYSTICK_LOW ||<BR>
        xVal > JOYSTICK_HIGH<BR>
      ) {<BR>
        accountSettingsPage =<BR>
          accountSettingsPage == 0<BR>
          ? 1<BR>
          : 0;<BR>
<BR>
        accountSettingsSelection = 0;<BR>
        accountSettingsJoystickReady = true;<BR>
<BR>
        accountSettingsPageJoystickReady = false;<BR>
      }<BR>
    }<BR>
<BR>
    updateMenuSelection(<BR>
      accountSettingsSelection,<BR>
      2,<BR>
      accountSettingsJoystickReady<BR>
    );<BR>
<BR>
    drawAccountSettings(currentButtonState);<BR>
<BR>
    if (buttonReleased) {<BR>
      byte accountAction =<BR>
        (byte)(<BR>
          accountSettingsPage * 3 +<BR>
          accountSettingsSelection<BR>
        );<BR>
<BR>
      if (accountAction == 0) {<BR>
        startAccountTextEntry(<BR>
          ACCOUNT_TEXT_DISPLAY_NAME,<BR>
          ACCOUNT_SETTINGS,<BR>
          "DISPLAY NAME"<BR>
        );<BR>
      }<BR>
      else if (accountAction == 1) {<BR>
        startAccountTextEntry(<BR>
          ACCOUNT_TEXT_NEW_PASSWORD,<BR>
          ACCOUNT_SETTINGS,<BR>
          "NEW PASSWORD"<BR>
        );<BR>
      }<BR>
      else if (accountAction == 2) {<BR>
        state = ACCOUNT_INFO;<BR>
      }<BR>
      else if (<BR>
        accountAction == 3 ||<BR>
        accountAction == 4<BR>
      ) {<BR>
        returnToAccountGate();<BR>
      }<BR>
      else {<BR>
        settingsPage = 4;<BR>
        settingsSelection = 0;<BR>
        settingsJoystickReady = true;<BR>
        settingsPageJoystickReady = true;<BR>
<BR>
        state = SETTINGS;<BR>
      }<BR>
    }<BR>
  }<BR>
<BR>
  // ACCOUNT INFO<BR>
<BR>
  else if (state == ACCOUNT_INFO) {<BR>
    drawAccountInfo();<BR>
<BR>
    if (buttonReleased) {<BR>
      accountSettingsPage = 0;<BR>
      accountSettingsSelection = 2;<BR>
<BR>
      accountSettingsJoystickReady = true;<BR>
      accountSettingsPageJoystickReady = true;<BR>
<BR>
      state = ACCOUNT_SETTINGS;<BR>
    }<BR>
  }<BR>
<BR>
  // DEVELOPER SETTINGS<BR>
<BR>
  else if (state == DEVELOPER_SETTINGS) {<BR>
    updateMenuSelection(<BR>
      developerSettingsSelection,<BR>
      4,<BR>
      developerSettingsJoystickReady<BR>
    );<BR>
<BR>
    drawDeveloperSettings(currentButtonState);<BR>
<BR>
    if (buttonReleased) {<BR>
      if (developerSettingsSelection < 3) {<BR>
        applyDeveloperAction(<BR>
          (byte)developerSettingsSelection<BR>
        );<BR>
      }<BR>
      else if (developerSettingsSelection == 3) {<BR>
        developerResetSelection = 1;<BR>
        developerResetJoystickReady = true;<BR>
<BR>
        state = DEVELOPER_RESET_CONFIRM;<BR>
      }<BR>
      else {<BR>
        settingsPage = 4;<BR>
        settingsSelection = 1;<BR>
<BR>
        settingsJoystickReady = true;<BR>
        settingsPageJoystickReady = true;<BR>
<BR>
        state = SETTINGS;<BR>
      }<BR>
    }<BR>
  }<BR>
<BR>
  // DEVELOPER RESET CONFIRMATION<BR>
<BR>
  else if (state == DEVELOPER_RESET_CONFIRM) {<BR>
    updateMenuSelection(<BR>
      developerResetSelection,<BR>
      1,<BR>
      developerResetJoystickReady<BR>
    );<BR>
<BR>
    drawDeveloperResetConfirm(currentButtonState);<BR>
<BR>
    if (buttonReleased) {<BR>
      if (developerResetSelection == 0) {<BR>
        resetActiveAccountProgress();<BR>
      }<BR>
<BR>
      state = DEVELOPER_SETTINGS;<BR>
<BR>
      developerSettingsSelection = 3;<BR>
      developerSettingsJoystickReady = true;<BR>
    }<BR>
  }<BR>
<BR>
  // MAIN MENU<BR>
<BR>
  else if (state == START) {<BR>
    updateMenuSelection(<BR>
      startSelection,<BR>
      2,<BR>
      startJoystickReady<BR>
    );<BR>
<BR>
    drawMainMenu(currentButtonState);<BR>
<BR>
    if (buttonReleased) {<BR>
      if (startSelection == 0) {<BR>
        modeSelection = 0;<BR>
        modeJoystickReady = true;<BR>
<BR>
        state = MODE_SELECT;<BR>
      }<BR>
      else if (startSelection == 1) {<BR>
        gameMode = NORMAL_MODE;<BR>
        practiceMode = false;<BR>
<BR>
        state = TUTORIAL;<BR>
<BR>
        initTutorialStep(0);<BR>
      }<BR>
      else if (startSelection == 2) {<BR>
        settingsPage = 0;<BR>
        settingsSelection = 0;<BR>
<BR>
        settingsJoystickReady = true;<BR>
        settingsPageJoystickReady = true;<BR>
<BR>
        state = SETTINGS;<BR>
      }<BR>
    }<BR>
  }<BR>
<BR>
  // PLAY MODE SELECT<BR>
<BR>
  else if (state == MODE_SELECT) {<BR>
    updateMenuSelection(<BR>
      modeSelection,<BR>
      3,<BR>
      modeJoystickReady<BR>
    );<BR>
<BR>
    drawModeSelectMenu(currentButtonState);<BR>
<BR>
    if (buttonReleased) {<BR>
      if (modeSelection == 0) {<BR>
        startGameMode(NORMAL_MODE);<BR>
      }<BR>
      else if (modeSelection == 1) {<BR>
        worldMenuFromPlay = true;<BR>
<BR>
        worldPage = selectedWorld;<BR>
        worldSelection = 0;<BR>
        worldJoystickReady = true;<BR>
<BR>
        state = WORLD_MENU;<BR>
      }<BR>
      else if (modeSelection == 2) {<BR>
        startGameMode(ENDLESS_MODE);<BR>
      }<BR>
      else {<BR>
        startSelection = 0;<BR>
        startJoystickReady = true;<BR>
<BR>
        state = START;<BR>
      }<BR>
    }<BR>
  }<BR>
<BR>
  // SETTINGS<BR>
<BR>
  else if (state == SETTINGS) {<BR>
    int xVal = analogRead(joyX);<BR>
<BR>
    if (<BR>
      xVal > JOYSTICK_LOW &&<BR>
      xVal < JOYSTICK_HIGH<BR>
    ) {<BR>
      settingsPageJoystickReady = true;<BR>
    }<BR>
<BR>
    if (settingsPageJoystickReady) {<BR>
      if (xVal < JOYSTICK_LOW) {<BR>
        if (settingsPage < 4) {<BR>
          settingsPage++;<BR>
<BR>
          settingsSelection = 0;<BR>
          settingsJoystickReady = true;<BR>
        }<BR>
<BR>
        settingsPageJoystickReady = false;<BR>
      }<BR>
      else if (xVal > JOYSTICK_HIGH) {<BR>
        if (settingsPage > 0) {<BR>
          settingsPage--;<BR>
<BR>
          settingsSelection = 0;<BR>
          settingsJoystickReady = true;<BR>
        }<BR>
<BR>
        settingsPageJoystickReady = false;<BR>
      }<BR>
    }<BR>
<BR>
    int maximumSelection =<BR>
      (<BR>
        settingsPage == 0 ||<BR>
        settingsPage == 1 ||<BR>
        settingsPage == 4<BR>
      )<BR>
      ? 2<BR>
      : 1;<BR>
<BR>
    updateMenuSelection(<BR>
      settingsSelection,<BR>
      maximumSelection,<BR>
      settingsJoystickReady<BR>
    );<BR>
<BR>
    drawSettingsMenu(currentButtonState);<BR>
<BR>
    if (buttonReleased) {<BR>
      if (settingsPage == 0) {<BR>
        if (settingsSelection == 0) {<BR>
          difficultySelection = selectedDifficulty;<BR>
          difficultyJoystickReady = true;<BR>
<BR>
          state = DIFFICULTY_MENU;<BR>
        }<BR>
        else if (settingsSelection == 1) {<BR>
          worldPage = selectedWorld;<BR>
          worldSelection = 0;<BR>
          worldJoystickReady = true;<BR>
<BR>
          state = WORLD_MENU;<BR>
        }<BR>
        else if (settingsSelection == 2) {<BR>
          dailyPage = 0;<BR>
          dailyMenuSelection = 1;<BR>
          dailyMenuJoystickReady = true;<BR>
<BR>
          state = DAILY_MENU;<BR>
        }<BR>
      }<BR>
      else if (settingsPage == 1) {<BR>
        if (settingsSelection == 0) {<BR>
          achievementsPage = 0;<BR>
          achievementsJoystickReady = true;<BR>
<BR>
          state = ACHIEVEMENTS_MENU;<BR>
        }<BR>
        else if (settingsSelection == 1) {<BR>
          statisticsPage = 0;<BR>
          statisticsJoystickReady = true;<BR>
<BR>
          state = STATISTICS_MENU;<BR>
        }<BR>
        else if (settingsSelection == 2) {<BR>
          secretPage = 0;<BR>
          secretJoystickReady = true;<BR>
<BR>
          state = SECRET_MENU;<BR>
        }<BR>
      }<BR>
      else if (settingsPage == 2) {<BR>
        if (settingsSelection == 0) {<BR>
          snakeStylePage = selectedSnakeStyle / 2;<BR>
<BR>
          if (snakeStylePage > 4) {<BR>
            snakeStylePage = 4;<BR>
          }<BR>
<BR>
          snakeStyleSelection = selectedSnakeStyle % 2;<BR>
<BR>
          if (snakeStylePage == 4) {<BR>
            snakeStyleSelection = 0;<BR>
          }<BR>
<BR>
          accessoryCursor = equippedAccessory;<BR>
<BR>
          snakeStyleJoystickReady = true;<BR>
          snakeStylePageJoystickReady = true;<BR>
<BR>
          state = SNAKE_STYLE_MENU;<BR>
        }<BR>
        else if (settingsSelection == 1) {<BR>
          startSelection = 0;<BR>
          startJoystickReady = true;<BR>
<BR>
          settingsPage = 0;<BR>
          settingsSelection = 0;<BR>
<BR>
          state = START;<BR>
        }<BR>
      }<BR>
      else if (settingsPage == 3) {<BR>
        if (settingsSelection == 0) {<BR>
          state = MEDALS_MENU;<BR>
        }<BR>
        else {<BR>
          startSelection = 0;<BR>
          startJoystickReady = true;<BR>
<BR>
          settingsPage = 0;<BR>
          settingsSelection = 0;<BR>
<BR>
          state = START;<BR>
        }<BR>
      }<BR>
      else {<BR>
        if (settingsSelection == 0) {<BR>
          accountSettingsSelection = 0;<BR>
          accountSettingsPage = 0;<BR>
<BR>
          accountSettingsJoystickReady = true;<BR>
          accountSettingsPageJoystickReady = true;<BR>
<BR>
          accountNotice[0] = '\0';<BR>
<BR>
          state = ACCOUNT_SETTINGS;<BR>
        }<BR>
        else if (settingsSelection == 1) {<BR>
          developerSettingsSelection = 0;<BR>
          developerSettingsJoystickReady = true;<BR>
<BR>
          state = DEVELOPER_SETTINGS;<BR>
        }<BR>
        else {<BR>
          startSelection = 0;<BR>
          startJoystickReady = true;<BR>
<BR>
          settingsPage = 0;<BR>
          settingsSelection = 0;<BR>
<BR>
          state = START;<BR>
        }<BR>
      }<BR>
    }<BR>
  }<BR>
<BR>
  // WORLD SELECT<BR>
<BR>
  else if (state == WORLD_MENU) {<BR>
    updateMenuSelection(<BR>
      worldSelection,<BR>
      3,<BR>
      worldJoystickReady<BR>
    );<BR>
<BR>
    drawWorldMenu(currentButtonState);<BR>
<BR>
    if (buttonReleased) {<BR>
      if (worldSelection == 0) {<BR>
        if (isWorldUnlocked(worldPage)) {<BR>
          selectedWorld = worldPage;<BR>
<BR>
          EEPROM.update(<BR>
            EEPROM_WORLD_ADDRESS,<BR>
            selectedWorld<BR>
          );<BR>
<BR>
          if (worldMenuFromPlay) {<BR>
            worldMenuFromPlay = false;<BR>
<BR>
            startGameMode(WORLD_MODE);<BR>
          }<BR>
          else {<BR>
            settingsPage = 0;<BR>
            settingsSelection = 1;<BR>
<BR>
            settingsJoystickReady = true;<BR>
            settingsPageJoystickReady = true;<BR>
<BR>
            state = SETTINGS;<BR>
          }<BR>
        }<BR>
      }<BR>
      else if (worldSelection == 1) {<BR>
        worldPage =<BR>
          (worldPage == 0)<BR>
          ? 3<BR>
          : worldPage - 1;<BR>
<BR>
        worldJoystickReady = true;<BR>
      }<BR>
      else if (worldSelection == 2) {<BR>
        worldPage =<BR>
          (worldPage >= 3)<BR>
          ? 0<BR>
          : worldPage + 1;<BR>
<BR>
        worldJoystickReady = true;<BR>
      }<BR>
      else {<BR>
        if (worldMenuFromPlay) {<BR>
          worldMenuFromPlay = false;<BR>
<BR>
          modeSelection = 1;<BR>
          modeJoystickReady = true;<BR>
<BR>
          state = MODE_SELECT;<BR>
        }<BR>
        else {<BR>
          settingsPage = 0;<BR>
          settingsSelection = 1;<BR>
<BR>
          settingsJoystickReady = true;<BR>
          settingsPageJoystickReady = true;<BR>
<BR>
          state = SETTINGS;<BR>
        }<BR>
      }<BR>
    }<BR>
  }<BR>
<BR>
  // DAILY CHALLENGES MENU<BR>
<BR>
  else if (state == DAILY_MENU) {<BR>
    updateMenuSelection(<BR>
      dailyMenuSelection,<BR>
      2,<BR>
      dailyMenuJoystickReady<BR>
    );<BR>
<BR>
    drawDailyChallengesScreen(currentButtonState);<BR>
<BR>
    if (buttonReleased) {<BR>
      if (dailyMenuSelection == 0) {<BR>
        dailyPage =<BR>
          (dailyPage == 0)<BR>
          ? 2<BR>
          : dailyPage - 1;<BR>
<BR>
        dailyMenuJoystickReady = true;<BR>
      }<BR>
      else if (dailyMenuSelection == 1) {<BR>
        dailyPage =<BR>
          (dailyPage >= 2)<BR>
          ? 0<BR>
          : dailyPage + 1;<BR>
<BR>
        dailyMenuJoystickReady = true;<BR>
      }<BR>
      else {<BR>
        settingsPage = 0;<BR>
        settingsSelection = 2;<BR>
<BR>
        settingsJoystickReady = true;<BR>
        settingsPageJoystickReady = true;<BR>
<BR>
        state = SETTINGS;<BR>
      }<BR>
    }<BR>
  }<BR>
<BR>
  // DIFFICULTY MENU<BR>
<BR>
  else if (state == DIFFICULTY_MENU) {<BR>
    updateMenuSelection(<BR>
      difficultySelection,<BR>
      3,<BR>
      difficultyJoystickReady<BR>
    );<BR>
<BR>
    drawDifficultyMenu(currentButtonState);<BR>
<BR>
    if (buttonReleased) {<BR>
      if (<BR>
        difficultySelection >= 0 &&<BR>
        difficultySelection <= 3<BR>
      ) {<BR>
        selectedDifficulty = difficultySelection;<BR>
      }<BR>
<BR>
      settingsPage = 0;<BR>
      settingsSelection = 0;<BR>
<BR>
      settingsJoystickReady = true;<BR>
      settingsPageJoystickReady = true;<BR>
<BR>
      state = SETTINGS;<BR>
    }<BR>
  }<BR>
<BR>
  // ACHIEVEMENTS MENU<BR>
<BR>
  else if (state == ACHIEVEMENTS_MENU) {<BR>
    int xVal = analogRead(joyX);<BR>
<BR>
    if (<BR>
      xVal > JOYSTICK_LOW &&<BR>
      xVal < JOYSTICK_HIGH<BR>
    ) {<BR>
      achievementsJoystickReady = true;<BR>
    }<BR>
<BR>
    if (achievementsJoystickReady) {<BR>
      if (xVal < JOYSTICK_LOW) {<BR>
        if (<BR>
          achievementsPage <<BR>
          TOTAL_ACHIEVEMENT_PAGES - 1<BR>
        ) {<BR>
          achievementsPage++;<BR>
        }<BR>
<BR>
        achievementsJoystickReady = false;<BR>
      }<BR>
      else if (xVal > JOYSTICK_HIGH) {<BR>
        if (achievementsPage > 0) {<BR>
          achievementsPage--;<BR>
        }<BR>
<BR>
        achievementsJoystickReady = false;<BR>
      }<BR>
    }<BR>
<BR>
    drawAchievementsScreen(<BR>
      currentButtonState,<BR>
      achievementsPage<BR>
    );<BR>
<BR>
    if (buttonReleased) {<BR>
      settingsPage = 1;<BR>
      settingsSelection = 0;<BR>
<BR>
      settingsJoystickReady = true;<BR>
      settingsPageJoystickReady = true;<BR>
<BR>
      state = SETTINGS;<BR>
    }<BR>
  }<BR>
<BR>
  // STATISTICS MENU<BR>
<BR>
  else if (state == STATISTICS_MENU) {<BR>
    int xVal = analogRead(joyX);<BR>
<BR>
    if (<BR>
      xVal > JOYSTICK_LOW &&<BR>
      xVal < JOYSTICK_HIGH<BR>
    ) {<BR>
      statisticsJoystickReady = true;<BR>
    }<BR>
<BR>
    if (statisticsJoystickReady) {<BR>
      if (xVal < JOYSTICK_LOW) {<BR>
        if (statisticsPage == 0) {<BR>
          statisticsPage = 1;<BR>
        }<BR>
<BR>
        statisticsJoystickReady = false;<BR>
      }<BR>
      else if (xVal > JOYSTICK_HIGH) {<BR>
        if (statisticsPage == 1) {<BR>
          statisticsPage = 0;<BR>
        }<BR>
<BR>
        statisticsJoystickReady = false;<BR>
      }<BR>
    }<BR>
<BR>
    drawStatisticsScreen(currentButtonState);<BR>
<BR>
    if (buttonReleased) {<BR>
      settingsPage = 1;<BR>
      settingsSelection = 1;<BR>
<BR>
      settingsJoystickReady = true;<BR>
      settingsPageJoystickReady = true;<BR>
<BR>
      statisticsPage = 0;<BR>
<BR>
      state = SETTINGS;<BR>
    }<BR>
  }<BR>
<BR>
  // SNAKE STYLE MENU<BR>
<BR>
  else if (state == SNAKE_STYLE_MENU) {<BR>
    int xVal = analogRead(joyX);<BR>
<BR>
    if (<BR>
      xVal > JOYSTICK_LOW &&<BR>
      xVal < JOYSTICK_HIGH<BR>
    ) {<BR>
      snakeStylePageJoystickReady = true;<BR>
    }<BR>
<BR>
    if (snakeStylePage == 5) {<BR>
      if (snakeStylePageJoystickReady) {<BR>
        if (xVal < JOYSTICK_LOW) {<BR>
          accessoryCursor =<BR>
            (accessoryCursor >= 6)<BR>
            ? 0<BR>
            : accessoryCursor + 1;<BR>
<BR>
          snakeStylePageJoystickReady = false;<BR>
        }<BR>
        else if (xVal > JOYSTICK_HIGH) {<BR>
          accessoryCursor =<BR>
            (accessoryCursor == 0)<BR>
            ? 6<BR>
            : accessoryCursor - 1;<BR>
<BR>
          snakeStylePageJoystickReady = false;<BR>
        }<BR>
      }<BR>
    }<BR>
    else if (snakeStylePageJoystickReady) {<BR>
      if (xVal < JOYSTICK_LOW) {<BR>
        snakeStylePage =<BR>
          snakeStylePage >= 5<BR>
          ? 0<BR>
          : snakeStylePage + 1;<BR>
<BR>
        snakeStyleSelection = 0;<BR>
<BR>
        snakeStyleJoystickReady = true;<BR>
        snakeStylePageJoystickReady = false;<BR>
      }<BR>
      else if (xVal > JOYSTICK_HIGH) {<BR>
        snakeStylePage =<BR>
          snakeStylePage == 0<BR>
          ? 5<BR>
          : snakeStylePage - 1;<BR>
<BR>
        snakeStyleSelection = 0;<BR>
<BR>
        snakeStyleJoystickReady = true;<BR>
        snakeStylePageJoystickReady = false;<BR>
      }<BR>
    }<BR>
<BR>
    if (snakeStylePage != 5) {<BR>
      updateMenuSelection(<BR>
        snakeStyleSelection,<BR>
        snakeStylePage == 4 ? 0 : 1,<BR>
        snakeStyleJoystickReady<BR>
      );<BR>
    }<BR>
<BR>
    drawSnakeStyleMenu(currentButtonState);<BR>
<BR>
    if (buttonReleased) {<BR>
      if (snakeStylePage == 5) {<BR>
        if (accessoryCursor == 6) {<BR>
          snakeStylePage = selectedSnakeStyle / 2;<BR>
<BR>
          if (snakeStylePage > 4) {<BR>
            snakeStylePage = 4;<BR>
          }<BR>
<BR>
          snakeStyleSelection =<BR>
            selectedSnakeStyle % 2;<BR>
<BR>
          if (snakeStylePage == 4) {<BR>
            snakeStyleSelection = 0;<BR>
          }<BR>
<BR>
          snakeStylePageJoystickReady = true;<BR>
          snakeStyleJoystickReady = true;<BR>
        }<BR>
        else if (isAccessoryUnlocked(accessoryCursor)) {<BR>
          equippedAccessory = accessoryCursor;<BR>
<BR>
          saveFeatureProgress();<BR>
<BR>
          startStatusToast("ACCESSORY EQUIPPED");<BR>
<BR>
          settingsPage = 2;<BR>
          settingsSelection = 0;<BR>
<BR>
          settingsJoystickReady = true;<BR>
          settingsPageJoystickReady = true;<BR>
<BR>
          state = SETTINGS;<BR>
        }<BR>
        else {<BR>
          startStatusToast("ACCESSORY LOCKED");<BR>
        }<BR>
      }<BR>
      else {<BR>
        byte chosenStyle =<BR>
          (byte)(snakeStylePage * 2 + snakeStyleSelection);<BR>
<BR>
        if (isSnakeSkinUnlocked(chosenStyle)) {<BR>
          selectedSnakeStyle = chosenStyle;<BR>
<BR>
          saveSelectedSnakeStyle();<BR>
<BR>
          startStatusToast("SKIN SAVED!");<BR>
<BR>
          settingsPage = 2;<BR>
          settingsSelection = 0;<BR>
<BR>
          settingsJoystickReady = true;<BR>
          settingsPageJoystickReady = true;<BR>
<BR>
          state = SETTINGS;<BR>
        }<BR>
      }<BR>
    }<BR>
  }<BR>
<BR>
  // SECRET QUEST MENU<BR>
<BR>
  else if (state == SECRET_MENU) {<BR>
    int xVal = analogRead(joyX);<BR>
<BR>
    if (<BR>
      xVal > JOYSTICK_LOW &&<BR>
      xVal < JOYSTICK_HIGH<BR>
    ) {<BR>
      secretJoystickReady = true;<BR>
    }<BR>
<BR>
    if (secretJoystickReady) {<BR>
      if (xVal < JOYSTICK_LOW) {<BR>
        secretPage =<BR>
          (secretPage >= 2)<BR>
          ? 0<BR>
          : secretPage + 1;<BR>
<BR>
        secretJoystickReady = false;<BR>
      }<BR>
      else if (xVal > JOYSTICK_HIGH) {<BR>
        secretPage =<BR>
          (secretPage == 0)<BR>
          ? 2<BR>
          : secretPage - 1;<BR>
<BR>
        secretJoystickReady = false;<BR>
      }<BR>
    }<BR>
<BR>
    drawSecretChallengesScreen(currentButtonState);<BR>
<BR>
    if (buttonReleased) {<BR>
      settingsPage = 1;<BR>
      settingsSelection = 2;<BR>
<BR>
      settingsJoystickReady = true;<BR>
      settingsPageJoystickReady = true;<BR>
<BR>
      state = SETTINGS;<BR>
    }<BR>
  }<BR>
<BR>
  // MEDALS MENU<BR>
<BR>
  else if (state == MEDALS_MENU) {<BR>
    drawMedalsScreen();<BR>
<BR>
    if (buttonReleased) {<BR>
      settingsPage = 3;<BR>
      settingsSelection = 0;<BR>
<BR>
      settingsJoystickReady = true;<BR>
      settingsPageJoystickReady = true;<BR>
<BR>
      state = SETTINGS;<BR>
    }<BR>
  }<BR>
<BR>
  // TUTORIAL<BR>
<BR>
  else if (state == TUTORIAL) {<BR>
    handleTutorial(<BR>
      buttonPressed,<BR>
      buttonReleased,<BR>
      currentButtonState<BR>
    );<BR>
  }<BR>
<BR>
  // GAMEPLAY<BR>
<BR>
  else if (state == PLAYING) {<BR>
    if (buttonPressed) {<BR>
      returnState = PLAYING;<BR>
<BR>
      pauseSelection = 0;<BR>
      pauseJoystickReady = true;<BR>
<BR>
      state = PAUSED;<BR>
<BR>
      if (<BR>
        gameMode == WORLD_MODE &&<BR>
        selectedWorld == 3<BR>
      ) {<BR>
        meteorPauseStarted = millis();<BR>
        meteorClockPaused = true;<BR>
      }<BR>
<BR>
      pauseEnteredLow = true;<BR>
<BR>
      delay(200);<BR>
<BR>
      return;<BR>
    }<BR>
<BR>
    updateTimedEffects();<BR>
    updateComboTimeout();<BR>
    updateWorldBoss();<BR>
    updateMeteorShower();<BR>
    updateJoystick();<BR>
<BR>
    int currentInterval =<BR>
      getMovementInterval();<BR>
<BR>
    unsigned long currentMillis =<BR>
      millis();<BR>
<BR>
    if (<BR>
      currentMillis - lastMoveTime >=<BR>
      (unsigned long)currentInterval<BR>
    ) {<BR>
      lastMoveTime = currentMillis;<BR>
<BR>
      dirX = nextDirX;<BR>
      dirY = nextDirY;<BR>
<BR>
      for (<BR>
        int i = snakeLength - 1;<BR>
        i > 0;<BR>
        i--<BR>
      ) {<BR>
        snakeX[i] = snakeX[i - 1];<BR>
        snakeY[i] = snakeY[i - 1];<BR>
      }<BR>
<BR>
      snakeX[0] += dirX;<BR>
      snakeY[0] += dirY;<BR>
<BR>
      bool collision =<BR>
        snakeHeadHitsWall(10) ||<BR>
        snakeHeadHitsBody() ||<BR>
        snakeHeadHitsWorldObstacle() ||<BR>
        snakeHeadHitsBossAttack() ||<BR>
        snakeHeadHitsMeteor();<BR>
<BR>
      bool collisionReset = false;<BR>
<BR>
      if (collision && practiceMode) {<BR>
        resetSnakeToCenter();<BR>
        collisionReset = true;<BR>
      }<BR>
      else if (collision && shieldActive) {<BR>
        shieldActive = false;<BR>
<BR>
        if (<BR>
          bossAttackState == 2 &&<BR>
          snakeHeadHitsBossAttack()<BR>
        ) {<BR>
          bossAttackState = 0;<BR>
          nextBossAttackAt = millis() + 3500UL;<BR>
        }<BR>
<BR>
        startStatusToast("SHIELD BLOCKED!");<BR>
<BR>
        spawnParticleBurst(<BR>
          snakeX[0] + SNAKE_SEGMENT_SIZE / 2,<BR>
          snakeY[0] + SNAKE_SEGMENT_SIZE / 2,<BR>
          10<BR>
        );<BR>
<BR>
        resetSnakeToCenter();<BR>
<BR>
        collisionReset = true;<BR>
      }<BR>
      else if (collision && !practiceMode) {<BR>
        playCrashAnimation();<BR>
<BR>
        resultAnimationFrame = 0;<BR>
        resultAnimationTimer = millis();<BR>
<BR>
        state = GAMEOVER;<BR>
<BR>
        return;<BR>
      }<BR>
<BR>
      if (<BR>
        !collisionReset &&<BR>
        snakeHeadTouchesFood()<BR>
      ) {<BR>
        eatAnimationX =<BR>
          snakeX[0] +<BR>
          (SNAKE_SEGMENT_SIZE / 2);<BR>
<BR>
        eatAnimationY =<BR>
          snakeY[0] +<BR>
          (SNAKE_SEGMENT_SIZE / 2);<BR>
<BR>
        eatAnimationStart = millis();<BR>
        eatAnimationActive = true;<BR>
<BR>
        if (snakeLength < MAX_SNAKE_LENGTH) {<BR>
          snakeLength++;<BR>
        }<BR>
<BR>
        processFoodScore();<BR>
<BR>
        if (<BR>
          gameMode == WORLD_MODE &&<BR>
          state == VICTORY<BR>
        ) {<BR>
          return;<BR>
        }<BR>
<BR>
        if (<BR>
          gameMode == NORMAL_MODE &&<BR>
          !practiceMode &&<BR>
          score >= DIFFICULTY_CLEAR_SCORE<BR>
        ) {<BR>
          markDifficultyBeaten();<BR>
<BR>
          resultAnimationFrame = 0;<BR>
          resultAnimationTimer = millis();<BR>
          fireworksTimer = millis();<BR>
<BR>
          state = VICTORY;<BR>
<BR>
          return;<BR>
        }<BR>
<BR>
        spawnFood(true);<BR>
<BR>
        if (<BR>
          !powerUpActiveOnBoard &&<BR>
          random(100) < getPowerUpDropChance()<BR>
        ) {<BR>
          spawnPowerUp();<BR>
        }<BR>
      }<BR>
      else if (<BR>
        !collisionReset &&<BR>
        snakeHeadTouchesPowerUp()<BR>
      ) {<BR>
        collectPowerUp();<BR>
      }<BR>
    }<BR>
<BR>
    display.clearDisplay();<BR>
<BR>
    drawGameHud();<BR>
    drawWorldBorder();<BR>
    drawWorldObstacles();<BR>
    drawWorldBoss();<BR>
    drawMeteorShower();<BR>
    drawFood();<BR>
    drawPowerUp();<BR>
    drawSnake();<BR>
    drawParticles();<BR>
    drawEatAnimation();<BR>
    drawFloatingMessages();<BR>
<BR>
    display.display();<BR>
  }<BR>
<BR>
  // PAUSE MENU<BR>
<BR>
  else if (state == PAUSED) {<BR>
    bool inGame =<BR>
      (returnState == PLAYING);<BR>
<BR>
    bool inTutorial =<BR>
      (returnState == TUTORIAL);<BR>
<BR>
    int maximumPauseSelection =<BR>
      (inTutorial || (inGame && practiceMode))<BR>
      ? 1<BR>
      : 2;<BR>
<BR>
    updateMenuSelection(<BR>
      pauseSelection,<BR>
      maximumPauseSelection,<BR>
      pauseJoystickReady<BR>
    );<BR>
<BR>
    drawPauseMenu(<BR>
      inGame,<BR>
      currentButtonState<BR>
    );<BR>
<BR>
    if (pauseEnteredLow) {<BR>
      if (currentButtonState == HIGH) {<BR>
        pauseEnteredLow = false;<BR>
      }<BR>
    }<BR>
    else if (buttonReleased) {<BR>
      if (pauseSelection == 0) {<BR>
        if (meteorClockPaused) {<BR>
          unsigned long pauseDuration =<BR>
            millis() - meteorPauseStarted;<BR>
<BR>
          if (meteorState != 0) {<BR>
            meteorStateStart += pauseDuration;<BR>
          }<BR>
<BR>
          if (nextMeteorAt != 0) {<BR>
            nextMeteorAt += pauseDuration;<BR>
          }<BR>
<BR>
          meteorClockPaused = false;<BR>
          meteorPauseStarted = 0;<BR>
        }<BR>
<BR>
        state = returnState;<BR>
        lastMoveTime = millis();<BR>
      }<BR>
      else if (pauseSelection == 1) {<BR>
        if (inTutorial) {<BR>
          startSelection = 0;<BR>
          startJoystickReady = true;<BR>
<BR>
          state = START;<BR>
        }<BR>
        else if (practiceMode && inGame) {<BR>
          practiceMode = false;<BR>
<BR>
          startSelection = 0;<BR>
          startJoystickReady = true;<BR>
<BR>
          state = START;<BR>
        }<BR>
        else {<BR>
          updateHighScore();<BR>
<BR>
          practiceMode = false;<BR>
<BR>
          startSelection = 0;<BR>
          startJoystickReady = true;<BR>
<BR>
          state = START;<BR>
        }<BR>
      }<BR>
      else if (pauseSelection == 2) {<BR>
        gameMode = NORMAL_MODE;<BR>
        practiceMode = true;<BR>
<BR>
        resetGame(false);<BR>
<BR>
        state = PLAYING;<BR>
      }<BR>
<BR>
      pauseSelection = 0;<BR>
    }<BR>
  }<BR>
<BR>
  // GAME OVER<BR>
<BR>
  else if (state == GAMEOVER) {<BR>
    updateHighScore();<BR>
<BR>
    display.clearDisplay();<BR>
<BR>
    display.drawRoundRect(<BR>
      1, 1,<BR>
      126, 62,<BR>
      5,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    display.setTextSize(1);<BR>
    display.setTextColor(SSD1306_WHITE);<BR>
<BR>
    drawCenteredText(<BR>
      gameMode == WORLD_MODE<BR>
      ? "WORLD RUN OVER"<BR>
      : (<BR>
        gameMode == ENDLESS_MODE<BR>
        ? "ENDLESS OVER"<BR>
        : "RUN TERMINATED"<BR>
      ),<BR>
      5<BR>
    );<BR>
<BR>
    display.drawFastHLine(<BR>
      10,<BR>
      15,<BR>
      108,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    drawGameOverAnimation();<BR>
<BR>
    display.drawRoundRect(<BR>
      25, 34,<BR>
      78, 15,<BR>
      3,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    display.setCursor(31, 36);<BR>
    display.print("SCORE ");<BR>
    display.print(score);<BR>
<BR>
    display.setCursor(31, 43);<BR>
    display.print("FOOD ");<BR>
    display.print(foodsEatenThisRun);<BR>
<BR>
    display.setCursor(8, 53);<BR>
    display.print(<BR>
      newRecordThisRun<BR>
      ? "NEW RECORD!"<BR>
      : "TRY AGAIN"<BR>
    );<BR>
<BR>
    if (currentButtonState == HIGH) {<BR>
      display.fillRoundRect(72, 52, 48, 9, 2, SSD1306_WHITE);<BR>
      display.setTextColor(SSD1306_BLACK);<BR>
    }<BR>
    else {<BR>
      display.drawRoundRect(72, 52, 48, 9, 2, SSD1306_WHITE);<BR>
      display.setTextColor(SSD1306_WHITE);<BR>
    }<BR>
<BR>
    drawCenteredTextInBox(<BR>
      "MENU",<BR>
      53,<BR>
      72,<BR>
      48<BR>
    );<BR>
<BR>
    display.setTextColor(SSD1306_WHITE);<BR>
    display.display();<BR>
<BR>
    if (buttonReleased) {<BR>
      practiceMode = false;<BR>
<BR>
      startSelection = 0;<BR>
      startJoystickReady = true;<BR>
<BR>
      state = START;<BR>
    }<BR>
  }<BR>
<BR>
  // VICTORY<BR>
<BR>
  else if (state == VICTORY) {<BR>
    updateHighScore();<BR>
<BR>
    display.clearDisplay();<BR>
<BR>
    display.drawRoundRect(<BR>
      1, 1,<BR>
      126, 62,<BR>
      5,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    display.setTextSize(1);<BR>
    display.setTextColor(SSD1306_WHITE);<BR>
<BR>
    drawCenteredText(<BR>
      gameMode == WORLD_MODE<BR>
      ? "BOSS DEFEATED"<BR>
      : "STAGE CLEAR!",<BR>
      5<BR>
    );<BR>
<BR>
    display.drawFastHLine(<BR>
      10, 15,<BR>
      108,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    drawVictoryFireworks();<BR>
<BR>
    display.drawRoundRect(<BR>
      25, 34,<BR>
      78, 15,<BR>
      3,<BR>
      SSD1306_WHITE<BR>
    );<BR>
<BR>
    display.setCursor(31, 36);<BR>
    display.print("SCORE ");<BR>
    display.print(score);<BR>
<BR>
    display.setCursor(31, 43);<BR>
    display.print("FOOD ");<BR>
    display.print(foodsEatenThisRun);<BR>
<BR>
    if (<BR>
      gameMode == WORLD_MODE &&<BR>
      allWorldsCompleted()<BR>
    ) {<BR>
      display.setCursor(8, 53);<BR>
      display.print("MASTER OF WORLDS");<BR>
    }<BR>
    else if (gameMode == WORLD_MODE) {<BR>
      display.setCursor(8, 53);<BR>
      display.print("WORLD CLEARED!");<BR>
    }<BR>
    else if (<BR>
      gameMode == ENDLESS_MODE &&<BR>
      newRecordThisRun<BR>
    ) {<BR>
      display.setCursor(8, 53);<BR>
      display.print("ENDLESS RECORD!");<BR>
    }<BR>
    else if (allAchievementsUnlocked()) {<BR>
      display.setCursor(8, 53);<BR>
      display.print("CHAMPION!");<BR>
    }<BR>
    else if (newRecordThisRun) {<BR>
      display.setCursor(8, 53);<BR>
      display.print("NEW RECORD!");<BR>
    }<BR>
    else {<BR>
      display.setCursor(8, 53);<BR>
      display.print("GREAT RUN!");<BR>
    }<BR>
<BR>
    if (currentButtonState == HIGH) {<BR>
      display.fillRoundRect(72, 52, 48, 9, 2, SSD1306_WHITE);<BR>
      display.setTextColor(SSD1306_BLACK);<BR>
    }<BR>
    else {<BR>
      display.drawRoundRect(72, 52, 48, 9, 2, SSD1306_WHITE);<BR>
      display.setTextColor(SSD1306_WHITE);<BR>
    }<BR>
<BR>
    drawCenteredTextInBox(<BR>
      "MENU",<BR>
      53,<BR>
      72,<BR>
      48<BR>
    );<BR>
<BR>
    display.setTextColor(SSD1306_WHITE);<BR>
    display.display();<BR>
<BR>
    if (buttonReleased) {<BR>
      practiceMode = false;<BR>
<BR>
      startSelection = 0;<BR>
      startJoystickReady = true;<BR>
<BR>
      state = START;<BR>
    }<BR>
  }<BR>
}<BR>