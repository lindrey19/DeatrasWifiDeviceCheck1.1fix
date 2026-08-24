# Start Here: Complete Fix

This is the complete Android project. Do not combine it with files from an older
repository.

1. Extract the ZIP.
2. Confirm the extracted folder directly contains `app`, `.github`,
   `build.gradle`, `settings.gradle`, and `gradle.properties`.
3. In GitHub Desktop, add that exact extracted folder as a local repository.
4. Commit all files and publish it as a new repository named
   `DeatrasWifiDeviceCheck-Final`.
5. On GitHub, open **Actions > Build Android APK** and run the workflow.
6. A correct run includes **Verify required project files** and
   **Verify Android build task** before **Build debug APK**.
7. After the run succeeds, download the
   `Deatras-WiFi-Device-Check-APK` artifact.

If a run immediately executes only
`gradle --no-daemon :app:assembleDebug`, that run belongs to the older incomplete
repository. Stop using that repository and open `DeatrasWifiDeviceCheck-Final`.
