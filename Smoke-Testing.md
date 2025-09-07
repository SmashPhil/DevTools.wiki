Smoke tests are designed to quickly validate that your mod (and the current mod list) doesn’t produce any immediate errors or warnings during a basic load-play-exit cycle. 

The smoke test will launch RimWorld, go through loading to the main menu, start a game, then exit back to the main menu – all while monitoring the log for errors/warnings. If any unexpected errors or warnings occur in that sequence, the smoke test will flag them. This helps catch obvious incompatibilities or setup issues without running through an entire suite of unit tests.

NOTE:  
By default, any warning or error will fail the smoke test. However, there are exceptions. If certain harmless warnings are expected, you can whitelist them via regex patterns in the SmokeTestConfig.  This is especially prominent with warnings as RimWorld will log some benign warnings related to missing relations.  Another example is RenderTexture.active in headless mode warning about releasing it while still active.

## How it works

The test is divided into three stages:

### MainMenu
The game loads to the main menu. The smoke test will capture all logs retroactively by peeking into the message queue. This helps catch errors or warnings that occurred before the test runner ever started. It will fail if any errors or warnings appeared in the log before reaching the main menu (indicating issues during def loading or initialization) that are not explicitly whitelisted in the config.

### Playing
The smoke test then automatically starts a new game. DevTools will generate a world and local map and record any warnings or errors during the generation process.

### PostGameExit
After both the world and local map are finished generating the runner will exit back to main menu, allowing mods that clear caches or reset game states to do so during the smoke test.

## Creating a Smoke Test
Smoke tests can be ran with no extra work. It will go through the 3 step sequence and check for errors and warnings, however you can add extra steps to the smoke test for any of the 3 phases.

... TODO - WIP