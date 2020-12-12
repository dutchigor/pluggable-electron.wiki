# About Pluggable Electron

Pluggable Electron is a framework to build Electron apps that can be extended by other parties. It uses [inversion of control](https://en.wikipedia.org/wiki/Inversion_of_control) and [dependency inversion](https://en.wikipedia.org/wiki/Dependency_inversion_principle) principles for this. In practice, it provides the tools to add extension points to the code of an Electron app. Plugin developers can then write extensions that can be inserted into these extension points.

This framework includes the tools necessary to manage the whole life cycle of these plugins, e.g. writing, installing, uninstalling and updating plugins, and creating and triggering extension points.

<!-- TOC ignore:true -->
## Table of Content

<!-- TOC -->

* [Architecture](#architecture)
* [Plugin Lifecycle](#plugin-lifecycle)
* [Activation Points](#activation-points)
* [Defining and Triggering Extension Points](#defining-and-triggering-extension-points)
* [Additional features](#additional-features)

<!-- /TOC -->

## Architecture
![test](images/Pluggable-Electron-design.svg)
The framework consists of three main concepts, used to manage the plugin lifecycle:
 * **Plugins:** are the npm packages that include the plugin code
 * **Activation points** are used to define the points at which plugins can be activated
 * **Extension points** define the points at which the Electron app can be extended

Plugins are always managed in the main process (see the image above). For now, it is only possible to create extension points on the renderer side. As such, activation points should be managed on the renderer side as well. There are future plans to support extension points in the main process as well.

## Plugin Lifecycle
In essence plugins are npm packages. They can be installed from any npm registry or from a local tar ball as long as it is supported by npm install. Pluggable Electron allows you to install, uninstall, update, activate and deactivate plugins. Although the logic for this is handled in the main process, a facade can be initiated in the renderer. This is then available through the plugins object in pluggable-electron.

#### Example:

```javascript
// main.js
const pe = require( "pluggable-electron" )

// load persisted plugins and use the plugins facade in the renderer
pe.loadPlugins( true )
```
```javascript
// renderer.js
const pe = require( "pluggable-electron" )

// Get plugin file from input when selected and install
document.getElementById( 'install-file-input' ).addEventListener( 'change', e =>
  pe.plugins.install( e.target.files[0].path )
    .then( plugin => plugin.register() ) )
)
```
You can find a complete API definition of the plugins object [here](renderer-API#plugins)

## Activation Points
An activation point is used to define the point in the Electron app's code where plugins should be activated. When an activation point is triggered, a function with a name matching the activation point is called on the entry point of each plugin that is registered to this activation.

 There can be different strategies for activating the plugins, based on e.g. how often plugins are expected to be used and how heavy the expected function are. Examples of activation strategies are:
* Activate all plugins during startup: One point during the app startup for synchronous extensions and one after startup for async extensions
* Activate the relevant plugins just before an extension point is triggered.

Registering a plugin with an activation points is done as follows:
 * Define the activation points for the plugin in the package.json
 * Call Pluggable Electron on startup to register the plugins with their activation point
 * Trigger an activation point to activate all the plugins registered to it

#### Example
```javascript
// Main app preload.js
const pe = require( "pluggable-electron" )

// Enable the plugin facade in the renderer
pe.init( true )

// Get plugins that have been loaded in the main process
// and register them with their activation points
pe.plugins.getActive()
  .then( plugins => plugins.forEach( plugin => plugin.register() ) )

// Make pe available in the renderer without the need to enable node integration
global.pe = pe
```
```javascript
// Main app renderer.js
// Insert this in your code when you are ready to activate the plugins
pe.activation.trigger( 'init' )
```
```json
// Plugin's package.json
{
  "name": "my-cool-plugin",
  "version": "1.0.0",
  "main": "index.js",
  "activationPoints": [
    "init"
  ]
}
```
```javascript
// Plugin's index.js
module.exports.init = () =>  {
  // Register your extensions here
}
```
The full API for activations is available [here](renderer-API#activation)

## Defining and Triggering Extension Points
Extension points define the points in the Electron app's code where it is possible to provide extra functionality through a plugin. At these points in the code, an extension point can be triggered after which all extensions registered to it will be executed.

The expected result of this execution is execution point dependent, but should take one of the following forms:

##### Handover
* The plugin is expected to take over the control from the main app and render it's own output. It should be possible for multiple plugins to render their output. In this case the extension should consist of a callback that takes an input from the extension point and does not return anything.
* An example of this would be a media player. When called, it will render the media that it is passed on screen.

##### Parallel Execution
* The plugin is expected to return a value, which will be used by the main app to use as necessary. The type of the return value will be set by the extension point. This can be returned either directly as the value of the extension or as the result of a callback, possibly taking in an input from the extension point. In the case that multiple extensions are registered to this point, all values will be returned in an array.
* An example of this would be extending a menu. The extension point will expect each extension to return an object representing the menu entry. The array of objects will be added to the menu and rendered by the main app. 

##### Serial Execution
* A single value should be processed by multiple extensions sequentially using reduce. In this case the main app will sort the extensions by priority, call the 1st extension with the base value, call the next extension with the result of the 1st plugin as input, and so on. The output of the last extension will then be returned to the main app.
* An example of this would be processing the price of a purchase item. The 1st extension could convert the price from euros to cents. The second extension could add VAT.

A plugin can require the registry of extension points when an activation function is called. this allows it to register to the applicable extension points.

#### Example
```javascript
// Main app renderer.js
// Add extension points. These needs to be added before it can be used in an activation
pe.extensionManager.add( 'purchase_menu' )
pe.extensionManager.add( 'basket_item_getPrice' )

// Insert this in your code when you are ready to activate the plugins
pe.activation.trigger( 'init' )
```
```javascript
// plugin's index.js
// Triggered by the init activation
function init( extensionPoints ) {
  // Mock function for adding a menu item
  const toggleVatResponse = totalPrice => {
    if ( totalPrice > 0 ) return {
      label: 'Toggle VAT total',
      position: 20,
      action: () => { /* do something */ }
    }
  }

  // Register to purchase_menu extension point
  extensionPoints.purchase_menu.register( 'Toggle VAT', toggleVatResponse )

  // Mock function for adding VAT to price
  const addVat = price => price * 1.15

  // Register to basket_item_getPrice extension point
  extensionPoints.basket_item_getPrice.register( 'add VAT', addVat, 10 )
}
```
```javascript
// Somewhere in the main app code, e.g. basket.js

// ... Your business logic ...

// Call the extension point when needed. E.g,
let purchaseMenu = [
  { label: 'Check out', position: 1, action: /* Yet another callback */}
  { label: 'Empty', position: 2, action: /* You get the point */}
  // Etc.
}]

const extendMenu = extensionPoints.execute('purchase_menu', basket.totalPrice )
purchaseMenu = purchaseMenu.concat( extendMenu )

// ... Some more business logic ...
// Until a point is reached where the app can be extended.
const finalPrice = extensionPoints.executeSerial( 'basket_item_getPrice', basket.item[i].price )
```
The full API for extension points is available [here](renderer-API#extensionPoints)

## Additional features

### Using a mock package for your extensions
The astute reader might have wondered why the step of activating a plugin is necessary. After all, can't the extension points be added directly to the package.json, calling the callbacks in the way that activation callback are called now?

This would indeed be simpler but adding the activation step allows for a neat little feature. You can setup a mock package for your extension points and publish your type definitions to npm. This provides intellisense to your plugin developers and make it so much more appealing for them to create plugins.

You can enable a mock package simply by providing the mockName parameter when initialising Pluggable Electron in the renderer. then include a require statement requiring that same name in your plugins (or in your own modules where you want access to your extension points).

#### Example
```javascript
// Main app preload.js
const pe = require( "pluggable-electron" )

// Enable the mock package as my-cool-electron-app
pe.init( true, 'my-cool-electron-app' )
```
```javascript
// Main app renderer.js
// activate the plugins without passing the extension points as a parameter
pe.activation.trigger( 'init', false )
```
```javascript
// Plugin's index.js
const coolApp = require( "my-cool-electron-app" )

function init() {
  // Register to basket_item_getPrice extension point
  coolApp.extendSunglasses.register( 'myExtension', () => /* Do something */ )
}
```
