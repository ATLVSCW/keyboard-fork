# HANDOFF: Offline Voice Input fork, plus HeliBoard fork cleanup

## TO-DO (complaints first)
1. Voice keyboard does not switch back to HeliBoard after it closes. (Fix in the Offline Voice Input fork. Details below.)
2. Voice keyboard colors do not match HeliBoard. It has no color settings, only Light, Dark, or System theme; colors are set in the app's code (app/src/main/res/values-night/colors.xml for dark, values/colors.xml for light, plus the theme's own colors such as the purple mic button). Change them to match HeliBoard_Colors.md in this folder.
3. C may do more color customization later, after his own edits.
4. Clean up both forks (this HeliBoard fork and the Offline Voice Input fork). Keep only: the handoff, the app code, and the releases. Go through each fork with C first and list what is there; delete extra folders only on C's word. These are simple apps.

## PROJECT
1. App: Offline Voice Input by notune (package dev.notune.transcribe)
2. Original repo: https://github.com/notune/android_transcribe_app
3. C has forked it on GitHub. Work in C's fork, not the original. (As of 2026-12-01, Claude could not find the fork under ATLVSCW; C to confirm its name or give access.)
4. Device: Samsung S9 Plus tablet. Main keyboard: HeliBoard (C's fork: ATLVSCW/keyboard-fork).

## HOW IT WORKS NOW
1. C uses HeliBoard as his default keyboard.
2. HeliBoard has no voice engine. Its toolbar mic key switches the active keyboard to the Offline Voice Input voice keyboard.
3. Offline Voice Input must stay enabled in Settings > General management > Keyboard list and default, or HeliBoard's mic key disappears.

## THE PROBLEM
1. C taps HeliBoard's mic key. The keyboard switches to the Offline Voice Input voice keyboard.
2. C leaves without switching back. For example: he presses Back, taps outside the text field, or leaves the app, and the keyboard closes.
3. Later, C taps a text field again. The voice keyboard comes up instead of HeliBoard.
4. Google's voice typing switches back by itself; this app does not. The fix goes in the voice app, because HeliBoard is not running once the switch happens. No Samsung setting fixes it.

## WANTED BEHAVIOR
1. When the voice keyboard closes or hides for any reason, the next time a keyboard opens it should be HeliBoard (the previous keyboard), not the voice keyboard.
2. Only change this one behavior (and the colors in to-do item 2). Do not change transcription, the popup voice input, live subtitles, models, or any other setting.

## LIKELY FIX (to confirm in the code)
1. The voice keyboard is an InputMethodService. When its input view finishes or its window hides (onFinishInputView or onWindowHidden), call switchToPreviousInputMethod() (Android 9+) so the system goes back to the last keyboard.
2. Make sure this does not fire in the middle of a recording the user still wants. If "Record in background" is on, the switch back should wait until the text is inserted.
3. Optional: add a settings toggle, "Switch back to previous keyboard when hidden," default ON.

## C'S RULES FOR THIS WORK
1. Builds happen on GitHub only.
2. Change only what is being discussed. Check that nothing else changed before sending it back.
3. Any complaint or test failure goes to the top of the to-do list and gets fixed before new features.
4. Explain things simply: plain words, short sentences.
5. Ask C before starting to code anything, and do not push without his word.
