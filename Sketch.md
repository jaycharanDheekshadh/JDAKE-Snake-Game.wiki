
//========================================================================================================================
//                          JDAKE SNAKE GAME                                                                             |
//                                                                                           |
//                                                                                                       |
//                                                                    |
//                             V1.1 ULTRA                                                                                |
//                  Contains Arduino MEGA, OLED, Joystick                                                                |
//Connections:                                                                                                           |
//OLED- GND-GND, VDD-3.3V, SCK-Pin 21(SCL),SDA-Pin 20(SDA)                                                               |
//Joystick- GND-GND, +5V-5V, VRX-A0, VRY-A1, SW-Pin 2                                                                    |
//                     OLED product code- GM009605v4.3                                                                   |
//IMPORTANT:                                                                                                             |
//*The input of the joystick is not inverted, just change the direction of the joystick to get the perfect angle         |
//*If the game is cramped then thats a bug too, report it                                                                |
//*Arduino MEGA is used, If you use any other boards, it may most likely more bugs occur because of low memory           |
//*EEPROM storage is used, Don't worry about loosing progress. your progress is saved including skins                    |                                                            |
//========================================================================================================================        |
#include <Wire.h>
#include <EEPROM.h>
#include <stdio.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET -1
Adafruit_SSD1306 display(
  SCREEN_WIDTH,
  SCREEN_HEIGHT,
  &Wire,
  OLED_RESET
);
const int joyX = A0;
const int joyY = A1;
const int joyButton = 2;
#define JOYSTICK_LOW 350
#define JOYSTICK_HIGH 650
//EEPROM Storages
#define EEPROM_MAGIC_ADDRESS 0
#define EEPROM_ACHIEVEMENTS_ADDRESS 1
#define EEPROM_HIGH_SCORE_ADDRESS 2
#define EEPROM_FOODS_ADDRESS 10
#define EEPROM_POWERUPS_ADDRESS 14
#define EEPROM_GAMES_ADDRESS 16
#define EEPROM_BEST_COMBO_ADDRESS 18
#define EEPROM_SNAKE_STYLE_ADDRESS 19
#define EEPROM_BONUS_ADDRESS 20
#define EEPROM_DIFFICULTY_CLEAR_ADDRESS 22
#define EEPROM_DIFFICULTY_CLEAR_MAGIC_ADDRESS 23
#define EEPROM_DIFFICULTY_CLEAR_MAGIC 0xD7
#define EEPROM_WORLD_ADDRESS 24
#define EEPROM_DAILY_MAGIC_ADDRESS 25
#define EEPROM_DAILY_ELAPSED_ADDRESS 26
#define EEPROM_DAILY_FOODS_ADDRESS 30
#define EEPROM_DAILY_POWERUPS_ADDRESS 31
#define EEPROM_DAILY_COMBO_TIER_ADDRESS 32
#define EEPROM_DAILY_COMPLETED_ADDRESS 33
#define EEPROM_PROGRESSION_MAGIC_ADDRESS 34
#define EEPROM_WORLD_CLEAR_ADDRESS 35
#define EEPROM_SECRET_FLAGS_ADDRESS 36
#define EEPROM_ENDLESS_HIGHSCORE_ADDRESS 37
#define EEPROM_FEATURE_MAGIC_ADDRESS 50
#define EEPROM_MEDAL_FLAGS_ADDRESS 51
#define EEPROM_EQUIPPED_ACCESSORY_ADDRESS 52
#define EEPROM_SNAKE_STYLE_BACKUP_ADDRESS 53
#define EEPROM_SNAKE_STYLE_CHECK_ADDRESS 54
#define EEPROM_SNAKE_STYLE_CHECK_SEED 0xA7
#define EEPROM_FEATURE_MAGIC 0xC3
#define EEPROM_PROGRESSION_MAGIC 0x9B
#define EEPROM_DAILY_MAGIC 0xB6
#define EEPROM_MAGIC 0x4D
//MENU, IN-GAME, TUTTORIAL AND SETTINGS READ
#define JDAKE_PERSONAL_UNLOCKS 0
#define MAX_SNAKE_LENGTH 50
#define SNAKE_SEGMENT_SIZE 4
#define FOOD_SIZE 3
#define POWERUP_HITBOX_SIZE 8
#define DIFFICULTY_CLEAR_SCORE 100
#define MAX_SCORE 32767
#define BASE_POWERUP_DROP_CHANCE 40
#define DAILY_CHALLENGE_PERIOD_MS 86400000UL
#define WORLD_COUNT 4
#define TOTAL_ACHIEVEMENTS 9
#define TOTAL_ACHIEVEMENT_PAGES 9
const char *difficultyNames[4] = {
  "EASY",
  "NORMAL",
  "HARD",
  "EXTREME"
};
const char *worldNames[WORLD_COUNT] = {
  "JUNGLE RUINS",
  "DESERT",
  "NEON CITY",
  "SPACE"
};
const unsigned long baseIntervals[4] = {
  320, 250, 180, 150
};
const unsigned long minimumIntervals[4] = {
  220, 130, 90, 90
};
enum GameMode {
  NORMAL_MODE,
  WORLD_MODE,
  ENDLESS_MODE
};
GameMode gameMode = NORMAL_MODE;

enum GameState {
  START,
  MODE_SELECT,
  SECRET_MENU,
  PLAYING,
  TUTORIAL,
  PAUSED,
  GAMEOVER,
  VICTORY,
  SETTINGS,
  DIFFICULTY_MENU,
  ACHIEVEMENTS_MENU,
  STATISTICS_MENU,
  SNAKE_STYLE_MENU,
  WORLD_MENU,
  DAILY_MENU,
  MEDALS_MENU
};
GameState state = START;
GameState returnState = START;
int snakeX[MAX_SNAKE_LENGTH];
int snakeY[MAX_SNAKE_LENGTH];
int snakeLength = 4;
int dirX = 4;
int dirY = 0;
int nextDirX = 4;
int nextDirY = 0;
bool directionLocked = false;
int score = 0;
int selectedDifficulty = 1;
int selectedSnakeStyle = 0;
bool snakeStyleStorageReady = false;
byte selectedWorld = 0;
bool practiceMode = false;
bool newRecordThisRun = false;
int foodsEatenThisRun = 0;
int currentLevel = 1;
int comboCount = 0;
int comboMultiplier = 1;
unsigned long comboTimer = 0;
unsigned long lastMoveTime = 0;
int foodX = 40;
int foodY = 32;
int foodType = 0;
unsigned long foodAnimationTimer = 0;
enum PowerUpType {
  SHIELD,
  SLOW_MOTION,
  DOUBLE_POINTS
};
int powerUpX = 0;
int powerUpY = 0;
PowerUpType powerUpType = SHIELD;
bool powerUpActiveOnBoard = false;
bool shieldActive = false;
bool slowMotionActive = false;
bool doublePointsActive = false;
unsigned long powerUpSpawnTime = 0;
unsigned long powerUpEffectStart = 0;
const unsigned long POWERUP_BOARD_DURATION = 9000;
const unsigned long POWERUP_EFFECT_DURATION = 8000;
unsigned long lifetimeFoods = 0;
unsigned int lifetimePowerUps = 0;
unsigned int gamesPlayed = 0;
unsigned int bonusRewards = 0;
byte bestCombo = 0;
byte dailyFoodsProgress = 0;       // Goal: 20 foods
byte dailyPowerUpsProgress = 0;    // Goal: 3 power-ups
byte dailyBestComboTier = 0;       // Goal: combo tier 3
byte dailyCompletedFlags = 0;      // Bits 0, 1 and 2 unlock the temporary skins
unsigned long dailyElapsedMs = 0;
unsigned long dailyLastTickMillis = 0;
unsigned long dailyLastSaveMillis = 0;
byte achievementFlags = 0;
byte difficultyClearFlags = 0;
byte worldCompletionFlags = 0;
byte secretChallengeFlags = 0;
byte survivalMedalFlags = 0; // Bit 0 bronze, bit 1 silver, bit 2 gold.
byte equippedAccessory = 0;  // 0 none, 1 crown, 2 horns, 3 helmet, 4 antenna, 5 halo.
byte accessoryCursor = 0;

int modeSelection = 0;
bool modeJoystickReady = true;
bool worldMenuFromPlay = false;
byte secretPage = 0;
bool secretJoystickReady = true;

const byte BOSS_MAX_HEALTH = 8;
bool bossActive = false;
bool bossEncounterStarted = false;
byte bossHealth = BOSS_MAX_HEALTH;
byte bossAttackState = 0; // 0 idle, 1 warning, 2 active
int bossAttackY = 32;
unsigned long bossAttackStart = 0;
unsigned long nextBossAttackAt = 0;

bool bossHitThisFrame = false;
//ACHIVEMENTS READ
const char *achievementNames[TOTAL_ACHIEVEMENTS] = {
  "FIRST FOOD",
  "FOOD MASTER",
  "SCORE 50",
  "SCORE 100",
  "POWER USER",
  "COMBO MASTER",
  "LEVEL 10",
  "VETERAN",
  "BEAT THE GAME"
};
int startSelection = 0;
int settingsSelection = 0;
int difficultySelection = 1;
int pauseSelection = 0;
int snakeStyleSelection = 0;
int worldSelection = 0;
byte worldPage = 0;
byte dailyPage = 0;
int dailyMenuSelection = 0;
byte snakeStylePage = 0;
byte settingsPage = 0;
byte achievementsPage = 0;
byte statisticsPage = 0;
//JOYSTICK READ
bool startJoystickReady = true;
bool settingsJoystickReady = true;
bool difficultyJoystickReady = true;
bool pauseJoystickReady = true;
bool snakeStyleJoystickReady = true;
bool snakeStylePageJoystickReady = true;
bool worldJoystickReady = true;
bool dailyMenuJoystickReady = true;
bool settingsPageJoystickReady = true;
bool achievementsJoystickReady = true;
bool statisticsJoystickReady = true;
bool pauseEnteredLow = false;
bool lastButtonState = HIGH;
int tutorialStep = 0;
unsigned long tutorialTimer = 0;
bool eatAnimationActive = false;
int eatAnimationX = 0;
int eatAnimationY = 0;
unsigned long eatAnimationStart = 0;
unsigned long fireworksTimer = 0;
unsigned long resultAnimationTimer = 0;
byte resultAnimationFrame = 0;
//ANIMATIONS READ
#define PARTICLE_COUNT 10
int particleX[PARTICLE_COUNT];
int particleY[PARTICLE_COUNT];
int particleVX[PARTICLE_COUNT];
int particleVY[PARTICLE_COUNT];
byte particleLife[PARTICLE_COUNT];
unsigned long particleUpdateTimer = 0;
bool scorePopupActive = false;
char scorePopupText[10] = "+1";
int scorePopupX = 0;
int scorePopupY = 0;
unsigned long scorePopupStart = 0;
bool statusToastActive = false;
char statusToastText[20] = "";
unsigned long statusToastStart = 0;
void playStartupAnimation();
void drawCenteredText(const char *text, int y);
void drawCenteredTextInBox(
  const char *text,
  int y,
  int x,
  int width
);
void resetGame(bool countGame);
void resetSnakeToCenter();
void resetPowerUpEffects();
void spawnFood(bool chooseRandomType);
void spawnPowerUp();
void updateJoystick();
void updateMenuSelection(
  int &selection,
  int maximum,
  bool &ready
);
void drawDailySkinPreview(byte style, int x, int y, byte frame);
void drawSnake();
void drawFood();
void drawPowerUp();
void drawSettingsMenu(bool buttonState);
void drawDifficultyMenu(bool buttonState);
void drawPauseMenu(
  bool inGame,
  bool buttonState
);
void drawAchievementsScreen(
  bool currentButtonState,
  byte page
);
void drawStatisticsScreen(bool buttonState);
void drawSnakeStyleMenu(bool buttonState);
void drawWorldMenu(bool buttonState);
void drawDailyChallengesScreen(bool currentButtonState);
void drawDailyTaskMark(byte taskIndex, int x, int y);
bool isSnakeSkinUnlocked(byte style);
void drawWorldBorder();
bool isWorldUnlocked(byte world);
const char *getWorldUnlockRequirement(byte world);
void loadDailyChallenges();
void saveDailyChallenges();
void resetDailyChallengeProgress();
void updateDailyChallengesClock();
void updateDailyFoodProgress();
void updateDailyPowerUpProgress();
void updateDailyComboProgress();
void completeDailyChallenge(byte index);
void updateAchievements();
void updateHighScore();
void saveLifetimeStatistics();
void loadSelectedSnakeStyle();
void saveSelectedSnakeStyle();
void loadAchievements();
void processFoodScore();
void addScore(int points);
bool rectanglesOverlap(
  int ax, int ay, int aw, int ah,
  int bx, int by, int bw, int bh
);
bool rectanglesTouchOrOverlap(
  int ax, int ay, int aw, int ah,
  int bx, int by, int bw, int bh
);
bool snakeHeadHitsWall(int topBoundary);
bool snakeHeadHitsBody();
bool snakeHeadTouchesFood();
bool snakeHeadTouchesPowerUp();
int getFoodHitboxX();
int getFoodHitboxY();
int getFoodHitboxWidth();
int getFoodHitboxHeight();
int getFoodPoints();
int getFoodDropStandardChance();
int getFoodDropFivePointChance();
int getPowerUpDropChance();
bool isAchievementUnlocked(byte index);
bool allDifficultiesBeaten();
bool allAchievementsUnlocked();
void markDifficultyBeaten();
void updateTimedEffects();
void updateComboTimeout();
void updateComboAfterFood();
int getMovementInterval();
int getDifficultyBestScore(byte difficulty);
void collectPowerUp();
void initTutorialStep(int step);
void handleTutorial(
  bool buttonPressed,
  bool buttonReleased,
  bool currentButtonState
);
void drawEatAnimation();
void drawVictoryFireworks();
void drawGameOverAnimation();
void playCrashAnimation();
void spawnParticleBurst(int x, int y, byte count);
void updateParticles();
void drawParticles();
void startScorePopup(int x, int y, int points);
void startStatusToast(const char *message);
void drawFloatingMessages();
void drawPowerUpAura();
void drawGameHud();
void drawArcadeFrame(const char *title, const char *pageText);
void drawArcadeButton(int x, int y, int width, int height, const char *label, bool selected, bool buttonState);
void drawWorldIllustration(byte world, int x, int y);
void drawMainMenu(bool currentButtonState);
void drawModeSelectMenu(bool currentButtonState);
void drawSecretChallengesScreen(bool currentButtonState);
void loadGameProgression();
void applyPersonalUnlocks();
void saveGameProgression();
bool allWorldsCompleted();
bool allSecretChallengesCompleted();
int getEndlessBestScore(byte difficulty);
void updateSecretChallenges();
void beginWorldBoss();
void updateWorldBoss();
void drawWorldBoss();
void completeCurrentWorld();
bool isWorldObstacleCollision(int x, int y, int w, int h);
bool snakeHeadHitsWorldObstacle();
void drawWorldObstacles();
void loadFeatureProgress();
void saveFeatureProgress();
void updateSurvivalMedals();
bool isAccessoryUnlocked(byte accessory);
void drawAccessory(byte accessory, int x, int y, uint16_t color = SSD1306_WHITE);
void drawAccessoryGarage(bool buttonState);
void drawMedalsScreen();
void updateMeteorShower();
void drawMeteorShower();
bool snakeHeadHitsMeteor();
bool snakeHeadHitsBossAttack();
void startGameMode(GameMode mode);
void setup() {
  pinMode(joyButton, INPUT_PULLUP);
  randomSeed(analogRead(A5));
  Wire.begin();
  if (!display.begin(
        SSD1306_SWITCHCAPVCC,
        0x3C
      )) {
    while (true) {
      delay(100);
    }
  }
  display.clearDisplay();
  display.setTextColor(SSD1306_WHITE);
  loadAchievements();
  loadGameProgression();
  loadFeatureProgress();
  selectedWorld = EEPROM.read(EEPROM_WORLD_ADDRESS);
  if (selectedWorld >= WORLD_COUNT) {
    selectedWorld = 0;
  }
  if (!isWorldUnlocked(selectedWorld)) {
    selectedWorld = 0;
  }
  EEPROM.update(EEPROM_WORLD_ADDRESS, selectedWorld);
  loadDailyChallenges();
  applyPersonalUnlocks();
  updateSurvivalMedals();
  // Load the skin only after achievements, daily rewards and world
  // unlocks are loaded, so a legitimately unlocked skin is not reset.
  loadSelectedSnakeStyle();
  resetGame(false);
  lastButtonState = digitalRead(joyButton);
  playStartupAnimation();
  lastButtonState = digitalRead(joyButton);
}
void playStartupAnimation() {
  const int barX = 16;
  const int barY = 53;
  const int barWidth = 96;
  const int barHeight = 8;

  for (int progress = 0; progress <= 100; progress += 2) {
    display.clearDisplay();
    display.setTextColor(SSD1306_WHITE);

    // One centered logo only. No frame or sweep line crosses it.
    display.setTextSize(2);
    drawCenteredText("JDAKE", 7);

    display.setTextSize(1);
    drawCenteredText("ARCADE SYSTEM", 29);

    char loadingLabel[16];
    snprintf(loadingLabel, sizeof(loadingLabel), "LOADING %d%%", progress);
    drawCenteredText(loadingLabel, 41);

    display.drawRoundRect(barX, barY, barWidth, barHeight, 2, SSD1306_WHITE);
    int fillWidth = (barWidth - 4) * progress / 100;
    if (fillWidth > 0) {
      display.fillRoundRect(barX + 2, barY + 2, fillWidth, barHeight - 4, 1, SSD1306_WHITE);
    }

    display.display();
    delay(30);
  }

  delay(250);
  display.clearDisplay();
  display.display();
}
void drawCenteredText(
  const char *text,
  int y
) {
  int16_t x1, y1;
  uint16_t w, h;
  display.getTextBounds(
    text,
    0,
    y,
    &x1,
    &y1,
    &w,
    &h
  );
  display.setCursor(
    (SCREEN_WIDTH - w) / 2,
    y
  );
  display.print(text);
}
void drawCenteredTextInBox(
  const char *text,
  int y,
  int x,
  int width
) {
  int16_t x1, y1;
  uint16_t w, h;
  display.getTextBounds(
    text,
    0,
    y,
    &x1,
    &y1,
    &w,
    &h
  );
  display.setCursor(
    x + (width - w) / 2,
    y
  );
  display.print(text);
}
void drawArcadeFrame(const char *title, const char *pageText) {
  display.clearDisplay();
  display.drawRoundRect(1, 1, 126, 62, 4, SSD1306_WHITE);
  display.drawFastHLine(7, 15, 114, SSD1306_WHITE);
  display.drawPixel(7, 7, SSD1306_WHITE);
  display.drawPixel(120, 7, SSD1306_WHITE);
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(10, 6);
  display.print(title);
  if (pageText && pageText[0]) {
    int16_t x1, y1;
    uint16_t w, h;
    display.getTextBounds(pageText, 0, 0, &x1, &y1, &w, &h);
    if (w < 38) {
      display.setCursor(118 - (int)w, 6);
      display.print(pageText);
    }
  }
}
void drawArcadeButton(int x, int y, int width, int height,
                      const char *label, bool selected, bool buttonState) {
  bool filled = selected && buttonState == HIGH;
  if (filled) {
    display.fillRoundRect(x, y, width, height, 2, SSD1306_WHITE);
    display.setTextColor(SSD1306_BLACK);
  } else {
    display.drawRoundRect(x, y, width, height, 2, SSD1306_WHITE);
    display.setTextColor(SSD1306_WHITE);
  }
  int16_t x1, y1;
  uint16_t w, h;
  display.getTextBounds(label, 0, 0, &x1, &y1, &w, &h);
  int tx = x + ((width - (int)w) / 2);
  int ty = y + ((height - (int)h) / 2) - y1;
  display.setCursor(tx, ty);
  display.print(label);
  display.setTextColor(SSD1306_WHITE);
}
void drawWorldIllustration(byte world, int x, int y) {
  display.drawRoundRect(x, y, 34, 26, 3, SSD1306_WHITE);
  if (world == 0) {
    display.drawLine(x + 4, y + 7, x + 11, y + 3, SSD1306_WHITE);
    display.drawLine(x + 11, y + 3, x + 18, y + 7, SSD1306_WHITE);
    display.drawRect(x + 7, y + 9, 20, 12, SSD1306_WHITE);
    display.drawFastVLine(x + 12, y + 11, 10, SSD1306_WHITE);
    display.drawFastVLine(x + 21, y + 11, 10, SSD1306_WHITE);
    display.drawLine(x + 2, y + 21, x + 7, y + 16, SSD1306_WHITE);
  } else if (world == 1) {
    display.drawCircle(x + 25, y + 7, 3, SSD1306_WHITE);
    display.drawLine(x + 2, y + 21, x + 11, y + 15, SSD1306_WHITE);
    display.drawLine(x + 11, y + 15, x + 21, y + 21, SSD1306_WHITE);
    display.drawLine(x + 21, y + 21, x + 31, y + 16, SSD1306_WHITE);
    display.drawFastVLine(x + 6, y + 6, 10, SSD1306_WHITE);
    display.drawLine(x + 3, y + 10, x + 6, y + 10, SSD1306_WHITE);
  } else if (world == 2) {
    display.drawRect(x + 3, y + 11, 7, 11, SSD1306_WHITE);
    display.drawRect(x + 12, y + 5, 9, 17, SSD1306_WHITE);
    display.drawRect(x + 23, y + 9, 7, 13, SSD1306_WHITE);
    display.drawPixel(x + 15, y + 9, SSD1306_WHITE);
    display.drawPixel(x + 18, y + 9, SSD1306_WHITE);
    display.drawPixel(x + 15, y + 14, SSD1306_WHITE);
    display.drawPixel(x + 25, y + 13, SSD1306_WHITE);
  } else {
    display.drawCircle(x + 18, y + 13, 7, SSD1306_WHITE);
    display.drawCircle(x + 18, y + 13, 3, SSD1306_WHITE);
    display.drawLine(x + 7, y + 17, x + 28, y + 8, SSD1306_WHITE);
    display.drawPixel(x + 5, y + 5, SSD1306_WHITE);
    display.drawPixel(x + 28, y + 21, SSD1306_WHITE);
    display.drawPixel(x + 30, y + 4, SSD1306_WHITE);
  }
}
void drawMainMenu(bool currentButtonState) {
  display.clearDisplay();
  display.drawRoundRect(1, 1, 126, 62, 5, SSD1306_WHITE);
  byte phase = (byte)((millis() / 90UL) & 7);
  display.drawRoundRect(9, 5, 110, 13, 3, SSD1306_WHITE);
  display.drawFastHLine(14, 17, 100, SSD1306_WHITE);
  display.setTextSize(2);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(34, 4);
  display.print("JDAKE");
  display.setTextSize(1);
  display.drawPixel(13 + phase * 13, 8, SSD1306_WHITE);
  display.drawPixel(114 - phase * 13, 15, SSD1306_WHITE);
  const char *labels[3] = {"START RUN", "TUTORIAL", "SETTINGS"};
  const int ys[3] = {21, 32, 43};
  for (byte i = 0; i < 3; i++) {
    drawArcadeButton(19, ys[i], 90, 9, labels[i], startSelection == i, currentButtonState);
    if (startSelection == i) {
      display.drawPixel(12, ys[i] + 4, SSD1306_WHITE);
      display.drawPixel(115, ys[i] + 4, SSD1306_WHITE);
    }
  }
  display.drawFastHLine(10, 55, 108, SSD1306_WHITE);
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(11, 56);
  display.print("BEST ");
  display.print((unsigned int)getDifficultyBestScore((byte)selectedDifficulty));
  display.setCursor(77, 56);
  display.print(difficultyNames[selectedDifficulty]);
  display.display();
}
void saveLifetimeStatistics() {
  EEPROM.put(
    EEPROM_FOODS_ADDRESS,
    lifetimeFoods
  );
  EEPROM.put(
    EEPROM_POWERUPS_ADDRESS,
    lifetimePowerUps
  );
  EEPROM.put(
    EEPROM_GAMES_ADDRESS,
    gamesPlayed
  );
  EEPROM.update(
    EEPROM_BEST_COMBO_ADDRESS,
    bestCombo
  );
  // Do not write the default global value before setup has loaded
  // the saved skin. Once loaded, keep the redundant EEPROM record fresh.
  if (snakeStyleStorageReady) {
    saveSelectedSnakeStyle();
  }
  EEPROM.put(
    EEPROM_BONUS_ADDRESS,
    bonusRewards
  );
  EEPROM.update(
    EEPROM_ACHIEVEMENTS_ADDRESS,
    achievementFlags
  );
}
void loadAchievements() {
  byte magic = EEPROM.read(
    EEPROM_MAGIC_ADDRESS
  );
  if (magic != EEPROM_MAGIC) {
    lifetimeFoods = 0;
    lifetimePowerUps = 0;
    gamesPlayed = 0;
    bonusRewards = 0;
    bestCombo = 0;
    achievementFlags = 0;
    for (int i = 0; i < 4; i++) {
      unsigned int oldScore;
      EEPROM.get(
        EEPROM_HIGH_SCORE_ADDRESS + i * 2,
        oldScore
      );
      if (oldScore > MAX_SCORE) {
        oldScore = 0;
      }
      EEPROM.put(
        EEPROM_HIGH_SCORE_ADDRESS + i * 2,
        oldScore
      );
    }
    difficultyClearFlags = 0;
    EEPROM.update(
      EEPROM_DIFFICULTY_CLEAR_ADDRESS,
      difficultyClearFlags
    );
    EEPROM.update(
      EEPROM_DIFFICULTY_CLEAR_MAGIC_ADDRESS,
      EEPROM_DIFFICULTY_CLEAR_MAGIC
    );
    EEPROM.update(
      EEPROM_MAGIC_ADDRESS,
      EEPROM_MAGIC
    );
    saveLifetimeStatistics();
    return;
  }
  EEPROM.get(
    EEPROM_FOODS_ADDRESS,
    lifetimeFoods
  );
  EEPROM.get(
    EEPROM_POWERUPS_ADDRESS,
    lifetimePowerUps
  );
  EEPROM.get(
    EEPROM_GAMES_ADDRESS,
    gamesPlayed
  );
  EEPROM.get(
    EEPROM_BONUS_ADDRESS,
    bonusRewards
  );
  bestCombo = EEPROM.read(
    EEPROM_BEST_COMBO_ADDRESS
  );
  if (bestCombo > 100) {
    bestCombo = 0;
  }
  achievementFlags = EEPROM.read(
    EEPROM_ACHIEVEMENTS_ADDRESS
  );
  if (
    EEPROM.read(EEPROM_DIFFICULTY_CLEAR_MAGIC_ADDRESS)
    != EEPROM_DIFFICULTY_CLEAR_MAGIC
  ) {
    difficultyClearFlags = 0;
    EEPROM.update(
      EEPROM_DIFFICULTY_CLEAR_ADDRESS,
      difficultyClearFlags
    );
    EEPROM.update(
      EEPROM_DIFFICULTY_CLEAR_MAGIC_ADDRESS,
      EEPROM_DIFFICULTY_CLEAR_MAGIC
    );
  }
  else {
    difficultyClearFlags =
      EEPROM.read(EEPROM_DIFFICULTY_CLEAR_ADDRESS);
    difficultyClearFlags &= 0x0F;
  }
}

