# Movie Feedback App — PRO-C143

A mobile movie browser prototype with actions for liking, disliking and marking a recommendation as unwatched. The `home.js` implementation fetches movie details and submits feedback.

## Local setup

Use a Node.js and Expo toolchain compatible with the checked-in Expo SDK **41**. A current Expo Go client may require the project to be upgraded before it can load.

`App.js` imports `./screens/Home`, but the checkout contains `home.js` at the root. Correct the import and configure a reachable movie API before starting.

Run from the repository root.

```sh
npm ci
npm start
```

## Source guide

- [App.js](App.js) is the app entry point.
- [package.json](package.json) lists the Expo, React Native and related dependencies.
- Screens and navigation: [home.js](home.js).
