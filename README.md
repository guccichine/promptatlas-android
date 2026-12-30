# PromptAtlas Pro v2 for Android

Browse 306 prompts, 36 customizations, 32 skill blueprints, 18 model guides and 12 prompt chains offline. Search the library, save favourites, organise custom prompts in folders and switch between light and dark themes. External links open in your browser.

## Install

Download [PromptAtlas.apk](https://github.com/guccichine/promptatlas-android/releases/download/v2.0/PromptAtlas.apk) from the [v2.0 release](https://github.com/guccichine/promptatlas-android/releases/tag/v2.0) after the first successful build.

The workflow produces a debug APK. Signing keys may differ between builds, including the standalone Java build. Android may require uninstalling the existing app first. Back up your local data before uninstalling.

## Build

[GitHub Actions](https://github.com/guccichine/promptatlas-android/actions/workflows/build-apk.yml) builds the Kotlin app on pushes to main or master and on manual runs. The run also provides the PromptAtlas-APK artifact.

For a local build, install JDK 17, Android SDK 34 and Gradle 8.7. Run `gradle assembleDebug` at the repository root. The APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

The offline interface and prompt library are in `app/src/main/assets/promptatlas.html`.
