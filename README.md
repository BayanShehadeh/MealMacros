# MealMacros

Expo (React Native) app for logging meals and tracking daily macros: **calories**, **protein**, **carbs**, and **fat**.

Data is stored **locally on the device** with AsyncStorage (no cloud backend). Built with **Expo SDK 58** and **Expo Router**.

---

## Features

| Feature | Description |
|---|---|
| Add meal | Name, calories, protein, carbs, fat |
| Home dashboard | Daily totals + recent meals |
| All meals | Full list, clear all, delete items |
| Share / Copy | Daily summary text |
| Reminders | Local notifications at 12:00 and 18:00 (shown on non-Android) |
| Persistence | Survives app restarts via AsyncStorage |

---

## Screens & navigation

The app uses a **root Stack** that hosts a **Tabs** group with three screens.

```mermaid
flowchart TB
  Root["src/app/_layout.tsx<br/>Root Stack"]
  Tabs["src/app/(tabs)/_layout.tsx<br/>Bottom Tabs"]

  Home["Home<br/>index.tsx"]
  Add["Add Meal<br/>add-meal.tsx"]
  All["All Meals<br/>meals.tsx"]

  Root --> Tabs
  Tabs --> Home
  Tabs --> Add
  Tabs --> All

  Home -->|"after save: router.push('/')"| Add
```

### Screen roles

| Screen | Route file | Role |
|---|---|---|
| **Home** | `(tabs)/index.tsx` | Totals, share/copy, reminders toggle, recent meals |
| **Add Meal** | `(tabs)/add-meal.tsx` | Form to create a meal, then returns to Home |
| **All Meals** | `(tabs)/meals.tsx` | Full meal list + clear all |

---

## Home screen composition

```mermaid
flowchart TB
  Home["Home Screen"]

  Home --> Title["Title + ShareButton"]
  Home --> Header["HomeHeader<br/>current date"]
  Home --> Grid["MacroGrid → MacroCard × 4"]
  Home --> Copy["CopyButton"]
  Home --> Reminder["ReminderToggle<br/>(hidden on Android)"]
  Home --> Recent["RecentMeals → MealItem"]
```

---

## Data flow

```mermaid
flowchart LR
  UI["Screens / Components"]
  Storage["src/storage/meals.ts"]
  AS["AsyncStorage<br/>key: meals"]

  UI -->|"getMeals / addMeal / deleteMeal / clearAllMeals"| Storage
  Storage -->|"JSON read/write"| AS
```

### Meal model

```ts
type Meal = {
  id: string;
  name: string;
  calories: number;
  protein: number;
  carbs: number;
  fat: number;
  createdAt: string; // ISO date
};
```

---

## Project structure

```text
MealMacros/
├── app.json                 # Expo app config (name, slug, scheme)
├── package.json             # Dependencies & scripts
├── src/
│   ├── app/
│   │   ├── _layout.tsx      # Root Stack
│   │   └── (tabs)/
│   │       ├── _layout.tsx  # Tab bar (Home / Add / All)
│   │       ├── index.tsx    # Home
│   │       ├── add-meal.tsx # Add meal form
│   │       └── meals.tsx    # All meals
│   ├── components/
│   │   ├── HomeHeader.tsx
│   │   ├── MacroGrid.tsx
│   │   ├── MacroCard.tsx
│   │   ├── RecentMeals.tsx
│   │   ├── MealItem.tsx
│   │   ├── ShareButton.tsx
│   │   ├── CopyButton.tsx
│   │   └── ReminderToggle.tsx
│   ├── storage/
│   │   └── meals.ts         # AsyncStorage CRUD
│   ├── styles/
│   │   └── global.ts        # Colors + shared styles
│   └── utils/
│       └── notifications.ts # Local reminder scheduling
└── assets/                  # Icons & images
```

---

## Libraries used

### Core

| Library | Purpose in this app |
|---|---|
| `expo` (~58) | Expo runtime / tooling |
| `react` / `react-native` | UI framework |
| `expo-router` | File-based navigation (Stack + Tabs) |
| `typescript` | Type safety |

### Navigation & UI

| Library | Purpose |
|---|---|
| `@react-navigation/native` | Navigation foundation (via Expo Router) |
| `@react-navigation/bottom-tabs` | Tab navigator support |
| `@expo/vector-icons` | Tab icons (Ionicons) |
| `react-native-safe-area-context` | Safe area handling |
| `react-native-screens` | Native screen containers |
| `react-native-gesture-handler` | Gestures for navigation |
| `react-native-reanimated` | Animation support for navigation/UI |
| `react-native-worklets` | Required peer for Reanimated |

### Data & device features

| Library | Purpose |
|---|---|
| `@react-native-async-storage/async-storage` | Persist meals locally |
| `expo-clipboard` | Copy daily summary |
| `expo-haptics` | Success feedback when adding a meal |
| `expo-notifications` | Schedule lunch/dinner reminders |
| `react-native` `Share` API | Share daily summary (via `ShareButton`) |

### Expo supporting packages

| Library | Purpose |
|---|---|
| `expo-constants` | App/runtime constants |
| `expo-linking` | Deep linking support for Router |
| `expo-splash-screen` | Splash screen config |
| `expo-status-bar` | Status bar styling |
| `expo-system-ui` | System UI appearance |
| `expo-font` / `expo-image` / `expo-web-browser` | Expo modules used by the template/toolchain |

### Library map (simplified)

```mermaid
flowchart TB
  App["MealMacros App"]

  App --> Router["expo-router"]
  App --> Storage["async-storage"]
  App --> Notify["expo-notifications"]
  App --> Clipboard["expo-clipboard"]
  App --> Haptics["expo-haptics"]
  App --> Icons["@expo/vector-icons"]

  Router --> TabsNav["bottom-tabs / native navigation"]
  Router --> Screens["react-native-screens"]
  Router --> Gestures["gesture-handler + reanimated"]
```

---

## Requirements

- Node.js **22.13+**, **24.3+**, or **26+**
- Expo Go **SDK 58** on a physical device (recommended)
- Same Wi‑Fi for LAN QR, or use tunnel mode if needed

---

## Getting started

```bash
# 1) Install dependencies
npm install

# 2) Start Expo (clear cache)
npx expo start -c
```

Then scan the QR code with **Expo Go (SDK 58)**.

### Useful scripts

```bash
npm start          # expo start
npm run android    # expo run:android
npm run ios        # expo run:ios
npm run web        # expo start --web
```

### Tunnel (if LAN QR fails)

```bash
npx expo start -c --tunnel
```

---

## Notes

- **Reminders** use local notifications (not push server). The toggle is hidden on Android in the current Home screen logic (`Platform.OS !== 'android'`).
- **Web**: notifications are not fully supported; use a phone for reminder testing.
- Storage key: `meals` in AsyncStorage.
- Path alias: `@/*` → `./src/*` (see `tsconfig.json`).

---

## Tech snapshot

| Item | Value |
|---|---|
| App name | MealMacros |
| Expo SDK | 58 |
| Router | Expo Router (file-based) |
| Language | TypeScript |
| Persistence | AsyncStorage |
| Platforms | iOS / Android / Web (best on device) |
