# Vimukti

A 2D side-scrolling action game built with Java and [libGDX](https://libgdx.com/) (LWJGL3).

## UI Preview

![Vimukti game menu](docs/screenshots/menu.png)

## Gameplay

Battle through three sequential enemy stages and defeat the final boss:

1. **Mushroom** (Stage 1)
2. **Worm** (Stage 2)
3. **Golem** (Final Boss)

## Controls

| Action | Input |
| --- | --- |
| Move Left / Right | `Left Arrow` / `Right Arrow` |
| Jump | `Space` |
| Attack | `Left Mouse Button` |
| Pause | `ESC` |

## Project Structure

```text
Vimukti-main/
├── assets/                 # Spritesheets, backgrounds, and UI textures
├── core/                   # Shared game logic (entities, screens, input, UI, utils)
│   └── src/main/java/com/pbo/vimukti/
│       ├── MainGame.java
│       ├── entities/       # Player, BaseEnemies, Mushroom, Worm, Golem
│       ├── input/          # InputManager
│       ├── screens/        # MenuScreen, GameScreen, PauseScreen, VictoryScreen, GameOverScreen
│       ├── ui/             # HealthBar, EnemyHealthBar
│       └── utils/          # GameConstants
├── lwjgl3/                 # Desktop launcher (LWJGL3)
├── build.gradle
├── gradle.properties
└── settings.gradle
```

## Prerequisites

- Java Development Kit (JDK) 8 or newer (Gradle toolchain configured for Java 8 compatibility)

## Build & Run

Using the included Gradle wrapper:

```bash
# Run the desktop application
./gradlew lwjgl3:run

# Build all modules and run tests
./gradlew build

# Package a runnable JAR (output in lwjgl3/build/libs/)
./gradlew lwjgl3:jar
```

On Windows PowerShell/CMD, use `.\gradlew.bat` instead of `./gradlew`.
