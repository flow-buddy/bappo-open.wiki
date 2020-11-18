## Step3. Develop Components and Test


```sql
├── src
│   ├── apis
│   ├── primitives -- foundation components
│   ├── components -- components made by primitives
│   ├── internals
│   └── index.js -- New components registering
```

## 1. Start developing
* Go to the `bappo-components/src/components` folder to create a new folder for your new components .e.g. `IconButton`
* Register your new component in `bappo-components/src/index.js`. 
   * Add a new line as shown in the picture.

![](media/15846772638225.jpg)

* Refer to other component folders to build your own components. Here we highly recommend using TypeScript to build your UIs.


## 2. Compile new components

Every time you make a new components or modify the old one, you need to compile the code before you test it on Story-book-web. 
* Go to `bappo-components` folder and build it

**Remember to close you storybook-web or storybook-native project before compiling new components**


```bash
#Go to the root of components project
cd ./bappo-open/packages/bappo-components

#run the build script
npm run build
```

![](media/15850267242256.jpg)

If you see the prompts indicating a successful build, you can go to next step.

## 3. Add new story page for the new component

To make your new components available on story-book, you need to add new story display page. 

**Noticed that**: Storybook-web and Storybook-native share **the same** "story contents". You only need to add new page under `/bappo-open/packages/bappo-components/storybook/storybook-native/storybook/stories`

**1.Create new story**
Go to the `stories` folder.


```bash
cd ./bappo-open/packages/bappo-components/storybook/storybook-native/storybook/stories
```

Follow the patterns to build your own story page.
![](media/15850275668858.jpg)

**2.Write your example**

In each `example.js` file you can write the features of your new component. The following picture shows the definition of `name`,`color` and `onPress` event of the `IconButton` components.
 
![](media/15850277895163.jpg)

## 4. Start storybook and Test your components

### 4.1 Test the performance on web-browser


Go to `storybook-web` folder and run the web server


```bash
cd ./bappo-open/packages/bappo-components/storybook/storybook-web

npm start
```

A web browser window will be open automatically. Navigate to your new components page and example, in this case `Icon Button`
![-w940](media/15850420398461.jpg)


### 4.2 Test the performance on ios
* Start the web server. Go to the storybook-native folder

```bash
cd ./bappo-open/packages/bappo-components/storybook/storybook-native/

npm start
```

* Run the Storybook-native on Android simulator. 
**Keep the web browser server running**, and open **a new  terminal** then start the ios simulator under the same folder

```bash
cd ./bappo-open/packages/bappo-components/storybook/storybook-native
# start the simulator
react-native run-ios
```

**Since Bappo-components is designed for cross platform.**
If your components works well on mobile your will see your UI like this


<div align=center><img width="300" src="media/15850419802010.jpg"/></div>


If there some code not compatible with mobile platform you may seen error like this.

<div align=center><img width="300" src="media/15850294351429.jpg"/></div>


### 4.3 Test the performance on android
* Start the web server. Go to the storybook-native folder

```bash
cd ./bappo-open/packages/bappo-components/storybook/storybook-native/

npm start
```

* Run the Storybook-native on Android simulator. 
**Keep the web browser server running**, and open **a new  terminal** then start the simulator under the same folder

```bash
cd ./bappo-open/packages/bappo-components/storybook/storybook-native
# start the simulator
react-native run-android
```

**Since Bappo-components is designed for cross platform.** 
If your components works well on mobile your will see your UI like this


<div align=center><img width="300" src="media/15850421199629.jpg"/></div>
If there some code not compatible with mobile platform you may seen error like this.

<div align=center><img width="300" src="media/15850290320137.jpg"/></div>

