# CampKeeper

> **Student Number:** ST10521534
> **Full Name:** Vumo Luther Junior Mdhluli

---

## Overview

Camp Keeper is an Android application built with Kotlin that allows users to add, view, and organise their camping gear, food, and supplies. Designed with a warm, earthy colour palette inspired by the outdoors, the app makes it easy to track everything you need before heading into the wild.

---

## Features

- **Splash Screen** — Campfire logo with app name, displays for 3 seconds before transitioning to the main screen
- **Main Screen** — At-a-glance gear summary showing total item types and total quantity packed, calculated using a loop
- **Add Gear** — Form to add new items with a name, category, quantity, and notes
- **Full Gear List** — Detailed view displaying all items with their category, quantity, and specific comments
- **Dark Mode** — Toggle button to switch between light and dark themes
- **Persistent Session Data** — All items are stored in memory for the duration of the app session using parallel arrays

---

## Screenshots

| Splash Screen | Main Screen | Add Gear | Gear List |
|---|---|---|---|
| Campfire logo on dark green background | Summary card + action buttons | Input form with category spinner | Scrollable list of item cards |

---

## Tech Stack

| Tool | Version |
|---|---|
| Language | Kotlin |
| Minimum SDK | API 24 (Android 7.0) |
| Target SDK | API 34 (Android 14) |
| Gradle Wrapper | 8.9 |
| Android Gradle Plugin | 8.5.0 |
| Kotlin | 1.9.24 |
| Java Compile Target | VERSION\_17 (JVM 21 compatible) |

---

## Project Structure



## Data Storage

Camp Keeper uses **parallel arrays** to store all item data, managed through the `GearRepository` singleton object:

```kotlin
private val itemNames:      MutableList<String> // Item names
private val itemCategories: MutableList<String> // Categories
private val itemQuantities: MutableList<Int>    // Quantities
private val itemNotes:      MutableList<String> // Notes/comments
```

### Pre-loaded Sample Data

| Item | Category | Quantity | Notes |
|---|---|---|---|
| Tent | Shelter | 1 | 4-person waterproof |
| Marshmallows | Food | 3 | For s'mores (mega size) |
| Flashlight | Safety | 2 | Check batteries (AA) |

---

## Colour Scheme

| Colour Name | Hex Code | Usage |
|---|---|---|
| Dark Green | `#283618` | Header, splash background, status bar |
| Olive | `#606C38` | Summary card, secondary buttons |
| Cream | `#FEFAE0` | Main background, text on dark |
| Tan | `#DDA15E` | Accents, notes field, card borders |
| Brown | `#BC6C25` | Primary action buttons |

---

## Screens

### Splash Screen (`SplashActivity`)
Displays the campfire vector logo centred on screen with "Camp Keeper" written in a serif font directly below it. After 3 seconds the app automatically navigates to the main screen. The splash activity is closed on transition so the back button cannot return to it.

### Main Screen (`MainActivity`)
The central hub of the app. Displays a gear summary card showing the number of item types packed and the total quantity, both calculated using a `for` loop over the repository data. Provides three buttons: Add Gear, View Full Gear List, and the dark/light mode toggle.

### Add Gear Screen (`AddGearActivity`)
A scrollable form with four input fields: item name, category (Spinner dropdown), quantity (numeric), and notes. Input is validated before saving — the name field must not be blank and the quantity must be a positive integer. On success, the item is appended to the parallel arrays in `GearRepository` and the user is returned to the main screen.

### Gear List Screen (`GearListActivity`)
Dynamically renders a styled card for every item stored in the repository. Each card shows the item name, category, quantity, and notes. Cards are built programmatically in Kotlin and added to a `LinearLayout` inside a `ScrollView` so any number of items can be displayed.

---

## Getting Started

### Prerequisites
- Android Studio Hedgehog (2023.1.1) or newer
- JDK 21
- Android SDK with API 24 and API 34 installed

### Running the App

1. Extract `CampKeeper.zip`
2. Open Android Studio and select **File → Open**
3. Navigate to and select the `CampKeeper` folder
4. Wait for the Gradle sync to complete
5. Connect a device or start an emulator running API 24 or higher
6. Click **Run ▶** or press `Shift + F10`

### Build from Command Line

```bash
cd CampKeeper
./gradlew assembleDebug
```

The APK will be output to `app/build/outputs/apk/debug/app-debug.apk`.

---

## Supported Item Categories

- Shelter
- Food
- Safety
- Camp Gear
- Supplies
- Clothing
- Other

---

## License

This project was created for academic purposes.
**Student Number:** ST10521534 | **Name:** Vumo Luther Junior Mdhluli