// ------------------------------------------------------------
// RELIABLE SNAKE-SKIN EEPROM STORAGE
// Legacy address 19 is kept for compatibility. A mirrored value
// and XOR check byte at 53-54 detect an invalid or partial record.
// The skin index is always validated against current unlock rules.
// ------------------------------------------------------------
void saveSelectedSnakeStyle() {
  if (selectedSnakeStyle < 0 || selectedSnakeStyle > 8) {
    selectedSnakeStyle = 0;
  }
  byte skin = (byte)selectedSnakeStyle;
  byte check = (byte)(EEPROM_SNAKE_STYLE_CHECK_SEED ^ skin);

  EEPROM.update(EEPROM_SNAKE_STYLE_ADDRESS, skin);
  EEPROM.update(EEPROM_SNAKE_STYLE_BACKUP_ADDRESS, skin);
  EEPROM.update(EEPROM_SNAKE_STYLE_CHECK_ADDRESS, check);

  // Verify the write immediately. A mismatch is surfaced on-screen
  // rather than silently claiming the skin was saved.
  if (EEPROM.read(EEPROM_SNAKE_STYLE_ADDRESS) != skin ||
      EEPROM.read(EEPROM_SNAKE_STYLE_BACKUP_ADDRESS) != skin ||
      EEPROM.read(EEPROM_SNAKE_STYLE_CHECK_ADDRESS) != check) {
    startStatusToast("SKIN SAVE ERROR");
  }
}

void loadSelectedSnakeStyle() {
  byte legacySkin = EEPROM.read(EEPROM_SNAKE_STYLE_ADDRESS);
  byte backupSkin = EEPROM.read(EEPROM_SNAKE_STYLE_BACKUP_ADDRESS);
  byte backupCheck = EEPROM.read(EEPROM_SNAKE_STYLE_CHECK_ADDRESS);

  bool backupValid =
    backupSkin <= 8 &&
    backupCheck == (byte)(EEPROM_SNAKE_STYLE_CHECK_SEED ^ backupSkin);

  byte loadedSkin = backupValid ? backupSkin : legacySkin;
  if (loadedSkin > 8) loadedSkin = 0;

  selectedSnakeStyle = (int)loadedSkin;
  snakeStyleStorageReady = true;

  // A temporary daily skin may legitimately expire. All other
  // saved skins remain equipped when the game is restarted.
  if (!isSnakeSkinUnlocked((byte)selectedSnakeStyle)) {
    selectedSnakeStyle = 0;
  }

  // Migrate the old one-byte save and repair either copy if needed.
  saveSelectedSnakeStyle();
}

void loadGameProgression() {
  if (EEPROM.read(EEPROM_PROGRESSION_MAGIC_ADDRESS) != EEPROM_PROGRESSION_MAGIC) {
    worldCompletionFlags = 0;
    secretChallengeFlags = 0;
    EEPROM.update(EEPROM_WORLD_CLEAR_ADDRESS, 0);
    EEPROM.update(EEPROM_SECRET_FLAGS_ADDRESS, 0);
    for (byte i = 0; i < 4; i++) {
      unsigned int emptyScore = 0;
      EEPROM.put(EEPROM_ENDLESS_HIGHSCORE_ADDRESS + i * 2, emptyScore);
    }
    EEPROM.update(EEPROM_PROGRESSION_MAGIC_ADDRESS, EEPROM_PROGRESSION_MAGIC);
  } else {
    worldCompletionFlags = EEPROM.read(EEPROM_WORLD_CLEAR_ADDRESS) & 0x0F;
    secretChallengeFlags = EEPROM.read(EEPROM_SECRET_FLAGS_ADDRESS) & 0x07;
  }
}

// ============================================================
// PERSONAL UNLOCK SEED
// This is enabled only in this private test sketch. It writes
// the completed progression to EEPROM so the rewards remain
// unlocked. Set JDAKE_PERSONAL_UNLOCKS to 0 before publishing.
// ============================================================
void applyPersonalUnlocks() {
#if JDAKE_PERSONAL_UNLOCKS
  // Complete all eight stored achievements. The ninth
  // achievement is derived from all four difficulty-clear bits.
  achievementFlags = 0xFF;
  difficultyClearFlags = 0x0F;
  EEPROM.update(EEPROM_ACHIEVEMENTS_ADDRESS, achievementFlags);
  EEPROM.update(EEPROM_DIFFICULTY_CLEAR_ADDRESS, difficultyClearFlags);
  EEPROM.update(EEPROM_DIFFICULTY_CLEAR_MAGIC_ADDRESS, EEPROM_DIFFICULTY_CLEAR_MAGIC);

  // Set lifetime totals high enough to satisfy all stat-based unlocks.
  if (lifetimeFoods < 100UL) lifetimeFoods = 100UL;
  if (lifetimePowerUps < 5U) lifetimePowerUps = 5U;
  if (gamesPlayed < 25U) gamesPlayed = 25U;
  if (bestCombo < 10U) bestCombo = 10U;
  if (bonusRewards < 5U) bonusRewards = 5U;
  saveLifetimeStatistics();

  // Seed all standard difficulty records at the normal clear threshold.
  for (byte difficulty = 0; difficulty < 4; difficulty++) {
    unsigned int savedScore = 0;
    int address = EEPROM_HIGH_SCORE_ADDRESS + difficulty * 2;
    EEPROM.get(address, savedScore);
    if (savedScore < DIFFICULTY_CLEAR_SCORE || savedScore > MAX_SCORE) {
      savedScore = DIFFICULTY_CLEAR_SCORE;
      EEPROM.put(address, savedScore);
    }
  }

  // Mark every world and every secret challenge complete.
  worldCompletionFlags = 0x0F;
  secretChallengeFlags = 0x07;
  saveGameProgression();

  // Complete all three daily challenges and keep the timer fresh
  // so the daily reset does not immediately erase this test state.
  dailyFoodsProgress = 20;
  dailyPowerUpsProgress = 3;
  dailyBestComboTier = 3;
  dailyCompletedFlags = 0x07;
  dailyElapsedMs = 0;
  dailyLastTickMillis = millis();
  dailyLastSaveMillis = millis();
  saveDailyChallenges();

  // Endless mode's secret objective is 150 points. Seed its
  // separate records too, for all four difficulty selections.
  for (byte difficulty = 0; difficulty < 4; difficulty++) {
    unsigned int savedEndlessScore = 0;
    int address = EEPROM_ENDLESS_HIGHSCORE_ADDRESS + difficulty * 2;
    EEPROM.get(address, savedEndlessScore);
    if (savedEndlessScore < 150U || savedEndlessScore > MAX_SCORE) {
      savedEndlessScore = 150U;
      EEPROM.put(address, savedEndlessScore);
    }
  }

  // Persist all unlock state. Keep the currently equipped style
  // unchanged; Champion, Phantom and World Master are all available.
  EEPROM.update(EEPROM_WORLD_CLEAR_ADDRESS, worldCompletionFlags);
  EEPROM.update(EEPROM_SECRET_FLAGS_ADDRESS, secretChallengeFlags);
  EEPROM.update(EEPROM_DAILY_COMPLETED_ADDRESS, dailyCompletedFlags);
#endif
}

void saveGameProgression() {
  EEPROM.update(EEPROM_PROGRESSION_MAGIC_ADDRESS, EEPROM_PROGRESSION_MAGIC);
  EEPROM.update(EEPROM_WORLD_CLEAR_ADDRESS, worldCompletionFlags & 0x0F);
  EEPROM.update(EEPROM_SECRET_FLAGS_ADDRESS, secretChallengeFlags & 0x07);
}

bool allWorldsCompleted() {
  return (worldCompletionFlags & 0x0F) == 0x0F;
}

bool allSecretChallengesCompleted() {
  return (secretChallengeFlags & 0x07) == 0x07;
}

int getEndlessBestScore(byte difficulty) {
  if (difficulty > 3) return 0;
  unsigned int value = 0;
  EEPROM.get(EEPROM_ENDLESS_HIGHSCORE_ADDRESS + difficulty * 2, value);
  if (value > MAX_SCORE) value = 0;
  return (int)value;
}

void loadFeatureProgress() {
  if (EEPROM.read(EEPROM_FEATURE_MAGIC_ADDRESS) != EEPROM_FEATURE_MAGIC) {
    survivalMedalFlags = 0;
    equippedAccessory = 0;
    EEPROM.update(EEPROM_MEDAL_FLAGS_ADDRESS, survivalMedalFlags);
    EEPROM.update(EEPROM_EQUIPPED_ACCESSORY_ADDRESS, equippedAccessory);
    EEPROM.update(EEPROM_FEATURE_MAGIC_ADDRESS, EEPROM_FEATURE_MAGIC);
  } else {
    survivalMedalFlags = EEPROM.read(EEPROM_MEDAL_FLAGS_ADDRESS) & 0x07;
    equippedAccessory = EEPROM.read(EEPROM_EQUIPPED_ACCESSORY_ADDRESS);
    if (equippedAccessory > 5) equippedAccessory = 0;
  }
}

void saveFeatureProgress() {
  EEPROM.update(EEPROM_FEATURE_MAGIC_ADDRESS, EEPROM_FEATURE_MAGIC);
  EEPROM.update(EEPROM_MEDAL_FLAGS_ADDRESS, survivalMedalFlags & 0x07);
  EEPROM.update(EEPROM_EQUIPPED_ACCESSORY_ADDRESS, equippedAccessory);
}

void updateSurvivalMedals() {
  byte completed = 0;
  for (byte i = 0; i < 3; i++) {
    if (secretChallengeFlags & (1U << i)) completed++;
  }
  byte previous = survivalMedalFlags;
  if (completed >= 1) survivalMedalFlags |= 0x01; // Bronze: first secret quest.
  if (completed >= 2) survivalMedalFlags |= 0x02; // Silver: two secret quests.
  if (completed >= 3) survivalMedalFlags |= 0x04; // Gold: all secret quests.
  if (survivalMedalFlags != previous) {
    saveFeatureProgress();
    if (survivalMedalFlags & 0x04) startStatusToast("GOLD MEDAL EARNED!");
    else if (survivalMedalFlags & 0x02) startStatusToast("SILVER MEDAL EARNED!");
    else startStatusToast("BRONZE MEDAL EARNED!");
  }
}

bool isAccessoryUnlocked(byte accessory) {
  switch (accessory) {
    case 0: return true;
    case 1: return allAchievementsUnlocked();       // Crown.
    case 2: return (secretChallengeFlags & 0x02) != 0; // Horns: boss slayer.
    case 3: return allWorldsCompleted();             // Helmet.
    case 4: return (secretChallengeFlags & 0x01) != 0; // Antenna: combo legend.
    case 5: return allSecretChallengesCompleted();  // Halo.
  }
  return false;
}

