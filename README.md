# Quiz & Practice Application

A mobile quiz and practice application built with **React Native** and **Expo**. The project is organized around a simple quiz flow with three navigation screens: Home, Quiz, and Result.

> **Repository note:** The current GitHub repository contains the Expo entry point and project configuration, but the `src/screens` and `src/theme.js` files imported by `App.js` are not currently present in the repository. Add those source files before expecting the app to run successfully from a fresh clone.

## Features

The checked-in application structure confirms the following:

- **Home screen entry point** – the first screen in the app's navigation flow.
- **Quiz screen** – a dedicated screen for the quiz experience.
- **Result screen** – a separate destination for displaying quiz results.
- **Stack navigation** – powered by React Navigation Native Stack.
- **Expo development workflow** – run and preview the app with Expo.
- **Portrait, light-mode configuration** – configured in `app.json`.

The exact quiz content, question types, scoring rules, and result details depend on the screen implementations, which are not yet included in this repository.

## Tech Stack

| Technology | Purpose |
| --- | --- |
| React Native | Cross-platform mobile UI |
| React | Component-based application interface |
| Expo | Development and app tooling |
| React Navigation | Navigation between app screens |
| JavaScript | Application development |

## Getting Started

### Prerequisites

- Node.js (LTS recommended)
- npm
- Expo Go on an Android or iOS device, or an emulator/simulator

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/mahi780/QUIZ-PRACTICE-APPLICATION.git
   cd QUIZ-PRACTICE-APPLICATION
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Ensure the missing application files are added:
   - `src/screens/HomeScreen.js`
   - `src/screens/QuizScreen.js`
   - `src/screens/ResultScreen.js`
   - `src/theme.js`

4. Start Expo:

   ```bash
   npx expo start
   ```

5. Scan the QR code using Expo Go, or launch an available emulator.

### Available npm scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the Expo development server |
| `npm run android` | Start Expo with the Android target |
| `npm run ios` | Start Expo with the iOS target |

## Application Flow

```text
Home Screen
    |
    v
 Quiz Screen
    |
    v
 Result Screen
```

The navigation stack is configured in `App.js`. The screen components are expected to be implemented in `src/screens/`.

## Screenshots

Screenshots of the running application have not been committed to this repository yet. Add genuine app captures in an `assets/screenshots/` folder and embed them here, for example:

```md
![Home Screen](assets/screenshots/home.png)
![Quiz Screen](assets/screenshots/quiz.png)
![Result Screen](assets/screenshots/result.png)
```

Suggested captures:
- Home screen
- An active quiz question
- Result / score screen

## Learning Resources

- [React Native Documentation](https://reactnative.dev/docs/getting-started)
- [Expo Documentation](https://docs.expo.dev/)
- [React Navigation Documentation](https://reactnavigation.org/docs/getting-started/)
- [JavaScript Guide – MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)

## Project Structure

```text
QUIZ-PRACTICE-APPLICATION/
├── App.js
├── app.json
├── package.json
├── package-lock.json
├── expo-go-qr.svg
└── src/
    ├── screens/
    │   ├── HomeScreen.js
    │   ├── QuizScreen.js
    │   └── ResultScreen.js
    └── theme.js
```

The `src/` entries above show the paths imported by `App.js`; they still need to be added to the repository.

## Author

**Ayush Tendulkar**

---

Made as a React Native learning project.
