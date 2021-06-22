# Welcome to the bucketrouter wiki!
## Here are instructions on how to set up bucketrouter
1. Navigate to the releases from the "Code" section of the repo
![](https://docs.github.com/assets/images/help/releases/release-link.png)
2. Download the latest release as a .zip file
3. Unzip the file, pull out bucketrouter and drag and drop it into your project
4. Import into your App.js(x) or whatever your main file is:
`import RoutableApp from './bucketrouter/RoutableApp';`
5. Create a basic route object
```js
const routeObj={
"": (() => <YourMainPage />),
"*": (() => <Your404Page />)
}
```
6. In your App function/component add a RoutableApp component.
```js
function App() {
  return (
    <RoutableApp className="App" routeObj={routeObj} />
  );
}
```
7. You're all set!