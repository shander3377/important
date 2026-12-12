# Society and user login prototype

This React Native app has separate sign-in screens for societies and individual users. [App.js](App.js) registers the initial login screen, both sign-in screens and the home screen with React Navigation's switch navigator.

## Running the app

The project uses Expo SDK 39, React 16 and React Navigation 4. Use an Expo development environment compatible with SDK 39. A current Expo Go installation may require an SDK upgrade before it can open this project.

1. Run `npm install` in the repository root.
2. Review [config.js](config.js) and configure your own Firebase project before testing sign-in.
3. Run `npm start` to open the Expo development server. Use `npm run web` for a browser preview or `npm run android` with an Android emulator.

## Following the login flow

Start with [LoginScreen.js](screens/LoginScreen.js). Compare [SocietyLoginScreen.js](screens/SocietyLoginScreen.js) and [UserLoginScreen.js](screens/UserLoginScreen.js) for the two sign-in paths. The home view is in [HomeScreen.js](screens/HomeScreen.js).
