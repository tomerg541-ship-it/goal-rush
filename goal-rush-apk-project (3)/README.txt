Build the Goal Rush APK (free, ~5 minutes, no installs on your computer):
1. Create a new repository on github.com and upload everything in this folder (keep the .github folder).
2. Open the Actions tab, run "Build APK" (it also runs automatically on upload).
3. When it finishes, open the run and download the "goal-rush-apk" artifact. Unzip it, send app-debug.apk to your phone and open it (allow "install unknown apps" when asked).

Note: the app is locked to portrait mode and fills the whole screen.

What the build does for you (v1.1):
- Bundles the Fredoka font from npm into www/fonts, so the game looks the same with no internet.
- Installs the Capacitor Haptics plugin and adds the VIBRATE permission, so gates, hits and goals buzz.
  Vibration can be switched off in Settings.
- The online leaderboard only exists on claude.ai. In the APK the Ranks screen shows "My bests" and
  "Friends": share your friend code (best endless time), paste friends' codes, and race them. No server needed.
