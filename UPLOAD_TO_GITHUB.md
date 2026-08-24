# Complete GitHub Re-upload and APK Build

## Important: do not reuse the incomplete files

If GitHub reports `assembleDebug not found in project ':app'`, it is building an
old or incorrectly uploaded `app/build.gradle`. The fixed workflow also contains
the command `--stacktrace` and a step named **Verify Android build task**. If those
are absent from the run, the fixed package was not uploaded.

Use the complete extracted package as a new repository. Do not copy only one or
two Gradle files into the earlier repository.

The earlier GitHub repository was incomplete. It was missing Android source files such as:

- `app/src/main/AndroidManifest.xml`
- `app/src/main/java/com/deatras/wifidevicecheck/MainActivity.java`
- `app/src/main/res/layout/activity_main.xml`
- the other Java and resource files

Do not repair the old repository one file at a time. Publish this entire extracted folder as a new repository.

## Recommended Windows method: GitHub Desktop

1. Download and extract the GitHub-ready ZIP.
2. Open the extracted `DeatrasWifiDeviceCheck` folder. Directly inside it you must see:
   - `app`
   - `.github`
   - `build.gradle`
   - `settings.gradle`
   - `gradle.properties`
3. Install and sign in to GitHub Desktop.
4. In GitHub Desktop, select **File > Add local repository**.
5. Choose the extracted `DeatrasWifiDeviceCheck` folder.
6. If GitHub Desktop says it is not yet a Git repository, choose the offered option to create a repository in that folder.
7. In the commit summary, enter `Complete Android project`, then commit all files.
8. Click **Publish repository**.
9. Use the repository name `DeatrasWifiDeviceCheck-Final` so it does not conflict with any incomplete repository.
10. Keep **Private repository** selected, then publish it.
11. Open the new repository on GitHub.
12. Select **Actions > Build Android APK**.
13. If the workflow did not start automatically, select **Run workflow**, choose `main`, and run it.
14. Open the successful workflow run.
15. Under **Artifacts**, download `Deatras-WiFi-Device-Check-APK`.
16. Extract the downloaded artifact ZIP and install `Deatras-WiFi-Device-Check-v1.0.apk` on the Android phone.

Android may ask permission to install unknown applications for your browser or file manager. Enable it only for the installation, install the APK, then disable it again if desired.

## Required repository structure

The repository root must contain this structure:

```text
.github/
  workflows/
    build-apk.yml
app/
  build.gradle
  proguard-rules.pro
  src/
    main/
      AndroidManifest.xml
      java/
        com/
          deatras/
            wifidevicecheck/
              DeviceInfo.java
              MainActivity.java
              NetworkScanner.java
              NetworkSnapshot.java
              SubnetCalculator.java
      res/
        drawable/
        layout/
          activity_main.xml
        values/
          colors.xml
          strings.xml
          styles.xml
build.gradle
gradle.properties
settings.gradle
```

Uploading only the project ZIP to GitHub does not work. GitHub Actions must see the extracted files in their exact folders.

## Debug APK note

The workflow creates an installable debug APK for testing. Different cloud builds can use different debug signing keys. If a later APK refuses to update the existing installation, uninstall the old debug APK first. A permanent company release should use one protected release signing key for all future versions.
