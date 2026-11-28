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