# Build Veilo

The installable APK contains the LSPosed module and Material You settings app. Build locally from the project root with Java 17, Android SDK 36, cached Gradle dependencies, and the Veilo signing materials.

```zsh
zsh tools/build-check.sh
zsh tools/build-r8.sh 4.0.0 400
```

The build runs offline, preserves module compatibility contracts, and signs releases with the Veilo certificate and its ColorCC → Veilo rotation lineage. The resulting APK is written to `build/veilo-release/`. Never distribute the keystore or password files.

For local installation and launch:

```zsh
adb install -r -d build/veilo-release/Veilo-4.0.0.apk
adb shell am start -n io.github.aureliomo.glassui/.app.GlassUiActivity
```
