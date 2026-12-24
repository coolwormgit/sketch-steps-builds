# sketch-steps-builds (public builds)

Public build output for the Sketch Steps Android app. The source code stays private in `coolwormgit/sketch-steps`.

- `version.json` - newest version info (`versionCode`, `versionName`, `apk`, `notes`)
- `SketchSteps.apk` - newest APK, signed with the same key as every earlier build

The app's "Check for update" button reads these two files over HTTPS. No token is needed.
