Using `preload` scripts is slightly different in `electron-forge` than in normal `electron`.

All `preload` files must have a simple launcher file that looks something like this.

```js
// preload-launcher.js
const { remote } = require('electron');

require('electron-compile/lib/initialize-renderer').initializeRendererProcess(remote.getGlobal('globalCompilerHost').readOnlyMode);

require('path/to/real/preload');
```

This is just so that `electron-compile` can initialize before your preload script runs.

So when you make your `BrowserWindow` your code would change as follows.

```js
// Normal Way
const mainWindow = new BrowserWindow({
  webPreferences: {
    preload: 'path/to/real/preload',
  },
});

// In electron-forge
const mainWindow = new BrowserWindow({
  webPreferences: {
    preload: 'path/to/preload-launcher.js',
  },
});
```

If you have any questions  you can ask in the [Electron Slack channel](https://github.com/electron/electron#community) (we hang out there a lot).  If you really can't make it work you can raise an issue here and we will help you out.