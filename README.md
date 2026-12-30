name: Gerar APK
on: [push, workflow_dispatch]
jobs:
  apk:
    runs-on: ubuntu-latest
    defaults:
      run:
        shell: bash
    env:
      URL: https://github.com/godotengine/godot/releases/download/4.3-stable
      GODOT_ANDROID_KEYSTORE_DEBUG_PATH: /home/runner/debug.keystore
      GODOT_ANDROID_KEYSTORE_DEBUG_USER: androiddebugkey
      GODOT_ANDROID_KEYSTORE_DEBUG_PASSWORD: android
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - name: Extrair projeto
        run: unzip -o "$(ls *.zip | head -1)"
      - name: Instalar Godot
        run: |
          wget -q $URL/Godot_v4.3-stable_linux.x86_64.zip $URL/Godot_v4.3-stable_export_templates.tpz
          unzip -q Godot_v4.3-stable_linux.x86_64.zip
          sudo mv Godot_v4.3-stable_linux.x86_64 /usr/local/bin/godot
          T=~/.local/share/godot/export_templates/4.3.stable
          mkdir -p $T ~/.config/godot
          unzip -q -j Godot_v4.3-stable_export_templates.tpz -d $T
          keytool -genkeypair -keystore ~/debug.keystore -alias androiddebugkey -storepass android -keypass android -keyalg RSA -validity 10000 -dname "CN=Android Debug"
          printf '[gd_resource type="EditorSettings" format=3]\n\n[resource]\nexport/android/android_sdk_path = "%s"\nexport/android/java_sdk_path = "%s"\n' "$ANDROID_HOME" "$JAVA_HOME" > ~/.config/godot/editor_settings-4.3.tres
      - name: Verificar scripts e testar
        run: |
          godot --headless --path blockworld --import
          for f in blocks world save player hud main; do
            godot --headless --path blockworld --check-only --script res://scripts/$f.gd 2>&1 | tee -a log.txt
          done
          godot --headless --path blockworld --script res://tests/test.gd 2>&1 | tee -a log.txt
          ! grep -E "SCRIPT ERROR|Parse Error" log.txt
      - name: Exportar APK
        run: |
          godot --headless --path blockworld --export-debug Android "$PWD/BlockWorld.apk"
          test -f BlockWorld.apk
      - uses: actions/upload-artifact@v4
        with:
          name: BlockWorld-APK
          path: BlockWorld.apk
