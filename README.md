<div align="center">

# ToDo React Native App

A cross-platform to-do app built with React Native, Expo Router and NativeWind, with tasks persisted on-device via AsyncStorage.

![React Native](https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/NativeWind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

</div>

## Overview

A personal mobile project: a simple to-do application that runs on Android, iOS and the web through Expo. State is handled with React's `useReducer` (add, toggle, delete, load actions) and saved to AsyncStorage so tasks survive app restarts. An earlier "goals" UI built with `StyleSheet` is kept in `v0.2/` as a backup.

## Features

- Add new tasks (from the Save button or the keyboard submit action)
- Mark tasks as completed / not completed, shown with strike-through styling
- Delete tasks
- Data persistence with AsyncStorage, loaded on app start
- Unique task IDs generated with `react-native-uuid`
- Utility-class styling with NativeWind (Tailwind CSS for React Native)

## Tech Stack

| Layer | Technology |
|-------|------------|
| Framework | React Native 0.74, Expo SDK 51, Expo Router 3 |
| Language | TypeScript 5.3 |
| Styling | NativeWind 4, Tailwind CSS 3 |
| Storage | @react-native-async-storage/async-storage |
| Testing | Jest, jest-expo |

## Getting Started

### Prerequisites
- Node.js 18+ and npm
- The Expo Go app on an Android or iOS device (or an Android emulator / iOS simulator)

### Installation & Run
```bash
git clone https://github.com/patricnilackshan/ToDo-ReactNative-App.git
cd ToDo-ReactNative-App
npm install
npx expo start -c     # start Metro with a cleared cache
```

Open the **Expo Go** app on your Android or iOS device and scan the QR code to view the app. Other scripts:

```bash
npm run android    # open on Android
npm run ios        # open on iOS
npm run web        # run in the browser
npm test           # Jest in watch mode
```

## Project Structure

```
ToDo-ReactNative-App/
├── app/
│   └── index.tsx          # main screen: reducer, AsyncStorage persistence, UI
├── assets/images/         # app icon and splash image
├── v0.2/                  # backup of an earlier "goals" UI (app/, components/, assets/)
├── app.json               # Expo configuration
├── global.css             # Tailwind directives for NativeWind
├── tailwind.config.js
├── babel.config.js
├── metro.config.js
└── tsconfig.json
```

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

## Author

**Patric Nilackshan** — [GitHub](https://github.com/patricnilackshan) · [LinkedIn](https://linkedin.com/in/patricnilackshan)