void drawAccessory(byte accessory, int x, int y, uint16_t color) {
  // Accessories are cosmetic overlays. They never alter snake collision boxes.
  switch (accessory) {
    case 1: // Crown.
      display.drawFastHLine(x - 1, y - 2, 6, color);
      display.drawLine(x - 1, y - 2, x - 1, y - 5, color);
      display.drawLine(x - 1, y - 5, x + 1, y - 3, color);
      display.drawLine(x + 1, y - 3, x + 2, y - 5, color);
      display.drawLine(x + 2, y - 5, x + 4, y - 2, color);
      break;
    case 2: // Horns.
      display.drawLine(x, y - 1, x - 2, y - 4, color);
      display.drawLine(x + 3, y - 1, x + 5, y - 4, color);
      display.drawPixel(x - 2, y - 4, color);
      display.drawPixel(x + 5, y - 4, color);
      break;
    case 3: // Helmet.
      display.drawRoundRect(x - 1, y - 4, 6, 5, 2, color);
      display.drawFastHLine(x - 1, y - 1, 6, color);
      break;
    case 4: // Antenna.
      display.drawLine(x + 2, y - 1, x + 2, y - 5, color);
      display.drawCircle(x + 2, y - 6, 1, color);
      break;
    case 5: // Halo.
      display.drawRoundRect(x - 1, y - 6, 6, 2, 1, color);
      break;
  }
}

void drawAccessoryGarage(bool buttonState) {
  static const char *names[7] = {
    "NONE", "CROWN", "HORNS", "HELMET", "ANTENNA", "HALO", "BACK"
  };
  static const char *requirements[7] = {
    "NO ACCESSORY", "ALL ACHIEVEMENTS", "BOSS SLAYER QUEST",
    "CLEAR ALL 4 WORLDS", "COMBO LEGEND QUEST", "ALL SECRET QUESTS",
    "RETURN TO SNAKE GARAGE"
  };
  if (accessoryCursor > 6) accessoryCursor = 0;

  char page[8];
  snprintf(page, sizeof(page), "%u/7", accessoryCursor + 1);
  drawArcadeFrame("ACCESSORIES", page);

  bool isBack = accessoryCursor == 6;
  bool unlocked = isBack || isAccessoryUnlocked(accessoryCursor);
  bool inverted = buttonState == HIGH;
  uint16_t ink = inverted ? SSD1306_BLACK : SSD1306_WHITE;

  if (inverted) {
    display.fillRoundRect(8, 18, 112, 29, 4, SSD1306_WHITE);
  } else {
    display.drawRoundRect(8, 18, 112, 29, 4, SSD1306_WHITE);
  }

  display.setTextColor(ink);
  display.setCursor(15, 23);
  display.print(names[accessoryCursor]);
  display.setCursor(15, 36);
  if (isBack) {
    display.print("PRESS TO GO BACK");
  } else {
    display.print(equippedAccessory == accessoryCursor ? "EQUIPPED" : (unlocked ? "UNLOCKED" : "LOCKED"));
    if (accessoryCursor > 0) {
      // Use the opposite colour to the highlighted card so the preview stays visible.
      drawAccessory(accessoryCursor, 99, 38, ink);
    }
  }
  display.setTextColor(SSD1306_WHITE);
  drawCenteredTextInBox(requirements[accessoryCursor], 49, 5, 118);
  display.setCursor(9, 58);
  display.print("L/R ITEM  PRESS");
  display.display();
}

void drawMedalsScreen() {
  drawArcadeFrame("SURVIVAL MEDALS", "1/1");
  const char *names[3] = {"BRONZE", "SILVER", "GOLD"};
  const char *goals[3] = {"1 QUEST", "2 QUESTS", "3 QUESTS"};
  for (byte i = 0; i < 3; i++) {
    int y = 19 + i * 13;
    bool earned = (survivalMedalFlags & (1U << i)) != 0;
    display.drawRoundRect(7, y, 114, 11, 2, SSD1306_WHITE);
    display.drawCircle(14, y + 5, 3, SSD1306_WHITE);
    if (earned) display.fillCircle(14, y + 5, 2, SSD1306_WHITE);
    display.setCursor(21, y + 2);
    display.print(names[i]);
    display.setCursor(64, y + 2);
    display.print(goals[i]);
  }
  display.setCursor(10, 58);
  display.print("PRESS TO RETURN");
  display.display();
}

// ------------------------------------------------------------
// SPACE WORLD METEOR SHOWER
// Warning marker appears before impact. The hazard gets faster
// as the player advances through levels. It is cosmetic outside
// Space World and never changes the snake's collision hitbox.
// ------------------------------------------------------------
// Meteor phases: 0 idle, 1 warning, 2 falling, 3 impact.
byte meteorState = 0;
int meteorX = 64;             // Impact X coordinate.
int meteorY = 32;             // Impact Y coordinate.
int meteorCurrentY = -10;     // Animated meteor position while falling.
unsigned long meteorStateStart = 0;
unsigned long nextMeteorAt = 0;
unsigned long meteorPauseStarted = 0;
bool meteorClockPaused = false;
const unsigned long METEOR_WARNING_MS = 900UL;
const unsigned long METEOR_FALL_MS = 500UL;
const unsigned long METEOR_IMPACT_MS = 400UL;

void updateMeteorShower() {
  if (gameMode != WORLD_MODE || selectedWorld != 3) {
    meteorState = 0;
    meteorCurrentY = -10;
    return;
  }

  unsigned long now = millis();
  if (meteorState == 0) {
    if (nextMeteorAt == 0) nextMeteorAt = now + 3500UL;
    if ((long)(now - nextMeteorAt) >= 0) {
      // Keep the strike point on the 4-pixel movement grid.
      meteorX = random(2, 30) * 4;
      meteorY = random(4, 14) * 4;
      meteorCurrentY = -10;
      meteorState = 1;
      meteorStateStart = now;
    }
  } else if (meteorState == 1) {
    // Warning reticle stays on the exact landing tile before the fall.
    if (now - meteorStateStart >= METEOR_WARNING_MS) {
      meteorState = 2;
      meteorStateStart = now;
      meteorCurrentY = -10;
    }
  } else if (meteorState == 2) {
    unsigned long elapsed = now - meteorStateStart;
    if (elapsed >= METEOR_FALL_MS) {
      meteorCurrentY = meteorY;
      meteorState = 3;
      meteorStateStart = now;
      spawnParticleBurst(meteorX + 4, meteorY + 4, 8);
    } else {
      meteorCurrentY = -10 + (int)(((long)(meteorY + 10) * (long)elapsed) / (long)METEOR_FALL_MS);
    }
  } else if (meteorState == 3 && now - meteorStateStart >= METEOR_IMPACT_MS) {
    meteorState = 0;
    unsigned long interval = 7000UL;
    if (currentLevel > 1) {
      unsigned long reduction = (unsigned long)(currentLevel - 1) * 350UL;
      interval = reduction >= 4800UL ? 2200UL : 7000UL - reduction;
    }
    nextMeteorAt = now + interval;
  }
}

bool snakeHeadHitsMeteor() {
  if (gameMode != WORLD_MODE || selectedWorld != 3 || meteorState != 3) return false;
  return rectanglesOverlap(
    snakeX[0], snakeY[0], SNAKE_SEGMENT_SIZE, SNAKE_SEGMENT_SIZE,
    meteorX, meteorY, 8, 8
  );
}

void drawMeteorShower() {
  if (gameMode != WORLD_MODE || selectedWorld != 3 || meteorState == 0) return;

  if (meteorState == 1) {
    // Pulsing warning reticle marks the precise landing location.
    display.drawCircle(meteorX + 4, meteorY + 4, 4, SSD1306_WHITE);
    display.drawFastHLine(meteorX + 1, meteorY + 4, 6, SSD1306_WHITE);
    display.drawFastVLine(meteorX + 4, meteorY + 1, 6, SSD1306_WHITE);
    if ((millis() / 120UL) & 1) display.drawPixel(meteorX + 4, meteorY + 4, SSD1306_WHITE);
  } else if (meteorState == 2) {
    // Meteor visibly travels from above the playfield to the marked tile.
    int cx = meteorX + 4;
    int cy = meteorCurrentY + 4;
    display.drawLine(cx - 3, cy - 5, cx + 1, cy - 1, SSD1306_WHITE);
    display.drawLine(cx - 6, cy - 7, cx - 2, cy - 3, SSD1306_WHITE);
    display.drawLine(cx - 2, cy - 4, cx + 3, cy + 1, SSD1306_WHITE);
    display.fillCircle(cx + 1, cy + 1, 3, SSD1306_WHITE);
  } else if (meteorState == 3) {
    // Short impact burst remains dangerous at the marked landing tile.
    display.drawCircle(meteorX + 4, meteorY + 4, 5, SSD1306_WHITE);
    display.drawFastHLine(meteorX - 2, meteorY + 4, 12, SSD1306_WHITE);
    display.drawFastVLine(meteorX + 4, meteorY - 2, 12, SSD1306_WHITE);
    display.fillCircle(meteorX + 4, meteorY + 4, 2, SSD1306_WHITE);
  }
}

void updateSecretChallenges() {
  byte previous = secretChallengeFlags;

  // Secret 1: maintain a ten-food combo.
  if (comboCount >= 10) secretChallengeFlags |= 0x01;

  // Secret 2: defeat any world boss.
  // Set by completeCurrentWorld().

  // Secret 3: reach 150 points in Endless mode.
  if (gameMode == ENDLESS_MODE && score >= 150) {
    secretChallengeFlags |= 0x04;
  }

  if (secretChallengeFlags != previous) {
    saveGameProgression();
    updateSurvivalMedals();
    if (allSecretChallengesCompleted() && previous != 0x07) {
      startStatusToast("PHANTOM SKIN UNLOCKED!");
    }
  }
}

void startGameMode(GameMode mode) {
  gameMode = mode;
  practiceMode = false;
  resetGame(true);
  state = PLAYING;
}

int getDifficultyBestScore(byte difficulty) {
  unsigned int value = 0;
  if (difficulty > 3) {
    return 0;
  }
  EEPROM.get(
    EEPROM_HIGH_SCORE_ADDRESS + difficulty * 2,
    value
  );
  if (value > MAX_SCORE) {
    value = 0;
  }
  return value;
}
void updateHighScore() {
  if (practiceMode) return;

  if (gameMode == ENDLESS_MODE) {
    unsigned int oldScore = (unsigned int)getEndlessBestScore((byte)selectedDifficulty);
    if ((unsigned int)score > oldScore) {
      unsigned int newScore = (unsigned int)score;
      EEPROM.put(EEPROM_ENDLESS_HIGHSCORE_ADDRESS + selectedDifficulty * 2, newScore);
      newRecordThisRun = true;
    }
    return;
  }

  // World mode tracks completed worlds; its score does not overwrite Normal records.
  if (gameMode != NORMAL_MODE) return;

  unsigned int oldScore = getDifficultyBestScore((byte)selectedDifficulty);
  if ((unsigned int)score > oldScore) {
    unsigned int newScore = (unsigned int)score;
    EEPROM.put(EEPROM_HIGH_SCORE_ADDRESS + selectedDifficulty * 2, newScore);
    newRecordThisRun = true;
  }
}
bool isWorldUnlocked(byte world) {
  switch (world) {
    case 0:
      return true;
    case 1:
      return lifetimeFoods >= 100;
    case 2:
      return (difficultyClearFlags & (1U << 1)) ||
             getDifficultyBestScore(1) >= DIFFICULTY_CLEAR_SCORE;
    case 3:
      return (difficultyClearFlags & (1U << 2)) ||
             getDifficultyBestScore(2) >= DIFFICULTY_CLEAR_SCORE;
  }
  return false;
}
bool allAchievementsUnlocked() {
  return (achievementFlags == 0xFF) && allDifficultiesBeaten();
}
bool isSnakeSkinUnlocked(byte style) {
  if (style <= 2) return true;
  if (style == 3) return (dailyCompletedFlags & 0x01) != 0;
  if (style == 4) return (dailyCompletedFlags & 0x02) != 0;
  if (style == 5) return (dailyCompletedFlags & 0x04) != 0;
  if (style == 6) return allAchievementsUnlocked();
  if (style == 7) return allSecretChallengesCompleted();
  if (style == 8) return allWorldsCompleted();
  return false;
}
const char *getWorldUnlockRequirement(byte world) {
  switch (world) {
    case 0:
      return "ALWAYS OPEN";
    case 1:
      return "100 FOODS";
    case 2:
      return "NORMAL CLEAR";
    case 3:
      return "HARD CLEAR";
  }
  return "LOCKED";
}
void drawWorldBorder() {
  display.drawRect(
    0, 10,
    SCREEN_WIDTH,
    SCREEN_HEIGHT - 10,
    SSD1306_WHITE
  );
  if (gameMode != WORLD_MODE) return;
  if (selectedWorld == 0) {
    display.drawLine(
      2, 13, 7, 20,
      SSD1306_WHITE
    );
    display.drawLine(
      7, 20, 3, 27,
      SSD1306_WHITE
    );
    display.drawLine(
      4, 19, 9, 17,
      SSD1306_WHITE
    );
    display.drawLine(
      121, 14, 116, 21,
      SSD1306_WHITE
    );
    display.drawLine(
      116, 21, 121, 28,
      SSD1306_WHITE
    );
    display.drawLine(
      120, 20, 115, 18,
      SSD1306_WHITE
    );
    display.drawPixel(8, 31, SSD1306_WHITE);
    display.drawPixel(118, 35, SSD1306_WHITE);
  }
  else if (selectedWorld == 1) {
    display.drawLine(
      4, 35, 4, 45,
      SSD1306_WHITE
    );
    display.drawLine(
      2, 39, 2, 43,
      SSD1306_WHITE
    );
    display.drawLine(
      2, 39, 4, 39,
      SSD1306_WHITE
    );
    display.drawLine(
      119, 32, 119, 43,
      SSD1306_WHITE
    );
    display.drawLine(
      117, 36, 117, 40,
      SSD1306_WHITE
    );
    display.drawLine(
      117, 36, 119, 36,
      SSD1306_WHITE
    );
    display.drawPixel(8, 49, SSD1306_WHITE);
    display.drawPixel(114, 51, SSD1306_WHITE);
  }
  else if (selectedWorld == 2) {
    display.drawRect(
      3, 16, 5, 5,
      SSD1306_WHITE
    );
    display.drawRect(
      115, 16, 5, 5,
      SSD1306_WHITE
    );
    display.drawLine(
      3, 28, 8, 28,
      SSD1306_WHITE
    );
    display.drawLine(
      115, 28, 120, 28,
      SSD1306_WHITE
    );
    display.drawPixel(5, 39, SSD1306_WHITE);
    display.drawPixel(117, 39, SSD1306_WHITE);
  }
  else {
    display.drawPixel(4, 17, SSD1306_WHITE);
    display.drawPixel(7, 25, SSD1306_WHITE);
    display.drawPixel(4, 42, SSD1306_WHITE);
    display.drawPixel(9, 51, SSD1306_WHITE);
    display.drawPixel(120, 18, SSD1306_WHITE);
    display.drawPixel(116, 27, SSD1306_WHITE);
    display.drawPixel(121, 42, SSD1306_WHITE);
    display.drawPixel(115, 51, SSD1306_WHITE);
  }
}

// ------------------------------------------------------------
// WORLD-MODE OBSTACLES
// Each obstacle is a 6x6 hazard. They are disabled in Normal
// and Endless modes. Coordinates are deliberately kept away
// from the starting snake position.
// ------------------------------------------------------------

void getWorldObstacle(byte index, int &x, int &y) {
  static const byte positions[4][4][2] = {
    {{20, 20}, {44, 44}, {84, 20}, {104, 44}}, // Jungle vines
    {{20, 44}, {44, 20}, {84, 44}, {104, 20}}, // Desert rocks
    {{20, 28}, {44, 48}, {84, 20}, {104, 40}}, // Neon gates
    {{20, 20}, {44, 40}, {84, 48}, {104, 24}}  // Space asteroids
  };
  if (index > 3) index = 0;
  x = positions[selectedWorld & 3][index][0];
  y = positions[selectedWorld & 3][index][1];
}

bool isWorldObstacleCollision(int x, int y, int w, int h) {
  if (gameMode != WORLD_MODE) return false;
  for (byte i = 0; i < 4; i++) {
    int ox, oy;
    getWorldObstacle(i, ox, oy);
    if (rectanglesOverlap(x, y, w, h, ox, oy, 6, 6)) return true;
  }
  return false;
}

bool snakeHeadHitsWorldObstacle() {
  return isWorldObstacleCollision(
    snakeX[0], snakeY[0], SNAKE_SEGMENT_SIZE, SNAKE_SEGMENT_SIZE
  );
}

void drawWorldObstacles() {
  if (gameMode != WORLD_MODE) return;

  for (byte i = 0; i < 4; i++) {
    int x, y;
    getWorldObstacle(i, x, y);

    if (selectedWorld == 0) {
      // Jungle: thorny vine knot.
      display.drawRoundRect(x, y, 6, 6, 1, SSD1306_WHITE);
      display.drawFastVLine(x + 2, y + 1, 4, SSD1306_WHITE);
      display.drawPixel(x + 4, y + 1, SSD1306_WHITE);
      display.drawPixel(x + 1, y + 4, SSD1306_WHITE);
    } else if (selectedWorld == 1) {
      // Desert: jagged stone.
      display.drawLine(x, y + 5, x + 2, y, SSD1306_WHITE);
      display.drawLine(x + 2, y, x + 4, y + 2, SSD1306_WHITE);
      display.drawLine(x + 4, y + 2, x + 5, y + 5, SSD1306_WHITE);
      display.drawFastHLine(x + 1, y + 5, 4, SSD1306_WHITE);
    } else if (selectedWorld == 2) {
      // Neon City: laser-gate blocks.
      display.drawRect(x, y, 6, 6, SSD1306_WHITE);
      display.drawFastVLine(x + 2, y + 1, 4, SSD1306_WHITE);
      display.drawFastVLine(x + 4, y + 1, 4, SSD1306_WHITE);
    } else {
      // Space: asteroid core and crater pixel.
      display.drawCircle(x + 3, y + 3, 2, SSD1306_WHITE);
      display.drawPixel(x + 2, y + 2, SSD1306_BLACK);
      display.drawPixel(x + 4, y + 3, SSD1306_BLACK);
    }
  }
}

// ------------------------------------------------------------
// WORLD BOSSES
// Boss appears after the player reaches Level 5 in World Mode.
// Each food collected during the fight removes one boss HP.
// The boss periodically warns, then fires a short horizontal
// laser lane. A shield blocks one hit as usual.
// ------------------------------------------------------------

void beginWorldBoss() {
  if (gameMode != WORLD_MODE || bossEncounterStarted) return;
  bossEncounterStarted = true;
  bossActive = true;
  bossHealth = BOSS_MAX_HEALTH;
  bossAttackState = 0;
  nextBossAttackAt = millis() + 2500UL;
  startStatusToast("BOSS APPROACHING!");
  spawnParticleBurst(64, 24, 10);
}

void updateWorldBoss() {
  if (gameMode != WORLD_MODE || !bossActive) return;
  unsigned long now = millis();

  if (bossAttackState == 0 && (long)(now - nextBossAttackAt) >= 0) {
    bossAttackY = random(4, 14) * 4;
    bossAttackState = 1;
    bossAttackStart = now;
  } else if (bossAttackState == 1 && now - bossAttackStart >= 1000UL) {
    bossAttackState = 2;
    bossAttackStart = now;
  } else if (bossAttackState == 2 && now - bossAttackStart >= 550UL) {
    bossAttackState = 0;
    nextBossAttackAt = now + 3500UL;
  }
}

bool snakeHeadHitsBossAttack() {
  if (gameMode != WORLD_MODE || !bossActive || bossAttackState != 2) return false;
  return rectanglesOverlap(
    snakeX[0], snakeY[0], SNAKE_SEGMENT_SIZE, SNAKE_SEGMENT_SIZE,
    1, bossAttackY, SCREEN_WIDTH - 2, 2
  );
}

