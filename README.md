# Chicken Masala

Team recipe app with search, browsing history and dish details in Android Fragments.

This is my fork of [Chicken Masala](https://github.com/The-Cupcake-team/Chicken-Masala). I worked on the [search screen](https://github.com/The-Cupcake-team/Chicken-Masala/pull/74), [dishes](https://github.com/The-Cupcake-team/Chicken-Masala/pull/109) and [splash screen](https://github.com/The-Cupcake-team/Chicken-Masala/pull/61). Browse [all seven merged changes](https://github.com/The-Cupcake-team/Chicken-Masala/pulls?q=is%3Apr+is%3Amerged+author%3Amosayed01).

**Search → Recipe list → Dish details**

[Read the SearchFragment source](app/src/main/java/com/cupcake/chickenmasala/ui/fragment/search/SearchFragment.kt)

## Local development

Open the project in Android Studio with Android SDK 33 installed. Use the included Gradle wrapper from the repository root.

```sh
bash gradlew :app:assembleDebug
bash gradlew :app:testDebugUnitTest
bash gradlew :app:installDebug
```

The last command requires a connected device or emulator running Android API 23 or later.
