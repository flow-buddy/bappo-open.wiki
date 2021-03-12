## Important
React-native version 0.62.2 is a configured version to run storybook-native for now.

# Setup

1. Clone the repo

1. Setup storybook for web and native specified below

1. Install dependencies
   ```sh
   cd /path/to/bappo-components
   yarn
   ```

1. Install `flow` plugin on your editor

## Setup storybook for web

1. Build bappo-components
   ```sh
   cd /path/to/bappo-components
   yarn
   ```

1. Start storybook
   ```sh
   cd /path/to/bappo-components/storybook/storybook-web
   npm start
   ```

## Setup storybook for native

1. Create a symlink for xcode to `node` if you don't have: `ln -sf $(which node) /usr/local/bin/node`

1. Make sure you don't have any other react native app running (Kill all Metro bundler processes)

1. Install app on ios simulator
   ```sh
   cd /path/to/bappo-components/storybook/storybook-native
   yarn
   react-native run-ios
   ```
   If app cannot be installed - run `cmd + option + shift + K` in xcode and try again

   (Ignore error and close metro bundler)

1. Build bappo-components
   ```sh
   cd /path/to/bappo-components/storybook/storybook-native
   ./setup.sh
   ```
   
1. Start storybook
   ```sh
   cd /path/to/bappo-components/storybook/storybook-native
   npm run storybook -- --reset-cache
   ```
   Then reload the 'example' app

## Developing Native

Every time you make a change in the components and want to see in storybook:

Open another tab, go to `storybook-native`, run `./setup.sh`, then reload in simulator

## Developing Web

Every time you make a change in the components and want to see in storybook

1. Make sure there are no eslint or flow errors
   ```sh
   npm run lint && npm run flow
   ```

1. Build bappo-components
   ```sh
   cd /path/to/bappo-components
   npm run build
   ```

1. If web storybook crashes, kill it and restart
   ```
   npm start
   ```

## When you add a third-party library

Add flow lib def by running `yarn flow-typed install` under root

Optional: if you want flow to skip checking the node_module, add it to `.flowconfig` - `ignore`

## Deploy new version to NPM

`npm version xxx`

`npm publish`

## Incorporate new version in bappo-web and bappo-native

Change the version number in `package.json` and install

## Troubleshooting

1. If ios buildtime gives you an error about a pod: delete the `ios/Pods` folder and `npx pod-install --repo-update`

