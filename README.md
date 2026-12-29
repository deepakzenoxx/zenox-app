name: Build APK

on:
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4

      - name: Extract and Build APK
        run: |
          mkdir -p project
          unzip -o "*.zip" -d project
          ls -la project
          BUILD_FILE=$(find project -name "build.gradle" -o -name "build.gradle.kts" | head -n 1)
          cd "$(dirname "$BUILD_FILE")"
          if [ -f "gradlew" ]; then
            chmod +x gradlew
            ./gradlew assembleDebug
          else
            gradle assembleDebug
          fi

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: Deepak-Zenox-APK
          path: project/**/build/outputs/apk/**/*.apk
