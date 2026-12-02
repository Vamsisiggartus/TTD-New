# TTD Pilgrim Keyboard (v3.2.0) - Android IME & Dropdown Auto-Select Helper

A native Android custom keyboard (Input Method Service) paired with an Accessibility Dropdown Helper designed for rapid pilgrim entry on the Official TTD Android app and booking portal.

## Key Capabilities
1. **Sequential Auto-Advance + Context Detection**:
   - Inspects `EditorInfo` (`fieldName`, `hintText`, `label`, `autofillHints`, `inputType`) using word-boundary and synonym matching (`FieldDetector.kt`).
   - When the TTD app hides hints after an auto-advance jump (such as moving from `Age` to `Gender`), the keyboard remembers its sequential order (`Name -> Age -> Gender -> Photo ID Type -> ...`) instead of resetting to `Name`.
2. **Automated Dropdown Selection (`Gender`, `Photo ID Type`, Custom Dropdowns)**:
   - Built-in `Gender` and `Photo ID Type` fields (plus any custom field marked as `Dropdown`) dispatch a selection request through `DropdownSelectionBus` to `TTDDropdownAccessibilityService`.
   - When Auto-Advance hops from `Age` to `Gender` and you tap a pilgrim card (e.g. `Male`), the Accessibility Helper locates the `Gender` dropdown trigger, opens it if closed, matches the stored option safely (`"Male"` never collides with `"Female"`), clicks it, and advances the keyboard tab to `Photo ID Type`.
3. **Customizable Devotees, Order & Field Types**:
   - Add/edit devotees and their custom field values in `MainActivity`.
   - Reorder fields, toggle visibility, switch any field between `Text` and `Dropdown`, and add custom dropdown fields.

## Setup on Android (Including Android 13/14+ Sideloaded APKs)
1. Install the APK (`app-debug.apk`).
2. Open **TTD Pilgrim Keyboard**:
   - Tap **Open Keyboard Settings** -> enable *TTD Pilgrim Fast-Fill*.
   - Tap **Accessibility Settings** -> enable *TTD Dropdown Auto-Select Helper*.
   - *Android 13/14+ note*: If Accessibility is greyed out for a sideloaded APK, tap **App Info** inside the app -> tap the top-right **3-dot menu (`⋮`)** -> choose **Allow restricted settings**, then return to Accessibility Settings and enable it.
3. Tap **Test Context-Aware Keyboard** inside the app to verify `Name -> Age -> Gender (Dropdown) -> Photo ID Type (Dropdown)` end-to-end before switching to the Official TTD app.

## Building the APK in GitHub Actions (No Android Studio Required)
1. Upload the contents of this `TTDPilgrimKeyboard-Android` folder to a GitHub repository.
2. Open the **Actions** tab and run **Build TTD Pilgrim Keyboard APK** (or push to `main`).
3. Download `app-debug.apk` from the workflow run's **Artifacts**.
