# Text Split and Reveal Animation in Jetpack Compose

<p>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&amp;logoColor=white" alt="Kotlin"></a>
  <a href="https://developer.android.com/compose"><img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&amp;logoColor=white" alt="Jetpack Compose"></a>
  <img src="https://img.shields.io/badge/min_SDK-24-3DDC84?logo=android&amp;logoColor=white" alt="Minimum SDK 24">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ardakazanci/TextSplitandRevealAnimation?color=blue" alt="License"></a>
  <a href="https://github.com/sponsors/ardakazanci"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&amp;logoColor=white" alt="Sponsor on GitHub"></a>
  <a href="https://buymeacoffee.com/ardakazanci"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buymeacoffee&amp;logoColor=000000" alt="Support on Buy Me a Coffee"></a>
</p>

A line of text splits in half to reveal a second message between the two parts.

<img src="docs/preview.webp" width="400" alt="Text splitting in half to reveal a message">

## How it works

- `clipRect` draws the top and bottom halves of the text separately.
- `rememberInfiniteTransition` moves the halves apart and back.
- `AnimatedVisibility` shows the message while the gap is open.

## Run it

Clone the repository, open it in Android Studio and run the `app` configuration on a device or emulator with Android 7.0 (API 24) or later. To build from the terminal, use `./gradlew assembleDebug`.

To use the code in your own project, start from [`MainActivity.kt`](app/src/main/java/com/ardakazanci/textsplitandrevealanimation/MainActivity.kt).

## License

[MIT](LICENSE)
