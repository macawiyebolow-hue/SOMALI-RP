SOMALI ROLEPLAY LAUNCHER (Android, Kotlin)

HOW TO BUILD
1. Install Android Studio. File > Open > choose this SomaliLauncher folder. Wait for Gradle sync.
2. Build > Build Bundle(s) / APK(s) > Build APK(s). The APK is in app/build/outputs/apk/.

PUT YOUR FILES HERE
- Logo:     app/src/main/res/drawable-nodpi/logo.png   (lowercase name, PNG; use the version spelled ROLEPLAY)
- Music:    app/src/main/res/raw/music.mp3             (lowercase name; use music you own)
- Intro:    app/src/main/res/raw/intro.mp4             (optional video, plays when player taps Play)
- Mod pack: app/src/main/assets/modpack.zip            (your own skins/files)

EDIT app/src/main/java/com/somaliroleplay/launcher/Config.kt
- WEBSITE, UPDATE_URL, BUNDLED_VERSION, GAME_PACKAGE

UPDATES
Host a JSON file: {"version": 2, "url": "https://yourhost/modpack_v2.zip"}
Put its link in UPDATE_URL. The launcher downloads only when the version is higher.

NOTES
- Not tested/compiled here. If Android Studio shows an error, send it to Claude.
- The APK does NOT contain GTA San Andreas. The player needs the game client installed.
- GAME_PACKAGE: the package name of the installed game client, so Play can open it.
- File protection (encryption) is not included in this first version.
