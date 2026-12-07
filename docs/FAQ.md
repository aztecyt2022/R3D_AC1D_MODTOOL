# FAQ

**Where do custom PRX/SPRX files go?** Directly in `/data/GoldHEN/plugins/`; place accompanying folders under `/data/` as instructed by their author. The manager does not relocate companion files. Open Plugins and press OPTIONS to refresh.

**Why is a plugin not loading?** Confirm it is enabled for the correct Title ID in `plugins.ini`, verify game update and firmware compatibility, and restart the game. Do not use global registration for game-specific plugins.

**Can I install two updates of the same game?** Select the correct update; the installer prevents simultaneously enabling both bundled versions for a game. BO1 and BO2 can be selected together.

**Where is the backup?** `/data/R3DAC1D/Plugins_BKP/plugins.ini`. It preserves the first existing configuration, not each change. If you need to recover, close affected games and the installer, inspect the backup and current config, then manually restore only after confirming the backup is valid. Restoring the whole file can discard changes made since the first backup.

**Does uninstalling the installer remove mods?** Shared `/data/` files are separate from the application package. Disable plugins before removing any files manually; preserve settings and unrelated entries.

**Why can't I select Patches?** It is intentionally disabled in V1.35.

**Music controls?** L2 previous, R2 next, Square mute. The 36% limit is application PCM gain, not the TV or headset master volume.

**The app freezes or installation fails.** Restart the console if the system UI is affected. Verify the correct PKG, supported environment and game update. Capture the exact error and debug panel if accessible, and file an issue. Do not power off while writes are in progress.
