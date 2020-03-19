## 1. Clone the repository

```bash
git clong git@github.com:bappogroup/bappo-open.git
```
## 2. Project Structure

```sql
.
├── docs -- Documentation
└── packages
    ├── bappo-components
    │   ├── lib -- Components after compile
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
2.Install Dependencies for Storybook-web

```bash
cd ./bappo-open/packages/bappo-components/storybook/storybook-native

yarn
```
3.Install Dependencies for Storybook-web

```
cd ./bappo-open/packages/bappo-components
yarn
```

## 4. Run Storybook-web locally
Go Storybook-web folder and run it. 
```bash
cd ./bappo-open/packages/bappo-components/storybook/storybook-web

npm start
```

After Webpack Building, the storybook will be loaded and you can check all the existing components

![](media/15846042823543.jpg)

**Storybook-web** is for displaying Bappo-components and Functional test. Details can be seen in [Step3. Develop Components and Test](https://github.com/bappogroup/bappo-open/wiki/Step3.-Develop-Components-and-Test)

## 5. Run Storybook-native on a simulator