void drawWorldBoss() {
  if (gameMode != WORLD_MODE || !bossActive) return;

  // Boss emblem and health meter sit just inside the top playfield.
  display.drawRoundRect(8, 12, 13, 11, 2, SSD1306_WHITE);
  display.drawPixel(11, 16, SSD1306_WHITE);
  display.drawPixel(17, 16, SSD1306_WHITE);
  display.drawFastHLine(11, 19, 6, SSD1306_WHITE);
  display.setTextSize(1);
  display.setCursor(26, 13);
  display.print("BOSS");
  display.drawRoundRect(55, 14, 65, 7, 1, SSD1306_WHITE);
  int barWidth = (int)bossHealth * 61 / BOSS_MAX_HEALTH;
  if (barWidth > 0) display.fillRect(57, 16, barWidth, 3, SSD1306_WHITE);

  if (bossAttackState == 1) {
    // Dashed warning lane.
    for (int x = 2; x < SCREEN_WIDTH - 2; x += 8) {
      display.drawFastHLine(x, bossAttackY, 4, SSD1306_WHITE);
    }
    display.setCursor(80, 25);
    display.print("DANGER");
  } else if (bossAttackState == 2) {
    display.drawFastHLine(2, bossAttackY, SCREEN_WIDTH - 4, SSD1306_WHITE);
    display.drawPixel(1, bossAttackY - 1, SSD1306_WHITE);
    display.drawPixel(126, bossAttackY - 1, SSD1306_WHITE);
  }
}

void completeCurrentWorld() {
  if (gameMode != WORLD_MODE) return;

  byte previousWorlds = worldCompletionFlags;
  byte previousSecrets = secretChallengeFlags;

  worldCompletionFlags |= (byte)(1U << (selectedWorld & 3));
  secretChallengeFlags |= 0x02; // Secret: Boss Slayer.
  saveGameProgression();
  updateSurvivalMedals();

  bossActive = false;
  bossAttackState = 0;

  if ((previousSecrets & 0x02) == 0 && allSecretChallengesCompleted()) {
    startStatusToast("PHANTOM UNLOCKED!");
  }

  if (allWorldsCompleted() && previousWorlds != 0x0F) {
    startStatusToast("WORLD MASTER READY");
  } else if ((previousSecrets & 0x02) == 0) {
    startStatusToast("BOSS SLAYER FOUND!");
  } else {
    startStatusToast("BOSS DEFEATED");
  }

  state = VICTORY;
  resultAnimationFrame = 0;
  resultAnimationTimer = millis();
  fireworksTimer = millis();
}

