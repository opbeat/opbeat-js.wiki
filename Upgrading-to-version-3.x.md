Notable changes in v3:

- The `dist` folder has been removed from the npm package. Release files are now in the main directory.

**For AngularJS users**

- The AngularJS integration now has its own [`npm`](https://www.npmjs.com/package/opbeat-angular) and `bower` package called `opbeat-angular`. Please install that instead of `opbeat-js`.

- The `angular-opbeat.*` files have been renamed. Release files for angular integration are now named `opbeat-angular.*`.

- Remove $opbeatProvider.install() from your configuration section.