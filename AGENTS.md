# AGENTS.md - DexJapaneseImePoC

## Project goal

Build a small Android/Kotlin technical PoC for a Samsung DeX-oriented Japanese IME.
The first milestone is not a complete Japanese IME. The v0.1 goal is to verify whether a candidate window can be shown near the text cursor in Samsung DeX.

## Scope for v0.1

Implement only the minimum required for the PoC:

- Android `InputMethodService`
- External keyboard input handling
- `InputConnection.requestCursorUpdates()`
- `onUpdateCursorAnchorInfo()` logging
- Dummy candidate UI near the cursor or a documented fallback position
- Enter to commit a dummy candidate
- Esc to hide the candidate UI
- Logcat output useful for real-device DeX verification

## Out of scope for v0.1

Do not add these unless explicitly requested:

- Mozc
- JNI / C++
- Real kana-kanji conversion
- Room / database
- Hilt / dependency injection
- Jetpack Compose
- Network communication
- Cloud conversion
- Settings screen
- Store release preparation
- Flick keyboard
- Gboard replacement features

## Technical constraints

- Language: Kotlin
- UI: classic Android View, `PopupWindow`, or a simple custom View
- Prefer simple, readable code over architecture complexity
- Keep dependencies minimal
- Do not introduce internet access or telemetry
- Do not rename the package unless asked
- Avoid broad refactors unrelated to the requested task

## Expected package / file direction

Target package is currently expected to be similar to:

```text
com.example.dexime
```

Expected implementation files may include:

```text
app/src/main/java/com/example/dexime/DexImeService.kt
app/src/main/java/com/example/dexime/CandidatePopup.kt
app/src/main/java/com/example/dexime/CursorAnchorTracker.kt
app/src/main/java/com/example/dexime/DexModeDetector.kt
app/src/main/res/xml/method.xml
app/src/main/res/xml/editor_subtype.xml
```

Use the existing project structure if it differs.

## Verification

After code changes, report:

- Files changed
- How to build
- How to enable the IME on Android
- What to check in Logcat
- Known limitations, especially around `CursorAnchorInfo` availability on Samsung DeX

Do not claim DeX behavior is confirmed unless it was verified on a real Galaxy device in DeX mode.