void resetDailyChallengeProgress() {
  dailyFoodsProgress = 0;
  dailyPowerUpsProgress = 0;
  dailyBestComboTier = 0;
  dailyCompletedFlags = 0;
  if (selectedSnakeStyle >= 3 && selectedSnakeStyle <= 5) {
    selectedSnakeStyle = 0;
    saveSelectedSnakeStyle();
  }
  dailyElapsedMs = 0;
  saveDailyChallenges();
}
void saveDailyChallenges() {
  EEPROM.update(
    EEPROM_DAILY_MAGIC_ADDRESS,
    EEPROM_DAILY_MAGIC
  );
  EEPROM.put(
    EEPROM_DAILY_ELAPSED_ADDRESS,
    dailyElapsedMs
  );
  EEPROM.update(
    EEPROM_DAILY_FOODS_ADDRESS,
    dailyFoodsProgress
  );
  EEPROM.update(
    EEPROM_DAILY_POWERUPS_ADDRESS,
    dailyPowerUpsProgress
  );
  EEPROM.update(
    EEPROM_DAILY_COMBO_TIER_ADDRESS,
    dailyBestComboTier
  );
  EEPROM.update(
    EEPROM_DAILY_COMPLETED_ADDRESS,
    dailyCompletedFlags
  );
}
void loadDailyChallenges() {
  if (
    EEPROM.read(EEPROM_DAILY_MAGIC_ADDRESS)
    != EEPROM_DAILY_MAGIC
  ) {
    dailyFoodsProgress = 0;
    dailyPowerUpsProgress = 0;
    dailyBestComboTier = 0;
    dailyCompletedFlags = 0;
    dailyElapsedMs = 0;
    saveDailyChallenges();
  }
  else {
    EEPROM.get(
      EEPROM_DAILY_ELAPSED_ADDRESS,
      dailyElapsedMs
    );
    dailyFoodsProgress =
      EEPROM.read(EEPROM_DAILY_FOODS_ADDRESS);
    dailyPowerUpsProgress =
      EEPROM.read(EEPROM_DAILY_POWERUPS_ADDRESS);
    dailyBestComboTier =
      EEPROM.read(EEPROM_DAILY_COMBO_TIER_ADDRESS);
    dailyCompletedFlags =
      EEPROM.read(EEPROM_DAILY_COMPLETED_ADDRESS);
    if (dailyFoodsProgress > 20) {
      dailyFoodsProgress = 20;
    }
    if (dailyPowerUpsProgress > 3) {
      dailyPowerUpsProgress = 3;
    }
    if (dailyBestComboTier > 5) {
      dailyBestComboTier = 5;
    }
    dailyCompletedFlags &= 0x07;
    if (dailyElapsedMs >= DAILY_CHALLENGE_PERIOD_MS) {
      resetDailyChallengeProgress();
    }
  }
  dailyLastTickMillis = millis();
  dailyLastSaveMillis = millis();
}
void completeDailyChallenge(byte index) {
  if (index >= 3) {
    return;
  }
  byte bit = (byte)(1U << index);
  if (dailyCompletedFlags & bit) {
    return;
  }
  dailyCompletedFlags |= bit;
  saveDailyChallenges();
}
void updateDailyFoodProgress() {
  if (dailyCompletedFlags & 0x01) {
    return;
  }
  if (dailyFoodsProgress < 20) {
    dailyFoodsProgress++;
  }
  if (dailyFoodsProgress >= 20) {
    dailyFoodsProgress = 20;
    completeDailyChallenge(0);
  }
  else {
    saveDailyChallenges();
  }
}
void updateDailyPowerUpProgress() {
  if (dailyCompletedFlags & 0x02) {
    return;
  }
  if (dailyPowerUpsProgress < 3) {
    dailyPowerUpsProgress++;
  }
  if (dailyPowerUpsProgress >= 3) {
    dailyPowerUpsProgress = 3;
    completeDailyChallenge(1);
  }
  else {
    saveDailyChallenges();
  }
}
void updateDailyComboProgress() {
  if (dailyCompletedFlags & 0x04) {
    return;
  }
  if (comboMultiplier > dailyBestComboTier) {
    dailyBestComboTier = comboMultiplier;
  }
  if (dailyBestComboTier >= 3) {
    completeDailyChallenge(2);
  }
  else {
    saveDailyChallenges();
  }
}
void updateDailyChallengesClock() {
  unsigned long now = millis();
  unsigned long delta =
    now - dailyLastTickMillis;
  dailyLastTickMillis = now;
  if (dailyElapsedMs < DAILY_CHALLENGE_PERIOD_MS) {
    if (
      delta >=
      DAILY_CHALLENGE_PERIOD_MS - dailyElapsedMs
    ) {
      dailyElapsedMs = DAILY_CHALLENGE_PERIOD_MS;
      resetDailyChallengeProgress();
    }
    else {
      dailyElapsedMs += delta;
    }
  }
  if (
    millis() - dailyLastSaveMillis >= 60000UL
  ) {
    saveDailyChallenges();
    dailyLastSaveMillis = millis();
  }
}
void drawDailyTaskMark(byte taskIndex, int x, int y) {
  bool completed =
    (dailyCompletedFlags & (1U << taskIndex)) != 0;
  if (completed) {
    display.drawLine(
      x, y + 4,
      x + 3, y + 7,
      SSD1306_WHITE
    );
    display.drawLine(
      x + 3, y + 7,
      x + 10, y,
      SSD1306_WHITE
    );
  }
  else {
    display.drawLine(
      x, y,
      x + 7, y + 7,
      SSD1306_WHITE
    );
    display.drawLine(
      x + 7, y,
      x, y + 7,
      SSD1306_WHITE
    );
  }
}
void drawDailyTaskCard(byte taskIndex, int y, int height) {
  const char *taskNames[3] = {
    "EAT 20 FOODS",
    "COLLECT 3 POWERUPS",
    "REACH COMBO TIER 3"
  };
  const char *skinNames[3] = {
    "FLAME",
    "FROST",
    "TOXIC"
  };
  unsigned int progress = 0;
  byte target = 0;
  if (taskIndex == 0) {
    progress = dailyFoodsProgress;
    target = 20;
  }
  else if (taskIndex == 1) {
    progress = dailyPowerUpsProgress;
    target = 3;
  }
  else {
    progress = dailyBestComboTier;
    if (progress > 3) progress = 3;
    target = 3;
  }
  display.drawRect(6, y, 116, height, SSD1306_WHITE);
  display.setCursor(10, y + 1);
  display.print(taskNames[taskIndex]);
  display.setCursor(10, y + height - 8);
  display.print("PROG ");
  display.print(progress);
  display.print("/");
  display.print(target);
  display.print("  ");
  display.print(skinNames[taskIndex]);
  drawDailyTaskMark(taskIndex, 111, y + height - 7);
}
void drawDailyChallengesScreen(bool currentButtonState) {
  if (dailyPage > 2) dailyPage = 2;
  char page[8];
  snprintf(page, sizeof(page), "%u/3", dailyPage + 1);
  drawArcadeFrame("DAILY CHALLENGE", page);
  unsigned long remaining = dailyElapsedMs >= DAILY_CHALLENGE_PERIOD_MS ? 0 : DAILY_CHALLENGE_PERIOD_MS - dailyElapsedMs;
  display.setCursor(10, 18); display.print("RESET ");
  display.print(remaining / 3600000UL); display.print("H ");
  display.print((remaining % 3600000UL) / 60000UL); display.print("M");
  const char *taskNames[3] = {"EAT 20 FOODS", "GET 3 POWERUPS", "COMBO TIER 3"};
  const char *skinNames[3] = {"FLAME", "FROST", "TOXIC"};
  unsigned int progress = dailyPage == 0 ? dailyFoodsProgress : (dailyPage == 1 ? dailyPowerUpsProgress : dailyBestComboTier);
  byte target = dailyPage == 0 ? 20 : 3;
  if (progress > target) progress = target;
  bool completed = (dailyCompletedFlags & (1U << dailyPage)) != 0;
  display.drawRoundRect(7, 25, 114, 25, 3, SSD1306_WHITE);
  byte frame = (byte)((millis() / 130UL) & 3);
  drawDailySkinPreview((byte)(dailyPage + 3), 11, 33, frame);
  display.drawFastVLine(36, 28, 19, SSD1306_WHITE);
  display.setCursor(42, 29); display.print(taskNames[dailyPage]);
  display.setCursor(42, 37); display.print("PROG "); display.print(progress); display.print('/'); display.print(target);
  display.setCursor(42, 44); display.print(completed ? "SKIN UNLOCKED" : skinNames[dailyPage]);
  drawArcadeButton(5, 54, 36, 8, "PREV", dailyMenuSelection == 0, currentButtonState);
  drawArcadeButton(46, 54, 36, 8, "NEXT", dailyMenuSelection == 1, currentButtonState);
  drawArcadeButton(87, 54, 36, 8, "BACK", dailyMenuSelection == 2, currentButtonState);
  display.display();
}
bool allDifficultiesBeaten() {
  return (
    (difficultyClearFlags & 0x0F) == 0x0F
  );
}
void markDifficultyBeaten() {
  if (selectedDifficulty < 0 || selectedDifficulty > 3) return;
  bool championWasUnlocked = allAchievementsUnlocked();
  byte difficultyBit = (byte)(1U << selectedDifficulty);
  difficultyClearFlags |= difficultyBit;
  EEPROM.update(EEPROM_DIFFICULTY_CLEAR_ADDRESS, difficultyClearFlags);
  if (selectedDifficulty == 1 || selectedDifficulty == 2) {
    if (!isWorldUnlocked(selectedWorld)) selectedWorld = 0;
  }
  EEPROM.update(EEPROM_WORLD_ADDRESS, selectedWorld);
  if (!championWasUnlocked && allAchievementsUnlocked()) {
    startStatusToast("CHAMPION SKIN UNLOCKED!");
  }
}
bool isAchievementUnlocked(byte index) {
  if (index < 8) {
    return (
      achievementFlags & (1U << index)
    );
  }
  if (index == 8) {
    return allDifficultiesBeaten();
  }
  return false;
}
void updateAchievements() {
  bool championWasUnlocked = allAchievementsUnlocked();
  if (lifetimeFoods >= 1) achievementFlags |= (1U << 0);
  if (lifetimeFoods >= 50) achievementFlags |= (1U << 1);
  if (score >= 50) achievementFlags |= (1U << 2);
  if (score >= 100) achievementFlags |= (1U << 3);
  if (lifetimePowerUps >= 5) achievementFlags |= (1U << 4);
  if (comboCount >= 5) achievementFlags |= (1U << 5);
  if (currentLevel >= 10) achievementFlags |= (1U << 6);
  if (gamesPlayed >= 25) achievementFlags |= (1U << 7);
  saveLifetimeStatistics();
  if (!championWasUnlocked && allAchievementsUnlocked()) {
    startStatusToast("CHAMPION SKIN UNLOCKED!");
  }
}
bool rectanglesOverlap(
  int ax,
  int ay,
  int aw,
  int ah,
  int bx,
  int by,
  int bw,
  int bh
) {
  return (
    ax < bx + bw &&
    ax + aw > bx &&
    ay < by + bh &&
    ay + ah > by
  );
}
bool rectanglesTouchOrOverlap(
  int ax,
  int ay,
  int aw,
  int ah,
  int bx,
  int by,
  int bw,
  int bh
) {
  return (
    ax <= bx + bw &&
    ax + aw >= bx &&
    ay <= by + bh &&
    ay + ah >= by
  );
}
int getFoodHitboxX() {
  return foodX;
}
int getFoodHitboxY() {
  return foodY;
}
int getFoodHitboxWidth() {
  return FOOD_SIZE;
}
int getFoodHitboxHeight() {
  return FOOD_SIZE;
}
bool snakeHeadHitsWall(int topBoundary) {
  (void)topBoundary;
  int headX = snakeX[0];
  int headY = snakeY[0];
  bool hitLeft = rectanglesOverlap(
    headX,
    headY,
    SNAKE_SEGMENT_SIZE,
    SNAKE_SEGMENT_SIZE,
    0,
    10,
    1,
    SCREEN_HEIGHT - 10
  );
  bool hitRight = rectanglesOverlap(
    headX,
    headY,
    SNAKE_SEGMENT_SIZE,
    SNAKE_SEGMENT_SIZE,
    SCREEN_WIDTH - 1,
    10,
    1,
    SCREEN_HEIGHT - 10
  );
  bool hitTop = rectanglesOverlap(
    headX,
    headY,
    SNAKE_SEGMENT_SIZE,
    SNAKE_SEGMENT_SIZE,
    0,
    10,
    SCREEN_WIDTH,
    1
  );
  bool hitBottom = rectanglesOverlap(
    headX,
    headY,
    SNAKE_SEGMENT_SIZE,
    SNAKE_SEGMENT_SIZE,
    0,
    SCREEN_HEIGHT - 1,
    SCREEN_WIDTH,
    1
  );
  return (
    hitLeft ||
    hitRight ||
    hitTop ||
    hitBottom
  );
}
bool snakeHeadHitsBody() {
  for (int i = 1; i < snakeLength; i++) {
    if (
      rectanglesOverlap(
        snakeX[0],
        snakeY[0],
        SNAKE_SEGMENT_SIZE,
        SNAKE_SEGMENT_SIZE,
        snakeX[i],
        snakeY[i],
        SNAKE_SEGMENT_SIZE,
        SNAKE_SEGMENT_SIZE
      )
    ) {
      return true;
    }
  }
  return false;
}
bool snakeHeadTouchesFood() {
  return rectanglesOverlap(
    snakeX[0],
    snakeY[0],
    SNAKE_SEGMENT_SIZE,
    SNAKE_SEGMENT_SIZE,
    getFoodHitboxX(),
    getFoodHitboxY(),
    getFoodHitboxWidth(),
    getFoodHitboxHeight()
  );
}
bool snakeHeadTouchesPowerUp() {
  if (!powerUpActiveOnBoard) {
    return false;
  }
  return rectanglesTouchOrOverlap(
    snakeX[0],
    snakeY[0],
    SNAKE_SEGMENT_SIZE,
    SNAKE_SEGMENT_SIZE,
    powerUpX,
    powerUpY,
    POWERUP_HITBOX_SIZE,
    POWERUP_HITBOX_SIZE
  );
}
void resetPowerUpEffects() {
  shieldActive = false;
  slowMotionActive = false;
  doublePointsActive = false;
  powerUpActiveOnBoard = false;
  powerUpEffectStart = 0;
}
void resetSnakeToCenter() {
  snakeLength = 4;
  for (int i = 0; i < snakeLength; i++) {
    snakeX[i] = 64 - i * 4;
    snakeY[i] = 36;
  }
  dirX = 4;
  dirY = 0;
  nextDirX = 4;
  nextDirY = 0;
  directionLocked = false;
  lastMoveTime = millis();
}
void resetGame(bool countGame) {
  score = 0;
  foodsEatenThisRun = 0;
  currentLevel = 1;
  comboCount = 0;
  comboMultiplier = 1;
  comboTimer = 0;
  newRecordThisRun = false;
  eatAnimationActive = false;
  scorePopupActive = false;
  statusToastActive = false;
  for (byte i = 0; i < PARTICLE_COUNT; i++) {
    particleLife[i] = 0;
  }
  resetPowerUpEffects();
  bossActive = false;
  bossEncounterStarted = false;
  bossHealth = BOSS_MAX_HEALTH;
  bossAttackState = 0;
  bossAttackY = 32;
  nextBossAttackAt = 0;
  meteorState = 0;
  meteorCurrentY = -10;
  nextMeteorAt = millis() + 3500UL;
  meteorPauseStarted = 0;
  meteorClockPaused = false;
  resetSnakeToCenter();
  spawnFood(true);
  lastMoveTime = millis();
  if (countGame) {
    if (gamesPlayed < 65535) {
      gamesPlayed++;
    }
    saveLifetimeStatistics();
    updateAchievements();
  }
}
void updateJoystick() {
  int xVal = analogRead(joyX);
  int yVal = analogRead(joyY);
  if (
    xVal > JOYSTICK_LOW &&
    xVal < JOYSTICK_HIGH &&
    yVal > JOYSTICK_LOW &&
    yVal < JOYSTICK_HIGH
  ) {
    directionLocked = false;
    return;
  }
  if (directionLocked) {
    return;
  }
  if (yVal < JOYSTICK_LOW) {
    if (dirY == 0) {
      nextDirX = 0;
      nextDirY = 4;
      directionLocked = true;
    }
  }
  else if (yVal > JOYSTICK_HIGH) {
    if (dirY == 0) {
      nextDirX = 0;
      nextDirY = -4;
      directionLocked = true;
    }
  }
  else if (xVal < JOYSTICK_LOW) {
    if (dirX == 0) {
      nextDirX = 4;
      nextDirY = 0;
      directionLocked = true;
    }
  }
  else if (xVal > JOYSTICK_HIGH) {
    if (dirX == 0) {
      nextDirX = -4;
      nextDirY = 0;
      directionLocked = true;
    }
  }
}
void updateMenuSelection(
  int &selection,
  int maximum,
  bool &ready
) {
  int yVal = analogRead(joyY);
  if (
    yVal > JOYSTICK_LOW &&
    yVal < JOYSTICK_HIGH
  ) {
    ready = true;
  }
  if (!ready) {
    return;
  }
  if (yVal < JOYSTICK_LOW) {
    selection++;
    if (selection > maximum) {
      selection = 0;
    }
    ready = false;
  }
  else if (yVal > JOYSTICK_HIGH) {
    selection--;
    if (selection < 0) {
      selection = maximum;
    }
    ready = false;
  }
}
void updateComboAfterFood() {
  if (
    comboCount > 0 &&
    millis() - comboTimer <= 4000
  ) {
    comboCount++;
  }
  else {
    comboCount = 1;
  }
  comboTimer = millis();
  int previousTier = comboMultiplier;
  comboMultiplier =
    1 + ((comboCount - 1) / 2);
  if (comboMultiplier > 5) {
    comboMultiplier = 5;
  }
  if (comboMultiplier > previousTier) {
    char comboMessage[20];
    snprintf(comboMessage, sizeof(comboMessage), "COMBO TIER %d!", comboMultiplier);
    startStatusToast(comboMessage);
    spawnParticleBurst(snakeX[0] + 2, snakeY[0] + 2, 6);
  }
  if (comboCount > bestCombo) {
    bestCombo = comboCount;
    saveLifetimeStatistics();
  }
  updateDailyComboProgress();
  updateSecretChallenges();
}
void updateComboTimeout() {
  if (
    comboCount > 0 &&
    millis() - comboTimer > 4000
  ) {
    comboCount = 0;
    comboMultiplier = 1;
  }
}
int getFoodDropStandardChance() {
  const byte chances[5] = {
    70, 60, 50, 40, 30
  };
  int tier = comboMultiplier;
  if (tier < 1) tier = 1;
  if (tier > 5) tier = 5;
  return chances[tier - 1];
}
int getFoodDropFivePointChance() {
  const byte chances[5] = {
    20, 27, 33, 40, 45
  };
  int tier = comboMultiplier;
  if (tier < 1) tier = 1;
  if (tier > 5) tier = 5;
  return chances[tier - 1];
}
int getPowerUpDropChance() {
  int tier = comboMultiplier;
  if (tier < 1) tier = 1;
  if (tier > 5) tier = 5;
  return (
    BASE_POWERUP_DROP_CHANCE +
    (tier - 1) * 10
  );
}
void spawnFood(bool chooseRandomType) {
  if (chooseRandomType) {
    int roll = random(100);
    int standardChance =
      getFoodDropStandardChance();
    int fivePointChance =
      getFoodDropFivePointChance();
    if (roll < standardChance) {
      foodType = 0;
    }
    else if (
      roll <
      standardChance + fivePointChance
    ) {
      foodType = 1;
    }
    else {
      foodType = 2;
    }
  }
  else {
    foodType = 0;
  }
  bool valid = false;
  int attempts = 0;
  int oldX = foodX;
  int oldY = foodY;
  while (!valid && attempts < 500) {
    attempts++;
    int candidateX = random(8, 120);
    int candidateY = random(16, 56);
    candidateX = (candidateX / 4) * 4;
    candidateY = (candidateY / 4) * 4;
    valid = true;
    for (int i = 0; i < snakeLength; i++) {
      if (
        rectanglesOverlap(
          candidateX,
          candidateY,
          FOOD_SIZE,
          FOOD_SIZE,
          snakeX[i],
          snakeY[i],
          SNAKE_SEGMENT_SIZE,
          SNAKE_SEGMENT_SIZE
        )
      ) {
        valid = false;
        break;
      }
    }
    if (valid && isWorldObstacleCollision(candidateX, candidateY, FOOD_SIZE, FOOD_SIZE)) {
      valid = false;
    }
    if (
      valid &&
      powerUpActiveOnBoard &&
      rectanglesOverlap(
        candidateX,
        candidateY,
        FOOD_SIZE,
        FOOD_SIZE,
        powerUpX,
        powerUpY,
        POWERUP_HITBOX_SIZE,
        POWERUP_HITBOX_SIZE
      )
    ) {
      valid = false;
    }
    if (valid) {
      foodX = candidateX;
      foodY = candidateY;
    }
  }
  if (!valid) {
    foodX = oldX;
    foodY = oldY;
  }
  foodAnimationTimer = millis();
}
int getFoodPoints() {
  if (foodType == 1) {
    return 5;
  }
  if (foodType == 2) {
    return 10;
  }
  return 1;
}
void drawFood() {
  int x = foodX;
  int y = foodY;
  if (foodType == 0) {
    display.fillCircle(
      x + 1,
      y + 1,
      1,
      SSD1306_WHITE
    );
  }
  else if (foodType == 1) {
    display.drawPixel(
      x + 1,
      y,
      SSD1306_WHITE
    );
    display.drawPixel(
      x,
      y + 1,
      SSD1306_WHITE
    );
    display.drawPixel(
      x + 1,
      y + 1,
      SSD1306_WHITE
    );
    display.drawPixel(
      x + 2,
      y + 1,
      SSD1306_WHITE
    );
    display.drawPixel(
      x + 1,
      y + 2,
      SSD1306_WHITE
    );
  }
  else {
    display.drawPixel(
      x,
      y,
      SSD1306_WHITE
    );
    display.drawPixel(
      x + 2,
      y,
      SSD1306_WHITE
    );
    display.drawPixel(
      x + 1,
      y + 1,
      SSD1306_WHITE
    );
    display.drawPixel(
      x,
      y + 2,
      SSD1306_WHITE
    );
    display.drawPixel(
      x + 2,
      y + 2,
      SSD1306_WHITE
    );
  }
}
void spawnPowerUp() {
  if (powerUpActiveOnBoard) {
    return;
  }
  bool valid = false;
  int attempts = 0;
  while (!valid && attempts < 100) {
    attempts++;
    powerUpX = random(2, 30) * 4;
    powerUpY = random(4, 14) * 4;
    valid = true;
    for (int i = 0; i < snakeLength; i++) {
      if (
        rectanglesOverlap(
          powerUpX,
          powerUpY,
          POWERUP_HITBOX_SIZE,
          POWERUP_HITBOX_SIZE,
          snakeX[i],
          snakeY[i],
          SNAKE_SEGMENT_SIZE,
          SNAKE_SEGMENT_SIZE
        )
      ) {
        valid = false;
        break;
      }
    }
    if (valid && isWorldObstacleCollision(powerUpX, powerUpY, POWERUP_HITBOX_SIZE, POWERUP_HITBOX_SIZE)) {
      valid = false;
    }
    if (
      valid &&
      rectanglesOverlap(
        powerUpX,
        powerUpY,
        POWERUP_HITBOX_SIZE,
        POWERUP_HITBOX_SIZE,
        getFoodHitboxX(),
        getFoodHitboxY(),
        getFoodHitboxWidth(),
        getFoodHitboxHeight()
      )
    ) {
      valid = false;
    }
  }
  if (!valid) {
    return;
  }
  powerUpType = (PowerUpType)random(3);
  powerUpSpawnTime = millis();
  powerUpActiveOnBoard = true;
}
void drawPowerUp() {
  if (!powerUpActiveOnBoard) {
    return;
  }
  if (
    millis() - powerUpSpawnTime >
    POWERUP_BOARD_DURATION
  ) {
    powerUpActiveOnBoard = false;
    return;
  }
  display.drawRect(
    powerUpX,
    powerUpY,
    8,
    8,
    SSD1306_WHITE
  );
  display.setCursor(
    powerUpX + 1,
    powerUpY + 1
  );
  if (powerUpType == SHIELD) {
    display.print("S");
  }
  else if (powerUpType == SLOW_MOTION) {
    display.print("T");
  }
  else {
    display.print("2");
  }
}
void collectPowerUp() {
  powerUpActiveOnBoard = false;
  powerUpEffectStart = millis();
  if (lifetimePowerUps < 65535) {
    lifetimePowerUps++;
  }
  if (powerUpType == SHIELD) {
    shieldActive = true;
    startStatusToast("SHIELD ACTIVATED!");
  }
  else if (powerUpType == SLOW_MOTION) {
    slowMotionActive = true;
    startStatusToast("SLOW MOTION!");
  }
  else {
    doublePointsActive = true;
    startStatusToast("DOUBLE POINTS!");
  }
  spawnParticleBurst(
    snakeX[0] + SNAKE_SEGMENT_SIZE / 2,
    snakeY[0] + SNAKE_SEGMENT_SIZE / 2,
    10
  );
  updateDailyPowerUpProgress();
  saveLifetimeStatistics();
  updateAchievements();
}
void updateTimedEffects() {
  if (
    powerUpEffectStart != 0 &&
    millis() - powerUpEffectStart >
    POWERUP_EFFECT_DURATION
  ) {
    bool hadEffect =
      shieldActive || slowMotionActive || doublePointsActive;
    shieldActive = false;
    slowMotionActive = false;
    doublePointsActive = false;
    powerUpEffectStart = 0;
    if (hadEffect) {
      startStatusToast("POWER-UP ENDED");
    }
  }
  if (
    powerUpActiveOnBoard &&
    millis() - powerUpSpawnTime >
    POWERUP_BOARD_DURATION
  ) {
    powerUpActiveOnBoard = false;
  }
}
void addScore(int points) {
  long newScore = (long)score + points;
  if (newScore > MAX_SCORE) {
    newScore = MAX_SCORE;
  }
  score = (int)newScore;
  updateHighScore();
  updateSecretChallenges();
}
void processFoodScore() {
  updateComboAfterFood();
  int points = getFoodPoints();
  if (doublePointsActive) {
    points *= 2;
  }
  addScore(points);
  startScorePopup(eatAnimationX, eatAnimationY, points);
  spawnParticleBurst(eatAnimationX, eatAnimationY, 8);
  foodsEatenThisRun++;
  currentLevel =
    1 + foodsEatenThisRun / 5;
  if (gameMode == ENDLESS_MODE) {
    if (currentLevel > 9999) currentLevel = 9999;
  } else if (currentLevel > 10) {
    currentLevel = 10;
  }
  if (gameMode == WORLD_MODE && currentLevel >= 5 && !bossEncounterStarted) {
    beginWorldBoss();
  }
  if (lifetimeFoods < 4294967295UL) {
    lifetimeFoods++;
  }
  updateDailyFoodProgress();
  if (foodsEatenThisRun % 5 == 0) {
    addScore(5);
    if (bonusRewards < 65535) {
      bonusRewards++;
    }
    startStatusToast("LEVEL UP! +10 BONUS");
    spawnParticleBurst(eatAnimationX, eatAnimationY, 10);
  }
  if (
    foodsEatenThisRun % 5 == 0 &&
    currentLevel > 1
  ) {
    addScore(5);
  }
  saveLifetimeStatistics();
  updateAchievements();

  if (gameMode == WORLD_MODE && bossActive && bossHealth > 0) {
    bossHealth--;
    char bossMessage[16];
    snprintf(bossMessage, sizeof(bossMessage), "BOSS HP %u", bossHealth);
    startStatusToast(bossMessage);
    if (bossHealth == 0) {
      completeCurrentWorld();
    }
  }
  updateSecretChallenges();
}
int getMovementInterval() {
  unsigned long interval =
    baseIntervals[selectedDifficulty];
  unsigned long reduction =
    (unsigned long)score * 3UL;
  if (interval > reduction) {
    interval -= reduction;
  }
  else {
    interval = minimumIntervals[selectedDifficulty];
  }
  if (
    interval <
    minimumIntervals[selectedDifficulty]
  ) {
    interval =
      minimumIntervals[selectedDifficulty];
  }
  if (slowMotionActive) {
    interval = interval * 3UL / 2UL;
  }
  return (int)interval;
}
void drawAnimatedDailySkinSegment(
  int x,
  int y,
  int segmentIndex,
  byte style,
  byte frame
) {
  byte pulse = (frame + segmentIndex) & 3;
  if (style == 3) {
    display.fillRect(x, y, SNAKE_SEGMENT_SIZE, SNAKE_SEGMENT_SIZE, SSD1306_WHITE);
    if (pulse == 0) {
      display.drawLine(x + 1, y + 1, x + 1, y + 2, SSD1306_BLACK);
      display.drawPixel(x + 2, y + 2, SSD1306_BLACK);
    } else if (pulse == 1) {
      display.drawLine(x + 2, y + 1, x + 2, y + 2, SSD1306_BLACK);
      display.drawPixel(x + 1, y + 1, SSD1306_BLACK);
    } else if (pulse == 2) {
      display.drawLine(x + 1, y + 2, x + 2, y + 2, SSD1306_BLACK);
      display.drawPixel(x + 2, y + 1, SSD1306_BLACK);
    } else {
      display.drawLine(x + 1, y + 1, x + 2, y + 1, SSD1306_BLACK);
      display.drawPixel(x + 1, y + 2, SSD1306_BLACK);
    }
    if (pulse == 0) {
      display.drawPixel(x + 1, y - 2, SSD1306_WHITE);
      display.drawPixel(x + 1, y - 1, SSD1306_WHITE);
      display.drawPixel(x + 3, y - 1, SSD1306_WHITE);
    } else if (pulse == 1) {
      display.drawPixel(x + 2, y - 2, SSD1306_WHITE);
      display.drawPixel(x + 2, y - 1, SSD1306_WHITE);
      display.drawPixel(x, y - 1, SSD1306_WHITE);
    } else if (pulse == 2) {
      display.drawPixel(x, y - 2, SSD1306_WHITE);
      display.drawPixel(x, y - 1, SSD1306_WHITE);
      display.drawPixel(x + 2, y - 1, SSD1306_WHITE);
    } else {
      display.drawPixel(x + 3, y - 2, SSD1306_WHITE);
      display.drawPixel(x + 3, y - 1, SSD1306_WHITE);
      display.drawPixel(x + 1, y - 1, SSD1306_WHITE);
    }
  }
  else if (style == 4) {
    display.drawRect(x, y, SNAKE_SEGMENT_SIZE, SNAKE_SEGMENT_SIZE, SSD1306_WHITE);
    if (pulse & 1) {
      display.drawLine(x + 1, y + 1, x + 2, y + 2, SSD1306_WHITE);
      display.drawLine(x + 2, y + 1, x + 1, y + 2, SSD1306_WHITE);
    } else {
      display.drawLine(x + 1, y + 1, x + 2, y + 1, SSD1306_WHITE);
      display.drawLine(x + 1, y + 2, x + 2, y + 2, SSD1306_WHITE);
    }
    if (pulse == 0) {
      display.drawPixel(x + 1, y - 2, SSD1306_WHITE);
      display.drawPixel(x + 2, y - 2, SSD1306_WHITE);
    } else if (pulse == 1) {
      display.drawPixel(x + 5, y + 1, SSD1306_WHITE);
      display.drawPixel(x + 5, y + 2, SSD1306_WHITE);
    } else if (pulse == 2) {
      display.drawPixel(x + 1, y + 5, SSD1306_WHITE);
      display.drawPixel(x + 2, y + 5, SSD1306_WHITE);
    } else {
      display.drawPixel(x - 2, y + 1, SSD1306_WHITE);
      display.drawPixel(x - 2, y + 2, SSD1306_WHITE);
    }
  }
  else if (style == 5) {
    display.fillRect(x, y, SNAKE_SEGMENT_SIZE, SNAKE_SEGMENT_SIZE, SSD1306_WHITE);
    if (pulse & 1) {
      display.drawPixel(x + 1, y + 1, SSD1306_BLACK);
      display.drawPixel(x + 2, y + 2, SSD1306_BLACK);
    } else {
      display.drawPixel(x + 2, y + 1, SSD1306_BLACK);
      display.drawPixel(x + 1, y + 2, SSD1306_BLACK);
    }
    if (pulse == 0) display.drawCircle(x + 4, y - 1, 1, SSD1306_WHITE);
    else if (pulse == 2) display.drawCircle(x - 1, y - 2, 1, SSD1306_WHITE);
    else if (pulse == 3) display.drawPixel(x + 4, y - 3, SSD1306_WHITE);
  }
  else if (style == 6) {
    // CHAMPION: crown crest and bright outline.
    display.drawRoundRect(x, y, SNAKE_SEGMENT_SIZE, SNAKE_SEGMENT_SIZE, 1, SSD1306_WHITE);
    display.drawPixel(x + 1, y + 1, SSD1306_WHITE);
    display.drawPixel(x + 2, y + 2, SSD1306_WHITE);
    if (pulse == 0 || pulse == 2) {
      display.drawPixel(x + 1, y - 2, SSD1306_WHITE);
      display.drawPixel(x + 2, y - 1, SSD1306_WHITE);
      display.drawPixel(x + 3, y - 2, SSD1306_WHITE);
    }
  }
  else if (style == 7) {
    // PHANTOM: hollow body with a shifting central ghost mark.
    display.drawRoundRect(x, y, SNAKE_SEGMENT_SIZE, SNAKE_SEGMENT_SIZE, 1, SSD1306_WHITE);
    if (pulse & 1) {
      display.drawPixel(x + 1, y + 1, SSD1306_WHITE);
      display.drawPixel(x + 2, y + 1, SSD1306_WHITE);
    } else {
      display.drawPixel(x + 1, y + 2, SSD1306_WHITE);
      display.drawPixel(x + 2, y + 2, SSD1306_WHITE);
    }
    if (pulse == 0) display.drawPixel(x + 2, y - 2, SSD1306_WHITE);
    else if (pulse == 1) display.drawPixel(x + 4, y + 1, SSD1306_WHITE);
    else if (pulse == 2) display.drawPixel(x + 1, y + 5, SSD1306_WHITE);
    else display.drawPixel(x - 2, y + 2, SSD1306_WHITE);
  }
  else {
    // WORLD MASTER: solid core with four-point star pulses.
    display.fillRect(x, y, SNAKE_SEGMENT_SIZE, SNAKE_SEGMENT_SIZE, SSD1306_WHITE);
    display.drawPixel(x + 1, y + 1, SSD1306_BLACK);
    display.drawPixel(x + 2, y + 2, SSD1306_BLACK);
    if (pulse == 0) {
      display.drawPixel(x + 1, y - 2, SSD1306_WHITE);
      display.drawPixel(x + 2, y - 1, SSD1306_WHITE);
      display.drawPixel(x + 3, y - 2, SSD1306_WHITE);
    } else if (pulse == 2) {
      display.drawPixel(x + 5, y + 1, SSD1306_WHITE);
      display.drawPixel(x + 4, y + 2, SSD1306_WHITE);
    }
  }
}
void drawDailySkinPreview(byte style, int x, int y, byte frame) {
  const int cellSize = 5;
  const int cellGap = 2;
  for (byte i = 0; i < 3; i++) {
    int sx = x + i * (cellSize + cellGap);
    byte pulse = (frame + i) & 3;
    if (style == 0) {
      display.fillRect(sx, y, cellSize, cellSize, SSD1306_WHITE);
    } else if (style == 1) {
      display.fillCircle(sx + 2, y + 2, 2, SSD1306_WHITE);
    } else if (style == 2) {
      display.drawRect(sx, y, cellSize, cellSize, SSD1306_WHITE);
      display.drawPixel(sx + 2, y + 2, SSD1306_WHITE);
    } else if (style == 3) {
      display.fillRect(sx, y, cellSize, cellSize, SSD1306_WHITE);
      if (pulse & 1) {
        display.drawLine(sx + 1, y + 1, sx + 1, y + 3, SSD1306_BLACK);
        display.drawPixel(sx + 3, y + 2, SSD1306_BLACK);
      } else {
        display.drawLine(sx + 3, y + 1, sx + 3, y + 3, SSD1306_BLACK);
        display.drawPixel(sx + 1, y + 2, SSD1306_BLACK);
      }
      if (pulse == 0) display.drawPixel(sx + 2, y - 2, SSD1306_WHITE);
      else if (pulse == 1) display.drawPixel(sx + 3, y - 2, SSD1306_WHITE);
      else if (pulse == 2) display.drawPixel(sx, y - 2, SSD1306_WHITE);
      else display.drawPixel(sx + 4, y - 2, SSD1306_WHITE);
    } else if (style == 4) {
      display.drawRect(sx, y, cellSize, cellSize, SSD1306_WHITE);
      if (pulse & 1) {
        display.drawLine(sx + 1, y + 1, sx + 3, y + 3, SSD1306_WHITE);
        display.drawLine(sx + 3, y + 1, sx + 1, y + 3, SSD1306_WHITE);
      } else {
        display.drawLine(sx + 2, y + 1, sx + 2, y + 3, SSD1306_WHITE);
        display.drawLine(sx + 1, y + 2, sx + 3, y + 2, SSD1306_WHITE);
      }
      if (pulse == 0) display.drawPixel(sx + 2, y - 2, SSD1306_WHITE);
      else if (pulse == 1) display.drawPixel(sx + 6, y + 2, SSD1306_WHITE);
      else if (pulse == 2) display.drawPixel(sx + 2, y + 6, SSD1306_WHITE);
      else display.drawPixel(sx - 2, y + 2, SSD1306_WHITE);
    } else if (style == 5) {
      display.fillRect(sx, y, cellSize, cellSize, SSD1306_WHITE);
      if (pulse & 1) {
        display.drawPixel(sx + 1, y + 1, SSD1306_BLACK);
        display.drawPixel(sx + 3, y + 3, SSD1306_BLACK);
      } else {
        display.drawPixel(sx + 3, y + 1, SSD1306_BLACK);
        display.drawPixel(sx + 1, y + 3, SSD1306_BLACK);
      }
      if (pulse == 0) display.drawCircle(sx + 2, y - 1, 1, SSD1306_WHITE);
      if (pulse == 2) display.drawCircle(sx + 6, y + 2, 1, SSD1306_WHITE);
    } else if (style == 6) {
      display.drawRect(sx, y, cellSize, cellSize, SSD1306_WHITE);
      display.drawPixel(sx + 2, y + 2, SSD1306_WHITE);
      if (pulse & 1) {
        display.drawPixel(sx + 1, y - 2, SSD1306_WHITE);
        display.drawPixel(sx + 2, y - 1, SSD1306_WHITE);
        display.drawPixel(sx + 3, y - 2, SSD1306_WHITE);
      } else {
        display.drawPixel(sx + 2, y - 2, SSD1306_WHITE);
        display.drawPixel(sx + 1, y - 1, SSD1306_WHITE);
        display.drawPixel(sx + 3, y - 1, SSD1306_WHITE);
      }
    } else if (style == 7) {
      display.drawRoundRect(sx, y, cellSize, cellSize, 1, SSD1306_WHITE);
      if (pulse & 1) display.drawFastVLine(sx + 2, y + 1, 3, SSD1306_WHITE);
      else display.drawFastHLine(sx + 1, y + 2, 3, SSD1306_WHITE);
      if (pulse == 0) display.drawPixel(sx + 2, y - 2, SSD1306_WHITE);
      if (pulse == 2) display.drawPixel(sx + 2, y + 6, SSD1306_WHITE);
    } else {
      display.fillRect(sx, y, cellSize, cellSize, SSD1306_WHITE);
      display.drawPixel(sx + 1, y + 1, SSD1306_BLACK);
      display.drawPixel(sx + 3, y + 3, SSD1306_BLACK);
      if (pulse == 0) {
        display.drawPixel(sx + 2, y - 2, SSD1306_WHITE);
        display.drawPixel(sx + 1, y - 1, SSD1306_WHITE);
        display.drawPixel(sx + 3, y - 1, SSD1306_WHITE);
      } else if (pulse == 2) {
        display.drawPixel(sx + 2, y + 6, SSD1306_WHITE);
      }
    }
  }
}
void drawSnake() {
  byte skinFrame = (byte)((millis() / 110UL) & 3);
  for (int i = 1; i < snakeLength; i++) {
    int x = snakeX[i];
    int y = snakeY[i];
    if (selectedSnakeStyle <= 2) {
      if (selectedSnakeStyle == 0) {
        display.fillRect(x, y, SNAKE_SEGMENT_SIZE,
                         SNAKE_SEGMENT_SIZE, SSD1306_WHITE);
      }
      else if (selectedSnakeStyle == 1) {
        display.fillCircle(x + 2, y + 2, 1, SSD1306_WHITE);
      }
      else {
        display.drawRect(x, y, SNAKE_SEGMENT_SIZE,
                         SNAKE_SEGMENT_SIZE, SSD1306_WHITE);
      }
    }
    else {
      drawAnimatedDailySkinSegment(
        x, y, i, (byte)selectedSnakeStyle, skinFrame
      );
    }
  }
  int headX = snakeX[0];
  int headY = snakeY[0];
  if (selectedSnakeStyle <= 2) {
    if (selectedSnakeStyle == 2) {
      display.drawRect(headX, headY, SNAKE_SEGMENT_SIZE,
                       SNAKE_SEGMENT_SIZE, SSD1306_WHITE);
    }
    else {
      display.fillRect(headX, headY, SNAKE_SEGMENT_SIZE,
                       SNAKE_SEGMENT_SIZE, SSD1306_WHITE);
    }
  }
  else {
    drawAnimatedDailySkinSegment(
      headX, headY, 0, (byte)selectedSnakeStyle, skinFrame
    );
  }
  if (selectedSnakeStyle == 3) {
    if (skinFrame == 0 || skinFrame == 2) {
      display.drawPixel(headX + 1, headY - 1, SSD1306_WHITE);
      display.drawPixel(headX + 2, headY - 2, SSD1306_WHITE);
    }
  }
  else if (selectedSnakeStyle == 4) {
    if (skinFrame == 0 || skinFrame == 3) {
      display.drawPixel(headX + 1, headY - 2, SSD1306_WHITE);
      display.drawPixel(headX + 2, headY - 1, SSD1306_WHITE);
    }
  }
  else if (selectedSnakeStyle == 5) {
    if (skinFrame == 1 || skinFrame == 3) {
      display.drawCircle(headX + 4, headY - 1, 1, SSD1306_WHITE);
    }
  }
  if (equippedAccessory > 0 && isAccessoryUnlocked(equippedAccessory)) {
    drawAccessory(equippedAccessory, headX, headY, SSD1306_WHITE);
  }
  drawPowerUpAura();
  uint16_t eyeColor =
    (selectedSnakeStyle == 2) ? SSD1306_WHITE : SSD1306_BLACK;
  if (dirX > 0) {
    display.drawPixel(headX + 2, headY + 1, eyeColor);
    display.drawPixel(headX + 2, headY + 2, eyeColor);
  }
  else if (dirX < 0) {
    display.drawPixel(headX + 1, headY + 1, eyeColor);
    display.drawPixel(headX + 1, headY + 2, eyeColor);
  }
  else if (dirY > 0) {
    display.drawPixel(headX + 1, headY + 2, eyeColor);
    display.drawPixel(headX + 2, headY + 2, eyeColor);
  }
  else if (dirY < 0) {
    display.drawPixel(headX + 1, headY + 1, eyeColor);
    display.drawPixel(headX + 2, headY + 1, eyeColor);
  }
}
void spawnParticleBurst(int x, int y, byte count) {
  if (count > PARTICLE_COUNT) count = PARTICLE_COUNT;
  for (byte n = 0; n < count; n++) {
    byte slot = 255;
    for (byte i = 0; i < PARTICLE_COUNT; i++) {
      if (particleLife[i] == 0) {
        slot = i;
        break;
      }
    }
    if (slot == 255) {
      slot = (byte)random(PARTICLE_COUNT);
    }
    particleX[slot] = x;
    particleY[slot] = y;
    particleVX[slot] = random(-2, 3);
    particleVY[slot] = random(-2, 3);
    if (particleVX[slot] == 0 && particleVY[slot] == 0) {
      particleVY[slot] = -1;
    }
    particleLife[slot] = (byte)random(4, 8);
  }
}
void updateParticles() {
  unsigned long now = millis();
  if (now - particleUpdateTimer < 38) {
    return;
  }
  particleUpdateTimer = now;
  for (byte i = 0; i < PARTICLE_COUNT; i++) {
    if (particleLife[i] == 0) {
      continue;
    }
    particleX[i] += particleVX[i];
    particleY[i] += particleVY[i];
    if (particleVY[i] < 2) {
      particleVY[i]++;
    }
    particleLife[i]--;
    if (
      particleX[i] < 1 || particleX[i] >= SCREEN_WIDTH - 1 ||
      particleY[i] < 11 || particleY[i] >= SCREEN_HEIGHT - 1
    ) {
      particleLife[i] = 0;
    }
  }
}
void drawParticles() {
  for (byte i = 0; i < PARTICLE_COUNT; i++) {
    if (particleLife[i] == 0) {
      continue;
    }
    display.drawPixel(
      particleX[i],
      particleY[i],
      SSD1306_WHITE
    );
    if (particleLife[i] >= 5) {
      display.drawPixel(
        particleX[i] + 1,
        particleY[i],
        SSD1306_WHITE
      );
    }
  }
}
void startScorePopup(int x, int y, int points) {
  snprintf(
    scorePopupText,
    sizeof(scorePopupText),
    "+%d",
    points
  );
  scorePopupX = x - 5;
  scorePopupY = y - 5;
  if (scorePopupX < 2) scorePopupX = 2;
  if (scorePopupX > 108) scorePopupX = 108;
  if (scorePopupY < 13) scorePopupY = 13;
  if (scorePopupY > 54) scorePopupY = 54;
  scorePopupStart = millis();
  scorePopupActive = true;
}
void startStatusToast(const char *message) {
  snprintf(
    statusToastText,
    sizeof(statusToastText),
    "%s",
    message
  );
  statusToastStart = millis();
  statusToastActive = true;
}
void drawFloatingMessages() {
  unsigned long now = millis();
  if (scorePopupActive) {
    unsigned long age = now - scorePopupStart;
    if (age > 650) {
      scorePopupActive = false;
    }
    else {
      int rise = age / 110;
      display.setTextColor(SSD1306_WHITE);
      display.setCursor(scorePopupX, scorePopupY - rise);
      display.print(scorePopupText);
    }
  }
  if (statusToastActive) {
    unsigned long age = now - statusToastStart;
    if (age > 900) {
      statusToastActive = false;
    }
    else {
      int16_t x1, y1;
      uint16_t w, h;
      display.getTextBounds(
        statusToastText, 0, 0, &x1, &y1, &w, &h
      );
      int boxWidth = (int)w + 10;
      if (boxWidth > 118) boxWidth = 118;
      int boxX = (SCREEN_WIDTH - boxWidth) / 2;
      display.fillRect(boxX, 12, boxWidth, 11, SSD1306_BLACK);
      display.drawRect(boxX, 12, boxWidth, 11, SSD1306_WHITE);
      display.setCursor(boxX + 5, 14);
      display.print(statusToastText);
    }
  }
}
void drawPowerUpAura() {
  if (!shieldActive) {
    return;
  }
  int cx = snakeX[0] + SNAKE_SEGMENT_SIZE / 2;
  int cy = snakeY[0] + SNAKE_SEGMENT_SIZE / 2;
  byte pulse = (byte)((millis() / 100UL) & 1);
  display.drawCircle(
    cx, cy,
    pulse ? 4 : 5,
    SSD1306_WHITE
  );
  if (pulse) {
    display.drawPixel(cx, cy - 6, SSD1306_WHITE);
    display.drawPixel(cx, cy + 6, SSD1306_WHITE);
    display.drawPixel(cx - 6, cy, SSD1306_WHITE);
    display.drawPixel(cx + 6, cy, SSD1306_WHITE);
  }
}
void drawGameHud() {
  display.fillRect(0, 0, SCREEN_WIDTH, 10, SSD1306_BLACK);
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);

  display.setCursor(1, 1); display.print("S"); display.print(score);
  display.setCursor(43, 1); display.print("L"); display.print(currentLevel);
  display.setCursor(72, 1); display.print("C"); display.print(comboMultiplier);
  display.setCursor(96, 1);
  if (practiceMode) display.print("P");
  else if (gameMode == WORLD_MODE) display.print("W");
  else if (gameMode == ENDLESS_MODE) display.print("\x7E");
  else if (selectedDifficulty == 0) display.print("E");
  else if (selectedDifficulty == 1) display.print("N");
  else if (selectedDifficulty == 2) display.print("H");
  else display.print("X");

  display.setCursor(116, 1);
  if (shieldActive) display.print("S");
  else if (slowMotionActive) display.print("T");
  else if (doublePointsActive) display.print("2");
  else display.print("-");

  display.drawRect(1, 8, 60, 2, SSD1306_WHITE);
  if (comboCount > 0) {
    unsigned long elapsed = millis() - comboTimer;
    if (elapsed < 4000UL) {
      int w = (int)((4000UL - elapsed) * 56UL / 4000UL);
      if (w > 0) display.fillRect(3, 9, w, 1, SSD1306_WHITE);
    }
  }
  display.drawRect(67, 8, 60, 2, SSD1306_WHITE);
  int foodsIntoLevel = foodsEatenThisRun % 5;
  int levelWidth = currentLevel >= 10 ? 56 : (foodsIntoLevel * 56 / 5);
  if (levelWidth > 0) display.fillRect(69, 9, levelWidth, 1, SSD1306_WHITE);
}
void drawEatAnimation() {
  if (!eatAnimationActive) {
    return;
  }
  unsigned long elapsed =
    millis() - eatAnimationStart;
  if (elapsed > 250) {
    eatAnimationActive = false;
    return;
  }
  int radius = 2 + elapsed / 60;
  display.drawCircle(
    eatAnimationX,
    eatAnimationY,
    radius,
    SSD1306_WHITE
  );
}
void drawVictoryFireworks() {
  unsigned long now = millis();
  if (now - fireworksTimer >= 90) {
    fireworksTimer = now;
    resultAnimationFrame = (resultAnimationFrame + 1) % 8;
  }
  byte phase = resultAnimationFrame;
  int radius = 3 + (phase % 4) * 2;
  const int dx[8] = {1, 1, 0, -1, -1, -1, 0, 1};
  const int dy[8] = {0, 1, 1, 1, 0, -1, -1, -1};
  const int cx[2] = {18, 110};
  for (byte burst = 0; burst < 2; burst++) {
    display.drawCircle(cx[burst], 28, radius, SSD1306_WHITE);
    for (byte ray = 0; ray < 8; ray++) {
      display.drawLine(cx[burst] + dx[ray] * (radius + 1), 28 + dy[ray] * (radius + 1),
                       cx[burst] + dx[ray] * (radius + 4), 28 + dy[ray] * (radius + 4), SSD1306_WHITE);
    }
  }
  if (phase & 1) {
    display.drawPixel(42, 20, SSD1306_WHITE);
    display.drawPixel(84, 37, SSD1306_WHITE);
    display.drawPixel(64, 17, SSD1306_WHITE);
  } else {
    display.drawPixel(45, 38, SSD1306_WHITE);
    display.drawPixel(82, 19, SSD1306_WHITE);
    display.drawPixel(64, 42, SSD1306_WHITE);
  }
}
void drawGameOverAnimation() {
  unsigned long now = millis();
  if (now - resultAnimationTimer >= 100) {
    resultAnimationTimer = now;
    resultAnimationFrame = (resultAnimationFrame + 1) % 8;
  }
  int cx = 64, cy = 26;
  int radius = 2 + (resultAnimationFrame % 4) * 2;
  const int dx[8] = {1, 1, 0, -1, -1, -1, 0, 1};
  const int dy[8] = {0, 1, 1, 1, 0, -1, -1, -1};
  display.drawCircle(cx, cy, radius, SSD1306_WHITE);
  for (byte ray = 0; ray < 8; ray++) {
    display.drawLine(cx + dx[ray] * (radius + 1), cy + dy[ray] * (radius + 1),
                     cx + dx[ray] * (radius + 4), cy + dy[ray] * (radius + 4), SSD1306_WHITE);
  }
  if (resultAnimationFrame & 1) {
    display.drawPixel(40, 27, SSD1306_WHITE);
    display.drawPixel(88, 27, SSD1306_WHITE);
    display.drawPixel(64, 12, SSD1306_WHITE);
  }
}
void playCrashAnimation() {
  for (int i = 0; i < 4; i++) {
    display.clearDisplay();
    display.setTextSize(2);
    display.setTextColor(SSD1306_WHITE);
    drawCenteredText(
      "CRASH!",
      22
    );
    display.display();
    delay(100);
    display.clearDisplay();
    display.display();
    delay(70);
  }
}
void drawPauseMenu(bool inGame, bool currentButtonState) {
  drawArcadeFrame("PAUSED", "GAME HALTED");
  display.drawRoundRect(10, 19, 108, 11, 3, SSD1306_WHITE);
  if (inGame) {
    char info[24];
    snprintf(info, sizeof(info), "SCORE %d   LEVEL %d", score, currentLevel);
    drawCenteredText(info, 21);
  } else {
    drawCenteredText("TUTORIAL SESSION", 21);
  }
  const char *normal[3] = {"RESUME", "QUIT", "PRACTICE"};
  const char *practice[2] = {"RESUME", "EXIT PRACTICE"};
  const char *tutorial[2] = {"RESUME", "QUIT"};
  bool inTutorial = (returnState == TUTORIAL);
  int count = (inTutorial || (inGame && practiceMode)) ? 2 : 3;
  for (int i = 0; i < count; i++) {
    int y = count == 3 ? 33 + i * 9 : 36 + i * 12;
    const char *label = inTutorial ? tutorial[i] : ((inGame && practiceMode) ? practice[i] : normal[i]);
    drawArcadeButton(17, y, 94, 8, label, pauseSelection == i, currentButtonState);
  }
  display.display();
}
void drawSettingsMenu(bool currentButtonState) {
  char page[8];
  snprintf(page, sizeof(page), "%u/4", settingsPage + 1);
  drawArcadeFrame("SETTINGS", page);

  const char *labels0[3] = {"DIFFICULTY", "WORLDS", "DAILY TASKS"};
  const char *labels1[3] = {"ACHIEVEMENTS", "STATISTICS", "SECRET QUESTS"};
  const char *labels2[2] = {"SNAKE GARAGE", "RETURN TO MENU"};
  const char *labels3[2] = {"MEDAL COLLECTION", "RETURN TO MENU"};

  const char **labels = settingsPage == 0 ? labels0 :
                        (settingsPage == 1 ? labels1 :
                        (settingsPage == 2 ? labels2 : labels3));
  int count = (settingsPage == 0 || settingsPage == 1) ? 3 : 2;

  // Evenly spaced taller buttons; no footer text competes with them.
  for (int i = 0; i < count; i++) {
    int y = count == 3 ? 19 + i * 13 : 23 + i * 18;
    int height = count == 3 ? 11 : 14;
    drawArcadeButton(10, y, 108, height, labels[i], settingsSelection == i, currentButtonState);
  }

  display.display();
}

