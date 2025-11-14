# To-Do List App

A simple and elegant To-Do List application built with React Native and TypeScript. This app allows you to manage your tasks with features like adding, completing, and removing todo items.

## Features

- ✅ Add new todo items
- ✅ Mark items as completed/uncompleted (checkbox toggle)
- ✅ Remove items from the list
- ✅ Clean and modern UI design
- ✅ TypeScript for type safety
- ✅ Unit tests included

## Prerequisites

Before you begin, ensure you have met the following requirements:

- **Node.js** >= 20 (check with `node --version`)
- **npm** or **yarn** package manager
- **React Native development environment** set up:
  - For **iOS**: macOS with Xcode installed
  - For **Android**: Android Studio with Android SDK installed

> **Note**: Make sure you have completed the [React Native Environment Setup](https://reactnative.dev/docs/set-up-your-environment) guide before proceeding.

## Installation

1. Clone the repository (if applicable) or navigate to the project directory:
   ```sh
   cd todoApp
   ```

2. Install dependencies:
   ```sh
   # Using npm
   npm install

   # OR using Yarn
   yarn install
   ```

3. For iOS only - Install CocoaPods dependencies:
   ```sh
   # First time setup
   bundle install

   # Install pods
   cd ios
   bundle exec pod install
   cd ..
   ```

## Running the App

### Step 1: Start Metro Bundler

Start the Metro bundler (JavaScript build tool for React Native):

```sh
# Using npm
npm start

# OR using Yarn
yarn start
```

Metro will start and display a QR code. Keep this terminal window open.

### Step 2: Run on Android

Open a **new terminal window** and run:

```sh
# Using npm
npm run android

# OR using Yarn
yarn android
```

This will:
- Build the Android app
- Install it on your connected device/emulator
- Start the app automatically

### Step 3: Run on iOS

Open a **new terminal window** and run:

```sh
# Using npm
npm run ios

# OR using Yarn
yarn ios
```

This will:
- Build the iOS app
- Launch it in the iOS Simulator (or connected device)

> **Note**: iOS development requires macOS and Xcode.

## Development

### Hot Reload

The app supports Fast Refresh. When you save changes to your code:
- The app will automatically update
- State is preserved (usually)
- No need to manually reload

### Manual Reload

If you need to forcefully reload the app:

- **Android**: Press `R` key twice or `Ctrl + M` (Windows/Linux) / `Cmd + M` (macOS) → Select "Reload"
- **iOS**: Press `R` in the iOS Simulator

### Project Structure

```
todoApp/
├── App.tsx                 # Main application component with todo list logic
├── __tests__/
│   └── App.test.tsx        # Unit tests for the App component
├── android/                # Android native code
├── ios/                    # iOS native code
├── package.json            # Dependencies and scripts
└── README.md              # This file
```

## Testing

This project includes unit tests to ensure the app works correctly.

### Running Tests

Run all tests:

```sh
# Using npm
npm test

# OR using Yarn
yarn test
```

### Running Tests in Watch Mode

To run tests in watch mode (automatically re-runs on file changes):

```sh
# Using npm
npm test -- --watch

# OR using Yarn
yarn test --watch
```

### Running Specific Test Files

To run a specific test file:

```sh
# Using npm
npm test -- App.test.tsx

# OR using Yarn
yarn test App.test.tsx
```

### Test Coverage

To generate a test coverage report:

```sh
# Using npm
npm test -- --coverage

# OR using Yarn
yarn test --coverage
```

### Test Details

The test suite (`__tests__/App.test.tsx`) includes the following tests:

1. **`renders without crashing`** - Verifies the app component renders successfully
2. **`renders the main container structure`** - Checks that the component tree is created properly
3. **`displays title text`** - Verifies the "To-Do List" title is displayed
4. **`has input and list components structure`** - Confirms the UI structure includes necessary components

All tests use `ReactTestRenderer` for component testing and are wrapped with `ReactTestRenderer.act()` to handle async updates properly.

## Available Scripts

| Script | Description |
|--------|-------------|
| `npm start` | Start Metro bundler |
| `npm run android` | Build and run on Android |
| `npm run ios` | Build and run on iOS |
| `npm test` | Run test suite |
| `npm run lint` | Run ESLint to check code quality |

## Troubleshooting

### Metro Bundler Issues

If Metro bundler has issues, try:

```sh
# Clear Metro cache
npm start -- --reset-cache

# OR
yarn start --reset-cache
```

### Android Build Issues

- Ensure Android SDK is properly installed
- Check that `ANDROID_HOME` environment variable is set
- Try cleaning the build: `cd android && ./gradlew clean && cd ..`

### iOS Build Issues

- Ensure CocoaPods are installed: `bundle exec pod install` in `ios/` directory
- Clean build folder in Xcode: `Product` → `Clean Build Folder` (Cmd + Shift + K)
- Reset iOS Simulator: `Device` → `Erase All Content and Settings`

### Test Issues

If tests fail:

- Clear Jest cache: `npm test -- --clearCache`
- Ensure all dependencies are installed: `npm install`
- Check that Node.js version is >= 20

## Technology Stack

- **React Native** 0.82.1 - Mobile framework
- **TypeScript** 5.8.3 - Type safety
- **React** 19.1.1 - UI library
- **Jest** 29.6.3 - Testing framework
- **React Test Renderer** - Component testing

## Learn More

- [React Native Documentation](https://reactnative.dev/docs/getting-started)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [Jest Documentation](https://jestjs.io/docs/getting-started)
- [React Native Testing Library](https://callstack.github.io/react-native-testing-library/)

## License

This project is private and proprietary.
