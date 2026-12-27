# Scar-
Fassa o scar responder por comando de voz e fique ligado 24 horas por dia e responda toda e qualquer pergunta 
name: APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'
      - run: |
          unzip Scar-android.zip
          curl -fLO https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip
          unzip vosk-model-small-en-us-0.15.zip
          cp -r vosk-model-small-en-us-0.15/. Scar/app/src/main/assets/model-en-us/
          cd Scar && gradle assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: scar-apk
          path: Scar/app/build/outputs/apk/debug/app-debug.apk
          