void drawModeSelectMenu(bool currentButtonState) {
  drawArcadeFrame("PLAY MODE", "");
  const char *labels[4] = {
    "NORMAL GAME", "WORLD MODE", "ENDLESS", "BACK"
  };
  for (byte i = 0; i < 4; i++) {
    int y = 17 + i * 10;
    drawArcadeButton(13, y, 102, 9, labels[i], modeSelection == i, currentButtonState);
  }
  display.setCursor(10, 58);
  if (modeSelection == 0) {
    display.print("NORMAL BEST ");
    display.print((unsigned int)getDifficultyBestScore((byte)selectedDifficulty));
  }
  else if (modeSelection == 1) display.print("EXPLORE WORLDS");
  else if (modeSelection == 2) {
    display.print("ENDLESS BEST ");
    display.print((unsigned int)getEndlessBestScore((byte)selectedDifficulty));
  }
  else display.print("BACK TO MAIN MENU");
  display.display();
}

void drawSecretChallengesScreen(bool currentButtonState) {
  (void)currentButtonState;

  const char *titles[3] = {
    "COMBO LEGEND", "BOSS SLAYER", "ENDLESS SURVIVOR"
  };
  const char *hints[3] = {
    "10-FOOD COMBO", "BEAT A WORLD BOSS", "150 IN ENDLESS"
  };

  if (secretPage > 2) secretPage = 2;

  char pageText[8];
  snprintf(pageText, sizeof(pageText), "%u/3", secretPage + 1);
  drawArcadeFrame("SECRET QUEST", pageText);

  bool complete = (secretChallengeFlags & (1U << secretPage)) != 0;

  // A larger quest panel, with the title, requirement and status
  // separated so none of the text lines collide.
  display.drawRoundRect(7, 19, 114, 35, 4, SSD1306_WHITE);
  drawCenteredTextInBox(titles[secretPage], 23, 11, 106);
  display.drawFastHLine(14, 33, 100, SSD1306_WHITE);
  drawCenteredTextInBox(hints[secretPage], 37, 11, 106);
  drawCenteredTextInBox(
    complete ? "SECRET FOUND!" : "STILL LOCKED",
    46, 11, 106
  );

  display.setCursor(10, 57);
  display.print("L/R: CHANGE QUEST");
  display.display();
}

