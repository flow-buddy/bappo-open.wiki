## 1. Clone the repository

```bash
git clong git@github.com:bappogroup/bappo-open.git
```
## 2. Project Structure
**bappo-components** folder is the place we develop cross-platform components for Bappo-app.

**storybook** folder is the place where we store the display and testing project. This project is using [Storybook](https://storybook.js.org/) to show the use of bappo-components in each [story page](https://storybook.js.org/docs/basics/writing-stories/).

Each story page is React based, components are imported from `bappo-components/src`. Developer can use it to test functions they made on their own components.
```sql
.
├── docs -- Documentation
└── packages
    ├── bappo-components
    │   ├── es -- Components after compile (ES modules)
    │   │   ├── apis
    │   │   ├── components
    │   │   ├── internals
    │   │   └── primitives
    │   ├── lib -- Components after compile (CommonJs)
    │   │   ├── apis
    │   │   ├── components
    │   │   ├── internals
    │   │   └── primitives
    │   ├── scripts
    │   ├── src -- Components source code
    │   │   ├── apis
    │   │   ├── components
    │   │   ├── internals
    │   │   └── primitives
    │   └── storybook -- Web and Mobile displaying and Function testing
    │       ├── storybook-native --Mobile displaying and Function testing
    │       └── storybook-web --Web displaying and Function testing
    └── bappo-grid
```

## 3. Install Dependencies
1.Install Dependencies for Storybook-web
```bash
cd ./bappo-open/packages/bappo-components/storybook/storybook-web

yarn
```
2.Install Dependencies for Bappo-components

```
cd ./bappo-open/packages/bappo-components
yarn
```
3.Install Dependencies for Storybook-native

```bash
cd ./bappo-open/packages/bappo-components/storybook/storybook-native

yarn
```


## 4. Run Storybook-web locally
Go Storybook-web folder and run it. 
```bash
cd ./bappo-open/packages/bappo-components/storybook/storybook-web

yarn start
```

After Webpack Building, the storybook will be loaded and you can check all the existing components

![](media/15846676149962.jpg)


**Storybook-web** is for displaying Bappo-components and Functional test. Details can be seen in [Step3. Develop Components and Test](https://github.com/bappogroup/bappo-open/wiki/Step3.-Develop-Components-and-Test)

## 5. Run Storybook-native on a IOS simulator

* Go to `ios` folder under `storybook-native` and install the Xcode project dependencies with `pod install`

```bash
cd ./bappo-open/packages/bappo-components/storybook/storybook-native/ios

pod install
```

* Start the web server. Go to the storybook-native folder

```bash
cd ./bappo-open/packages/bappo-components/storybook/storybook-native/

##use one of the following command

npm start

or

react-native start --projectRoot storybook
```


Go to next step until you see the following prompt

![](media/15846709533976.jpg)


* Run the Storybook-native on Android simulator. 
**Keep the web browser server running**, and open **a new  terminal** then start the simulator under the same folder

```bash
cd ./bappo-open/packages/bappo-components/storybook/storybook-native

react-native run-ios
```

Waite for few minutes. It depends on your CPU, memory. Then you will see the storybook on mobile.

<div align=center><img width="300" src="media/15846742266884.jpg"/></div>



## 6. Run Storybook-native on a Android simulator

* Start the web server. Go to the storybook-native folder

```bash
cd ./bappo-open/packages/bappo-components/storybook/storybook-native/

##use one of the following command

npm start

or

react-native start --projectRoot storybook
```


Go to next step until you see the following prompt

![](media/15846709533976.jpg)


* Run the Storybook-native on Android simulator. 
**Keep the web browser server running**, and open **a new  terminal** then start the simulator under the same folder

```bash
cd ./bappo-open/packages/bappo-components/storybook/storybook-native

react-native run-android

```

Waite for few minutes. It depends on your CPU, memory. Then you will see the storybook on mobile.

<div align=center><img width="300" src="media/15846746007431.jpg"/></div>