void drawWorldMenu(bool currentButtonState) {
  char page[8];
  snprintf(page, sizeof(page), "%u/4", worldPage + 1);
  drawArcadeFrame("WORLD SELECT", page);

  bool unlocked = isWorldUnlocked(worldPage);
  bool cleared = (worldCompletionFlags & (1U << worldPage)) != 0;

  if (worldSelection == 0 && currentButtonState == HIGH) {
    display.fillRoundRect(6, 19, 116, 29, 3, SSD1306_WHITE);
    display.setTextColor(SSD1306_BLACK);
  } else {
    display.drawRoundRect(6, 19, 116, 29, 3, SSD1306_WHITE);
    display.setTextColor(SSD1306_WHITE);
  }

  drawWorldIllustration(worldPage, 11, 21);
  display.setCursor(51, 24); display.print(worldNames[worldPage]);
  display.setCursor(51, 34);
  if (!unlocked) display.print("LOCKED ZONE");
  else if (cleared) display.print("BOSS DEFEATED");
  else display.print("BOSS WAITING");
  display.setCursor(51, 41);
  display.print(unlocked ? (cleared ? "REPLAY" : "PLAY WORLD") : getWorldUnlockRequirement(worldPage));
  display.setTextColor(SSD1306_WHITE);

  display.setCursor(10, 49);
  display.print("WORLDS ");
  byte completed = 0;
  for (byte i = 0; i < WORLD_COUNT; i++) if (worldCompletionFlags & (1U << i)) completed++;
  display.print(completed);
  display.print("/4 CLEARED");

  drawArcadeButton(5, 54, 36, 8, "PREV", worldSelection == 1, currentButtonState);
  drawArcadeButton(46, 54, 36, 8, "NEXT", worldSelection == 2, currentButtonState);
  drawArcadeButton(87, 54, 36, 8, "BACK", worldSelection == 3, currentButtonState);
  display.display();
}
void drawDifficultyMenu(bool currentButtonState) {
  drawArcadeFrame("DIFFICULTY", "CHOOSE MODE");
  for (int i = 0; i < 4; i++) {
    int y = 18 + i * 9;
    char label[18];
    snprintf(label, sizeof(label), "%s", difficultyNames[i]);
    drawArcadeButton(12, y, 104, 8, label, difficultySelection == i, currentButtonState);
  }
  display.setCursor(10, 57);
  display.print("BEST: ");
  display.print((unsigned int)getDifficultyBestScore((byte)difficultySelection));
  display.display();
}
void drawAchievementsScreen(bool currentButtonState, byte page) {
  (void)currentButtonState;
  if (page >= TOTAL_ACHIEVEMENTS) page = TOTAL_ACHIEVEMENTS - 1;
  const char *descriptions[TOTAL_ACHIEVEMENTS] = {
    "Eat your first food", "Eat 50 foods", "Reach 50 points",
    "Reach 100 points", "Collect 5 powerups", "Make a 5-food combo",
    "Reach level 10", "Play 25 games", "Beat all 4 difficulties"
  };
  char pageText[8];
  snprintf(pageText, sizeof(pageText), "%u/9", page + 1);
  drawArcadeFrame("ACHIEVEMENT", pageText);
  bool unlocked = isAchievementUnlocked(page);
  unsigned long progress = 0;
  unsigned long target = 1;
  switch (page) {
    case 0: progress = lifetimeFoods; target = 1; break;
    case 1: progress = lifetimeFoods; target = 50; break;
    case 2: progress = score; target = 50; break;
    case 3: progress = score; target = 100; break;
    case 4: progress = lifetimePowerUps; target = 5; break;
    case 5: progress = comboCount; target = 5; break;
    case 6: progress = currentLevel; target = 10; break;
    case 7: progress = gamesPlayed; target = 25; break;
    case 8:
      progress = 0;
      for (byte bit = 0; bit < 4; bit++) if (difficultyClearFlags & (1U << bit)) progress++;
      target = 4;
      break;
  }
  if (progress > target) progress = target;
  display.drawRoundRect(8, 20, 112, 27, 4, SSD1306_WHITE);
  display.drawCircle(23, 33, 8, SSD1306_WHITE);
  if (unlocked) {
    display.drawLine(18, 33, 22, 37, SSD1306_WHITE);
    display.drawLine(22, 37, 29, 28, SSD1306_WHITE);
  } else {
    display.drawLine(19, 29, 27, 37, SSD1306_WHITE);
    display.drawLine(27, 29, 19, 37, SSD1306_WHITE);
  }
  display.setCursor(37, 25); display.print(achievementNames[page]);
  display.setCursor(37, 36); display.print(unlocked ? "UNLOCKED" : "IN PROGRESS");
  display.setCursor(10, 50); display.print(descriptions[page]);
  display.drawRoundRect(10, 56, 108, 4, 1, SSD1306_WHITE);
  int bar = target ? (int)(progress * 104UL / target) : 0;
  if (bar > 0) display.fillRect(12, 57, bar, 2, SSD1306_WHITE);
  display.display();
}
void drawStatisticsScreen(bool currentButtonState) {
  (void)currentButtonState;
  char page[8];
  snprintf(page, sizeof(page), "%u/2", statisticsPage + 1);
  drawArcadeFrame("PLAYER RECORDS", page);
  const char *labels0[3] = {"TOTAL FOODS", "POWER-UPS", "GAMES PLAYED"};
  const char *labels1[3] = {"BEST COMBO", "BONUS REWARDS", "ACTIVE WORLD"};
  unsigned long values0[3] = {lifetimeFoods, lifetimePowerUps, gamesPlayed};
  unsigned long values1[3] = {bestCombo, bonusRewards, 0};
  for (byte i = 0; i < 3; i++) {
    int y = 20 + i * 12;
    display.drawRoundRect(9, y, 110, 10, 2, SSD1306_WHITE);
    display.setCursor(14, y + 1);
    display.print(statisticsPage == 0 ? labels0[i] : labels1[i]);
    if (statisticsPage == 1 && i == 2) {
      const char *shortWorlds[WORLD_COUNT] = {"JUNGLE", "DESERT", "NEON", "SPACE"};
      display.setCursor(82, y + 1);
      display.print(shortWorlds[selectedWorld < WORLD_COUNT ? selectedWorld : 0]);
    } else {
      display.setCursor(92, y + 1);
      display.print(statisticsPage == 0 ? values0[i] : values1[i]);
    }
  }
  display.setCursor(10, 57); display.print("LEFT / RIGHT TO TURN PAGE");
  display.display();
}
void drawSnakeStyleMenu(bool currentButtonState) {
  if (snakeStylePage > 5) snakeStylePage = 5;
  if (snakeStylePage == 5) {
    drawAccessoryGarage(currentButtonState);
    return;
  }

  char page[8];
  snprintf(page, sizeof(page), "%u/6", snakeStylePage + 1);
  drawArcadeFrame("SNAKE GARAGE", page);

  const char *names[9] = {
    "CLASSIC", "DOTTED", "OUTLINE", "FLAME", "FROST",
    "TOXIC", "CHAMPION", "PHANTOM", "WORLD MASTER"
  };

  byte count = snakeStylePage == 4 ? 1 : 2;
  byte frame = (byte)((millis() / 130UL) & 3);

  for (byte slot = 0; slot < count; slot++) {
    byte style = (byte)(snakeStylePage * 2 + slot);
    int y = count == 1 ? 25 : 18 + slot * 20;
    bool selected = snakeStyleSelection == slot;
    bool unlocked = isSnakeSkinUnlocked(style);

    if (selected && currentButtonState == HIGH) {
      display.fillRoundRect(7, y, 114, 17, 3, SSD1306_WHITE);
      display.setTextColor(SSD1306_BLACK);
    } else {
      display.drawRoundRect(7, y, 114, 17, 3, SSD1306_WHITE);
      display.setTextColor(SSD1306_WHITE);
    }

    // Preview, separator and text all remain inside the skin card.
    drawDailySkinPreview(style, 11, y + 6, frame);
    display.drawFastVLine(
      33, y + 3, 11,
      (selected && currentButtonState == HIGH) ? SSD1306_BLACK : SSD1306_WHITE
    );

    display.setCursor(37, y + 1);
    display.print(names[style]);
    display.setCursor(37, y + 9);

    if (selectedSnakeStyle == style) {
      display.print("EQUIPPED");
    } else if (unlocked && style == 6) {
      display.print("MASTER CLEAR");
    } else if (unlocked && style == 7) {
      display.print("QUESTS COMPLETE");
    } else if (unlocked && style == 8) {
      display.print("WORLDS COMPLETE");
    } else if (unlocked && style >= 3) {
      display.print("UNLOCKED TODAY");
    } else if (unlocked) {
      display.print("PERMANENT");
    } else if (style == 6) {
      display.print("9 ACHIEVEMENTS");
    } else if (style == 7) {
      display.print("3 SECRET QUESTS");
    } else if (style == 8) {
      display.print("CLEAR 4 WORLDS");
    } else {
      display.print("LOCKED");
    }

    display.setTextColor(SSD1306_WHITE);
  }

  // Short footer leaves clear separation below the two cards.
  display.setCursor(9, 57);
  if (snakeStylePage == 4) display.print("RIGHT: ACCESSORIES");
  else display.print("L/R: CHANGE PAGE");
  display.display();
}
void initTutorialStep(int step) {
  tutorialStep = step;
  tutorialTimer = millis();
  resetSnakeToCenter();
  score = 0;
  spawnFood(false);
}
void handleTutorial(
  bool buttonPressed,
  bool buttonReleased,
  bool currentButtonState
) {
  if (buttonPressed && tutorialStep < 3) {
    returnState = TUTORIAL;
    pauseSelection = 0;
    pauseJoystickReady = true;
    state = PAUSED;
    pauseEnteredLow = true;
    delay(200);
    return;
  }
  if (tutorialStep == 3) {
    display.clearDisplay();
    display.drawRect(
      2, 2,
      SCREEN_WIDTH - 4,
      SCREEN_HEIGHT - 4,
      SSD1306_WHITE
    );
    display.setTextSize(1);
    display.setTextColor(SSD1306_WHITE);
    drawCenteredText("TUTORIAL", 5);
    drawCenteredText(
      "Tutorial Completed!",
      16
    );
    if (currentButtonState == LOW) {
      display.drawRect(
        16, 38, 96, 16,
        SSD1306_WHITE
      );
      display.setTextColor(SSD1306_WHITE);
    }
    else {
      display.fillRect(
        16, 38, 96, 16,
        SSD1306_WHITE
      );
      display.setTextColor(SSD1306_BLACK);
    }
    drawCenteredTextInBox(
      "To menu",
      42,
      16,
      96
    );
    display.setTextColor(SSD1306_WHITE);
    display.display();
    if (buttonReleased) {
      startSelection = 0;
      startJoystickReady = true;
      pauseSelection = 0;
      pauseEnteredLow = false;
      state = START;
    }
    return;
  }
  unsigned long currentMillis = millis();
  if (
    tutorialStep == 0 &&
    currentMillis - tutorialTimer >= 5000
  ) {
    initTutorialStep(1);
  }
  else if (
    tutorialStep == 1 &&
    currentMillis - tutorialTimer >= 4000
  ) {
    initTutorialStep(2);
  }
  if (tutorialStep == 0) {
    if (snakeX[0] >= 100 && dirX > 0) {
      dirX = 0;
      dirY = 4;
    }
    else if (snakeY[0] >= 48 && dirY > 0) {
      dirX = -4;
      dirY = 0;
    }
    else if (snakeX[0] <= 20 && dirX < 0) {
      dirX = 0;
      dirY = -4;
    }
    else if (snakeY[0] <= 20 && dirY < 0) {
      dirX = 4;
      dirY = 0;
    }
  }
  else if (tutorialStep == 1) {
    unsigned long elapsed =
      currentMillis - tutorialTimer;
    if (elapsed < 800) {
      dirX = 0;
      dirY = -4;
    }
    else if (elapsed < 1600) {
      dirX = 4;
      dirY = 0;
    }
    else if (elapsed < 2400) {
      dirX = 0;
      dirY = 4;
    }
    else {
      dirX = -4;
      dirY = 0;
    }
  }
  else if (tutorialStep == 2) {
    updateJoystick();
  }
  if (currentMillis - lastMoveTime >= 250) {
    lastMoveTime = currentMillis;
    if (tutorialStep == 2) {
      dirX = nextDirX;
      dirY = nextDirY;
    }
    for (
      int i = snakeLength - 1;
      i > 0;
      i--
    ) {
      snakeX[i] = snakeX[i - 1];
      snakeY[i] = snakeY[i - 1];
    }
    snakeX[0] += dirX;
    snakeY[0] += dirY;
    bool collision =
      snakeHeadHitsWall(10) ||
      snakeHeadHitsBody();
    if (collision) {
      resetSnakeToCenter();
    }
    if (
      tutorialStep == 2 &&
      snakeHeadTouchesFood()
    ) {
      if (snakeLength < MAX_SNAKE_LENGTH) {
        snakeLength++;
      }
      score++;
      spawnFood(false);
      if (score >= 2) {
        tutorialStep = 3;
      }
    }
  }
  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(0, 0);
  if (tutorialStep == 0) {
    display.print("1: Avoid Walls");
  }
  else if (tutorialStep == 1) {
    display.print("2: Avoid Body");
  }
  else {
    display.print("3: Eat Food: ");
    display.print(score);
  }
  display.drawLine(
    0, 9,
    SCREEN_WIDTH, 9,
    SSD1306_WHITE
  );
  drawWorldBorder();
  if (tutorialStep == 2) {
    drawFood();
  }
  drawSnake();
  display.display();
}
void loop() {
  updateDailyChallengesClock();
  updateParticles();
  bool currentButtonState =
    digitalRead(joyButton);
  bool buttonPressed =
    lastButtonState == HIGH &&
    currentButtonState == LOW;
  bool buttonReleased =
    lastButtonState == LOW &&
    currentButtonState == HIGH;
  lastButtonState = currentButtonState;
  if (state == START) {
    updateMenuSelection(
      startSelection,
      2,
      startJoystickReady
    );
    drawMainMenu(currentButtonState);
    if (buttonReleased) {
      if (startSelection == 0) {
        modeSelection = 0;
        modeJoystickReady = true;
        state = MODE_SELECT;
      }
      else if (startSelection == 1) {
        gameMode = NORMAL_MODE;
        practiceMode = false;
        state = TUTORIAL;
        initTutorialStep(0);
      }
      else if (startSelection == 2) {
        settingsPage = 0;
        settingsSelection = 0;
        settingsJoystickReady = true;
        settingsPageJoystickReady = true;
        state = SETTINGS;
      }
    }
  }

  else if (state == MODE_SELECT) {
    updateMenuSelection(modeSelection, 3, modeJoystickReady);
    drawModeSelectMenu(currentButtonState);

    if (buttonReleased) {
      if (modeSelection == 0) {
        startGameMode(NORMAL_MODE);
      } else if (modeSelection == 1) {
        worldMenuFromPlay = true;
        worldPage = selectedWorld;
        worldSelection = 0;
        worldJoystickReady = true;
        state = WORLD_MENU;
      } else if (modeSelection == 2) {
        startGameMode(ENDLESS_MODE);
      } else {
        startSelection = 0;
        startJoystickReady = true;
        state = START;
      }
    }
  }
  else if (state == SETTINGS) {
    int xVal = analogRead(joyX);
    if (
      xVal > JOYSTICK_LOW &&
      xVal < JOYSTICK_HIGH
    ) {
      settingsPageJoystickReady = true;
    }
    if (settingsPageJoystickReady) {
      if (xVal < JOYSTICK_LOW) {
        if (settingsPage < 3) {
          settingsPage++;
          settingsSelection = 0;
          settingsJoystickReady = true;
        }
        settingsPageJoystickReady = false;
      }
      else if (xVal > JOYSTICK_HIGH) {
        if (settingsPage > 0) {
          settingsPage--;
          settingsSelection = 0;
          settingsJoystickReady = true;
        }
        settingsPageJoystickReady = false;
      }
    }
    int maximumSelection =
      (settingsPage == 0 || settingsPage == 1) ? 2 : 1;
    updateMenuSelection(
      settingsSelection,
      maximumSelection,
      settingsJoystickReady
    );
    drawSettingsMenu(currentButtonState);
    if (buttonReleased) {
      if (settingsPage == 0) {
        if (settingsSelection == 0) {
          difficultySelection =
            selectedDifficulty;
          difficultyJoystickReady = true;
          state = DIFFICULTY_MENU;
        }
        else if (settingsSelection == 1) {
          worldPage = selectedWorld;
          worldSelection = 0;
          worldJoystickReady = true;
          state = WORLD_MENU;
        }
        else if (settingsSelection == 2) {
          dailyPage = 0;
          dailyMenuSelection = 1;  // Start with NEXT highlighted.
          dailyMenuJoystickReady = true;
          state = DAILY_MENU;
        }
      }
      else if (settingsPage == 1) {
        if (settingsSelection == 0) {
          achievementsPage = 0;
          achievementsJoystickReady = true;
          state = ACHIEVEMENTS_MENU;
        }
        else if (settingsSelection == 1) {
          statisticsPage = 0;
          statisticsJoystickReady = true;
          state = STATISTICS_MENU;
        }
        else if (settingsSelection == 2) {
          secretPage = 0;
          secretJoystickReady = true;
          state = SECRET_MENU;
        }
      }
      else if (settingsPage == 2) {
        if (settingsSelection == 0) {
          snakeStylePage = selectedSnakeStyle / 2;
          if (snakeStylePage > 4) snakeStylePage = 4;
          snakeStyleSelection = selectedSnakeStyle % 2;
          if (snakeStylePage == 4) snakeStyleSelection = 0;
          accessoryCursor = equippedAccessory;
          snakeStyleJoystickReady = true;
          snakeStylePageJoystickReady = true;
          state = SNAKE_STYLE_MENU;
        }
        else if (settingsSelection == 1) {
          startSelection = 0;
          startJoystickReady = true;
          settingsPage = 0;
          settingsSelection = 0;
          state = START;
        }
      }
      else {
        if (settingsSelection == 0) {
          state = MEDALS_MENU;
        } else {
          startSelection = 0;
          startJoystickReady = true;
          settingsPage = 0;
          settingsSelection = 0;
          state = START;
        }
      }
    }
  }
  else if (state == WORLD_MENU) {
    updateMenuSelection(worldSelection, 3, worldJoystickReady);
    drawWorldMenu(currentButtonState);

    if (buttonReleased) {
      if (worldSelection == 0) {
        if (isWorldUnlocked(worldPage)) {
          selectedWorld = worldPage;
          EEPROM.update(EEPROM_WORLD_ADDRESS, selectedWorld);

          if (worldMenuFromPlay) {
            worldMenuFromPlay = false;
            startGameMode(WORLD_MODE);
          } else {
            settingsPage = 0;
            settingsSelection = 1;
            settingsJoystickReady = true;
            settingsPageJoystickReady = true;
            state = SETTINGS;
          }
        }
      } else if (worldSelection == 1) {
        worldPage = (worldPage == 0) ? 3 : worldPage - 1;
        worldJoystickReady = true;
      } else if (worldSelection == 2) {
        worldPage = (worldPage >= 3) ? 0 : worldPage + 1;
        worldJoystickReady = true;
      } else {
        if (worldMenuFromPlay) {
          worldMenuFromPlay = false;
          modeSelection = 1;
          modeJoystickReady = true;
          state = MODE_SELECT;
        } else {
          settingsPage = 0;
          settingsSelection = 1;
          settingsJoystickReady = true;
          settingsPageJoystickReady = true;
          state = SETTINGS;
        }
      }
    }
  }
  else if (state == DAILY_MENU) {
    updateMenuSelection(
      dailyMenuSelection,
      2,
      dailyMenuJoystickReady
    );
    drawDailyChallengesScreen(currentButtonState);
    if (buttonReleased) {
      if (dailyMenuSelection == 0) {
        dailyPage = (dailyPage == 0) ? 2 : dailyPage - 1;
        dailyMenuJoystickReady = true;
      }
      else if (dailyMenuSelection == 1) {
        dailyPage = (dailyPage >= 2) ? 0 : dailyPage + 1;
        dailyMenuJoystickReady = true;
      }
      else {
        settingsPage = 0;
        settingsSelection = 2;
        settingsJoystickReady = true;
        settingsPageJoystickReady = true;
        state = SETTINGS;
      }
    }
  }
  else if (state == DIFFICULTY_MENU) {
    updateMenuSelection(
      difficultySelection,
      3,
      difficultyJoystickReady
    );
    drawDifficultyMenu(currentButtonState);
    if (buttonReleased) {
      if (
        difficultySelection >= 0 &&
        difficultySelection <= 3
      ) {
        selectedDifficulty =
          difficultySelection;
      }
      settingsPage = 0;
      settingsSelection = 0;
      settingsJoystickReady = true;
      settingsPageJoystickReady = true;
      state = SETTINGS;
    }
  }
  else if (state == ACHIEVEMENTS_MENU) {
    int xVal = analogRead(joyX);
    if (
      xVal > JOYSTICK_LOW &&
      xVal < JOYSTICK_HIGH
    ) {
      achievementsJoystickReady = true;
    }
    if (achievementsJoystickReady) {
      if (xVal < JOYSTICK_LOW) {
        if (
          achievementsPage <
          TOTAL_ACHIEVEMENT_PAGES - 1
        ) {
          achievementsPage++;
        }
        achievementsJoystickReady = false;
      }
      else if (xVal > JOYSTICK_HIGH) {
        if (achievementsPage > 0) {
          achievementsPage--;
        }
        achievementsJoystickReady = false;
      }
    }
    drawAchievementsScreen(
      currentButtonState,
      achievementsPage
    );
    if (buttonReleased) {
      settingsPage = 1;
      settingsSelection = 0;
      settingsJoystickReady = true;
      settingsPageJoystickReady = true;
      state = SETTINGS;
    }
  }
  else if (state == STATISTICS_MENU) {
    int xVal = analogRead(joyX);
    if (
      xVal > JOYSTICK_LOW &&
      xVal < JOYSTICK_HIGH
    ) {
      statisticsJoystickReady = true;
    }
    if (statisticsJoystickReady) {
      if (xVal < JOYSTICK_LOW) {
        if (statisticsPage == 0) {
          statisticsPage = 1;
        }
        statisticsJoystickReady = false;
      }
      else if (xVal > JOYSTICK_HIGH) {
        if (statisticsPage == 1) {
          statisticsPage = 0;
        }
        statisticsJoystickReady = false;
      }
    }
    drawStatisticsScreen(currentButtonState);
    if (buttonReleased) {
      settingsPage = 1;
      settingsSelection = 1;
      settingsJoystickReady = true;
      settingsPageJoystickReady = true;
      statisticsPage = 0;
      state = SETTINGS;
    }
  }
  else if (state == SNAKE_STYLE_MENU) {
    int xVal = analogRead(joyX);
    if (
      xVal > JOYSTICK_LOW &&
      xVal < JOYSTICK_HIGH
    ) {
      snakeStylePageJoystickReady = true;
    }
    if (snakeStylePage == 5) {
      if (snakeStylePageJoystickReady) {
        if (xVal < JOYSTICK_LOW) {
          accessoryCursor = (accessoryCursor >= 6) ? 0 : accessoryCursor + 1;
          snakeStylePageJoystickReady = false;
        } else if (xVal > JOYSTICK_HIGH) {
          accessoryCursor = (accessoryCursor == 0) ? 6 : accessoryCursor - 1;
          snakeStylePageJoystickReady = false;
        }
      }
    } else if (snakeStylePageJoystickReady) {
      if (xVal < JOYSTICK_LOW) {
        snakeStylePage = snakeStylePage >= 5 ? 0 : snakeStylePage + 1;
        snakeStyleSelection = 0;
        snakeStyleJoystickReady = true;
        snakeStylePageJoystickReady = false;
      }
      else if (xVal > JOYSTICK_HIGH) {
        snakeStylePage = snakeStylePage == 0 ? 5 : snakeStylePage - 1;
        snakeStyleSelection = 0;
        snakeStyleJoystickReady = true;
        snakeStylePageJoystickReady = false;
      }
    }
    if (snakeStylePage != 5) {
      updateMenuSelection(
        snakeStyleSelection,
        snakeStylePage == 4 ? 0 : 1,
        snakeStyleJoystickReady
      );
    }
    drawSnakeStyleMenu(currentButtonState);
    if (buttonReleased) {
      if (snakeStylePage == 5) {
        if (accessoryCursor == 6) {
          snakeStylePage = selectedSnakeStyle / 2;
          if (snakeStylePage > 4) snakeStylePage = 4;
          snakeStyleSelection = selectedSnakeStyle % 2;
          if (snakeStylePage == 4) snakeStyleSelection = 0;
          snakeStylePageJoystickReady = true;
          snakeStyleJoystickReady = true;
        } else if (isAccessoryUnlocked(accessoryCursor)) {
          equippedAccessory = accessoryCursor;
          saveFeatureProgress();
          startStatusToast("ACCESSORY EQUIPPED");
          settingsPage = 2;
          settingsSelection = 0;
          settingsJoystickReady = true;
          settingsPageJoystickReady = true;
          state = SETTINGS;
        } else {
          startStatusToast("ACCESSORY LOCKED");
        }
      } else {
        byte chosenStyle = (byte)(snakeStylePage * 2 + snakeStyleSelection);
        if (isSnakeSkinUnlocked(chosenStyle)) {
          selectedSnakeStyle = chosenStyle;
          saveSelectedSnakeStyle();
          startStatusToast("SKIN SAVED!");
          settingsPage = 2;
          settingsSelection = 0;
          settingsJoystickReady = true;
          settingsPageJoystickReady = true;
          state = SETTINGS;
        }
      }
    }
  }

  else if (state == SECRET_MENU) {
    int xVal = analogRead(joyX);
    if (xVal > JOYSTICK_LOW && xVal < JOYSTICK_HIGH) secretJoystickReady = true;
    if (secretJoystickReady) {
      if (xVal < JOYSTICK_LOW) {
        secretPage = (secretPage >= 2) ? 0 : secretPage + 1;
        secretJoystickReady = false;
      } else if (xVal > JOYSTICK_HIGH) {
        secretPage = (secretPage == 0) ? 2 : secretPage - 1;
        secretJoystickReady = false;
      }
    }
    drawSecretChallengesScreen(currentButtonState);
    if (buttonReleased) {
      settingsPage = 1;
      settingsSelection = 2;
      settingsJoystickReady = true;
      settingsPageJoystickReady = true;
      state = SETTINGS;
    }
  }
  else if (state == MEDALS_MENU) {
    drawMedalsScreen();
    if (buttonReleased) {
      settingsPage = 3;
      settingsSelection = 0;
      settingsJoystickReady = true;
      settingsPageJoystickReady = true;
      state = SETTINGS;
    }
  }
  else if (state == TUTORIAL) {
    handleTutorial(
      buttonPressed,
      buttonReleased,
      currentButtonState
    );
  }
  else if (state == PLAYING) {
    if (buttonPressed) {
      returnState = PLAYING;
      pauseSelection = 0;
      pauseJoystickReady = true;
      state = PAUSED;
      if (gameMode == WORLD_MODE && selectedWorld == 3) {
        meteorPauseStarted = millis();
        meteorClockPaused = true;
      }
      pauseEnteredLow = true;
      delay(200);
      return;
    }
    updateTimedEffects();
    updateComboTimeout();
    updateWorldBoss();
    updateMeteorShower();
    updateJoystick();
    int currentInterval =
      getMovementInterval();
    unsigned long currentMillis =
      millis();
    if (
      currentMillis - lastMoveTime >=
      (unsigned long)currentInterval
    ) {
      lastMoveTime = currentMillis;
      dirX = nextDirX;
      dirY = nextDirY;
      for (
        int i = snakeLength - 1;
        i > 0;
        i--
      ) {
        snakeX[i] = snakeX[i - 1];
        snakeY[i] = snakeY[i - 1];
      }
      snakeX[0] += dirX;
      snakeY[0] += dirY;
      bool collision =
        snakeHeadHitsWall(10) ||
        snakeHeadHitsBody() ||
        snakeHeadHitsWorldObstacle() ||
        snakeHeadHitsBossAttack() ||
        snakeHeadHitsMeteor();
      bool collisionReset = false;
      if (collision && practiceMode) {
        resetSnakeToCenter();
        collisionReset = true;
      }
      else if (collision && shieldActive) {
        shieldActive = false;
        if (bossAttackState == 2 && snakeHeadHitsBossAttack()) {
          bossAttackState = 0;
          nextBossAttackAt = millis() + 3500UL;
        }
        startStatusToast("SHIELD BLOCKED!");
        spawnParticleBurst(
          snakeX[0] + SNAKE_SEGMENT_SIZE / 2,
          snakeY[0] + SNAKE_SEGMENT_SIZE / 2,
          10
        );
        resetSnakeToCenter();
        collisionReset = true;
      }
      else if (collision && !practiceMode) {
        playCrashAnimation();
        resultAnimationFrame = 0;
        resultAnimationTimer = millis();
        state = GAMEOVER;
        return;
      }
      if (
        !collisionReset &&
        snakeHeadTouchesFood()
      ) {
        eatAnimationX =
          snakeX[0] +
          (SNAKE_SEGMENT_SIZE / 2);
        eatAnimationY =
          snakeY[0] +
          (SNAKE_SEGMENT_SIZE / 2);
        eatAnimationStart = millis();
        eatAnimationActive = true;
        if (snakeLength < MAX_SNAKE_LENGTH) {
          snakeLength++;
        }
        processFoodScore();
        if (gameMode == WORLD_MODE && state == VICTORY) {
          return;
        }
        if (
          gameMode == NORMAL_MODE &&
          !practiceMode &&
          score >= DIFFICULTY_CLEAR_SCORE
        ) {
          markDifficultyBeaten();
          resultAnimationFrame = 0;
          resultAnimationTimer = millis();
          fireworksTimer = millis();
          state = VICTORY;
          return;
        }
        spawnFood(true);
        if (
          !powerUpActiveOnBoard &&
          random(100) < getPowerUpDropChance()
        ) {
          spawnPowerUp();
        }
      }
      else if (
        !collisionReset &&
        snakeHeadTouchesPowerUp()
      ) {
        collectPowerUp();
      }
    }
    display.clearDisplay();
    drawGameHud();
    drawWorldBorder();
    drawWorldObstacles();
    drawWorldBoss();
    drawMeteorShower();
    drawFood();
    drawPowerUp();
    drawSnake();
    drawParticles();
    drawEatAnimation();
    drawFloatingMessages();
    display.display();
  }
  else if (state == PAUSED) {
    bool inGame =
      (returnState == PLAYING);
    bool inTutorial =
      (returnState == TUTORIAL);
    int maximumPauseSelection =
      (inTutorial || (inGame && practiceMode))
      ? 1 : 2;
    updateMenuSelection(
      pauseSelection,
      maximumPauseSelection,
      pauseJoystickReady
    );
    drawPauseMenu(
      inGame,
      currentButtonState
    );
    if (pauseEnteredLow) {
      if (currentButtonState == HIGH) {
        pauseEnteredLow = false;
      }
    }
    else if (buttonReleased) {
      if (pauseSelection == 0) {
        if (meteorClockPaused) {
          unsigned long pauseDuration = millis() - meteorPauseStarted;
          if (meteorState != 0) meteorStateStart += pauseDuration;
          if (nextMeteorAt != 0) nextMeteorAt += pauseDuration;
          meteorClockPaused = false;
          meteorPauseStarted = 0;
        }
        state = returnState;
        lastMoveTime = millis();
      }
      else if (pauseSelection == 1) {
        if (inTutorial) {
          startSelection = 0;
          startJoystickReady = true;
          state = START;
        }
        else if (practiceMode && inGame) {
          practiceMode = false;
          startSelection = 0;
          startJoystickReady = true;
          state = START;
        }
        else {
          updateHighScore();
          practiceMode = false;
          startSelection = 0;
          startJoystickReady = true;
          state = START;
        }
      }
      else if (pauseSelection == 2) {
        gameMode = NORMAL_MODE;
        practiceMode = true;
        resetGame(false);
        state = PLAYING;
      }
      pauseSelection = 0;
    }
  }
  else if (state == GAMEOVER) {
    updateHighScore();
    display.clearDisplay();
    display.drawRoundRect(1, 1, 126, 62, 5, SSD1306_WHITE);
    display.setTextSize(1);
    display.setTextColor(SSD1306_WHITE);
    drawCenteredText(gameMode == WORLD_MODE ? "WORLD RUN OVER" : (gameMode == ENDLESS_MODE ? "ENDLESS OVER" : "RUN TERMINATED"), 5);
    display.drawFastHLine(10, 15, 108, SSD1306_WHITE);
    drawGameOverAnimation();
    display.drawRoundRect(25, 34, 78, 15, 3, SSD1306_WHITE);
    display.setCursor(31, 36); display.print("SCORE "); display.print(score);
    display.setCursor(31, 43); display.print("FOOD "); display.print(foodsEatenThisRun);
    display.setCursor(8, 53); display.print(newRecordThisRun ? "NEW RECORD!" : "TRY AGAIN");
    if (currentButtonState == HIGH) {
      display.fillRoundRect(72, 52, 48, 9, 2, SSD1306_WHITE);
      display.setTextColor(SSD1306_BLACK);
    } else {
      display.drawRoundRect(72, 52, 48, 9, 2, SSD1306_WHITE);
      display.setTextColor(SSD1306_WHITE);
    }
    drawCenteredTextInBox("MENU", 53, 72, 48);
    display.setTextColor(SSD1306_WHITE);
    display.display();
    if (buttonReleased) {
      practiceMode = false;
      startSelection = 0;
      startJoystickReady = true;
      state = START;
    }
  }
  else if (state == VICTORY) {
    updateHighScore();
    display.clearDisplay();
    display.drawRoundRect(1, 1, 126, 62, 5, SSD1306_WHITE);
    display.setTextSize(1);
    display.setTextColor(SSD1306_WHITE);
    drawCenteredText(gameMode == WORLD_MODE ? "BOSS DEFEATED" : "STAGE CLEAR!", 5);
    display.drawFastHLine(10, 15, 108, SSD1306_WHITE);
    drawVictoryFireworks();
    display.drawRoundRect(25, 34, 78, 15, 3, SSD1306_WHITE);
    display.setCursor(31, 36); display.print("SCORE "); display.print(score);
    display.setCursor(31, 43); display.print("FOOD "); display.print(foodsEatenThisRun);
    if (gameMode == WORLD_MODE && allWorldsCompleted()) {
      display.setCursor(8, 53); display.print("MASTER OF WORLDS");
    } else if (gameMode == WORLD_MODE) {
      display.setCursor(8, 53); display.print("WORLD CLEARED!");
    } else if (gameMode == ENDLESS_MODE && newRecordThisRun) {
      display.setCursor(8, 53); display.print("ENDLESS RECORD!");
    } else if (allAchievementsUnlocked()) {
      display.setCursor(8, 53); display.print("CHAMPION!");
    } else if (newRecordThisRun) {
      display.setCursor(8, 53); display.print("NEW RECORD!");
    } else {
      display.setCursor(8, 53); display.print("GREAT RUN!");
    }
    if (currentButtonState == HIGH) {
      display.fillRoundRect(72, 52, 48, 9, 2, SSD1306_WHITE);
      display.setTextColor(SSD1306_BLACK);
    } else {
      display.drawRoundRect(72, 52, 48, 9, 2, SSD1306_WHITE);
      display.setTextColor(SSD1306_WHITE);
    }
    drawCenteredTextInBox("MENU", 53, 72, 48);
    display.setTextColor(SSD1306_WHITE);
    display.display();
    if (buttonReleased) {
      practiceMode = false;
      startSelection = 0;
      startJoystickReady = true;
      state = START;
    }
  }
}
