# API definition for using Pluggable Electron in the renderer process

Managing the execution of Pluggable Electron activation and extension points is done in the renderer. The activation
manager needs to be [set up](#setup) before the other features can be used in the renderer.

The activation and execution managers can be imported in the renderer process by requiring pluggable electron. E.g.
`import { extensionPoints, activationPoints } from "pluggable-electron"`

To access the plugin manager from the renderer, the Plugin Manager must first be
[initialised](./Plugin-manager-API#init) in the main
process, and facade must be initialised in the renderer. If nodeIntegration is set to true, the facade can be imported
directly in the renderer, otherwise this needs to be imported in the preload script. Examples:
```
const useFacade = require("pluggable-electron/facade")
useFacade()
```

All of the items described below can be accessed by importing Pluggable Electron in the renderer except for the Facade.
This requires a separate import as described above.

## Classes

<dl>
<dt><a href="#ExtensionPoint">ExtensionPoint</a></dt>
<dd><p>Represents a point in the consumer&#39;s code that can be extended by a plugin.
The plugin can register a callback or object to the extension point.
When the extension point is triggered, the provided function will then be called or object will be returned.</p>
</dd>
<dt><a href="#Plugin">Plugin</a></dt>
<dd><p>A slimmed down representation of a plugin for the renderer.</p>
</dd>
</dl>

## Objects

<dl>
<dt><a href="#activationPoints">activationPoints</a> : <code>object</code></dt>
<dd><p>This object contains a register of plugin registrations to an activation points, and the means to work with them.</p>
</dd>
<dt><a href="#extensionPoints">extensionPoints</a> : <code>object</code></dt>
<dd><p>This object contains a register of <a href="#ExtensionPoint">extension points</a> and the means to work with them.</p>
</dd>
<dt><a href="#plugins">plugins</a> : <code>object</code></dt>
<dd><p>Helper functions to access the plugin management in the main process.
Note that the facade needs to be imported separately as &quot;pluggable-electron/facade&quot; as described above.
It is then available on the global window object as describe in the <a href="https://www.electronjs.org/docs/api/context-bridge">Electron documentation</a></p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#setup">setup(options)</a> ⇒ <code>void</code></dt>
<dd><p>Set the renderer options for Pluggable Electron. Should be called before any other Pluggable Electron function in the renderer</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#Extension">Extension</a> : <code>Object</code></dt>
<dd><p>An extension registered to an extension point</p>
</dd>
<dt><a href="#installOptions">installOptions</a> : <code>Object.&lt;string, any&gt;</code></dt>
<dd><p>The <a href="https://www.npmjs.com/package/pacote">pacote options</a>
used to install the plugin.</p>
</dd>
<dt><a href="#importer">importer</a> ⇒ <code>module</code></dt>
<dd><p>Used to import a plugin entry point.
Ensure your bundler does no try to resolve this import as the plugins are not known at build time.</p>
</dd>
</dl>

<a name="ExtensionPoint"></a>

## ExtensionPoint
Represents a point in the consumer's code that can be extended by a plugin.The plugin can register a callback or object to the extension point.When the extension point is triggered, the provided function will then be called or object will be returned.

**Kind**: global class  

* [ExtensionPoint](#ExtensionPoint)
    * [.name](#ExtensionPoint+name) : <code>string</code>
    * [.register(name, response, [priority])](#ExtensionPoint+register) ⇒ <code>void</code>
    * [.unregister(name)](#ExtensionPoint+unregister) ⇒ <code>void</code>
    * [.clear()](#ExtensionPoint+clear) ⇒ <code>void</code>
    * [.get(name)](#ExtensionPoint+get) ⇒ <code>Object</code> \| <code>Callback</code> \| <code>undefined</code>
    * [.execute(input)](#ExtensionPoint+execute) ⇒ <code>Array</code>
    * [.executeSerial(input)](#ExtensionPoint+executeSerial) ⇒ <code>Promise.&lt;\*&gt;</code>
    * [.onRegister(name, callback)](#ExtensionPoint+onRegister)
    * [.offRegister(name)](#ExtensionPoint+offRegister)

<a name="ExtensionPoint+name"></a>

### extensionPoint.name : <code>string</code>
Name of the extension point

**Kind**: instance property of [<code>ExtensionPoint</code>](#ExtensionPoint)  
<a name="ExtensionPoint+register"></a>

### extensionPoint.register(name, response, [priority]) ⇒ <code>void</code>
Register new extension with this extension point.The registered response will be executed (if callback) or returned (if object) when the extension point is executed (see below).

**Kind**: instance method of [<code>ExtensionPoint</code>](#ExtensionPoint)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| name | <code>string</code> |  | Unique name for the extension. |
| response | <code>Object</code> \| <code>Callback</code> |  | Object to be returned or function to be called by the extension point. |
| [priority] | <code>number</code> | <code>0</code> | Order priority for execution used for executing in serial. |

<a name="ExtensionPoint+unregister"></a>

### extensionPoint.unregister(name) ⇒ <code>void</code>
Remove an extension from the registry. It will no longer be part of the extension point execution.

**Kind**: instance method of [<code>ExtensionPoint</code>](#ExtensionPoint)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>RegExp</code> | Matcher for the name of the extension to remove. |

<a name="ExtensionPoint+clear"></a>

### extensionPoint.clear() ⇒ <code>void</code>
Empty the registry of all extensions.

**Kind**: instance method of [<code>ExtensionPoint</code>](#ExtensionPoint)  
<a name="ExtensionPoint+get"></a>

### extensionPoint.get(name) ⇒ <code>Object</code> \| <code>Callback</code> \| <code>undefined</code>
Get a specific extension registered with the extension point

**Kind**: instance method of [<code>ExtensionPoint</code>](#ExtensionPoint)  
**Returns**: <code>Object</code> \| <code>Callback</code> \| <code>undefined</code> - The response of the extension. If this is a function the function is returned, not its response.  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the extension to return |

<a name="ExtensionPoint+execute"></a>

### extensionPoint.execute(input) ⇒ <code>Array</code>
Execute (if callback) and return or just return (if object) the response for each extension registered to this extension point.Any asynchronous responses will be executed in parallel and the returned array will contain a promise for each of these responses.

**Kind**: instance method of [<code>ExtensionPoint</code>](#ExtensionPoint)  
**Returns**: <code>Array</code> - List of responses from the extensions.  

| Param | Type | Description |
| --- | --- | --- |
| input | <code>\*</code> | Input to be provided as a parameter to each response if response is a callback. |

<a name="ExtensionPoint+executeSerial"></a>

### extensionPoint.executeSerial(input) ⇒ <code>Promise.&lt;\*&gt;</code>
Execute (if callback) and return the response, or push it to the array if the previous response is an arrayfor each extension registered to this extension point in serial,feeding the result from the last response as input to the next.

**Kind**: instance method of [<code>ExtensionPoint</code>](#ExtensionPoint)  
**Returns**: <code>Promise.&lt;\*&gt;</code> - Result of the last extension that was called  

| Param | Type | Description |
| --- | --- | --- |
| input | <code>\*</code> | Input to be provided as a parameter to the 1st callback |

<a name="ExtensionPoint+onRegister"></a>

### extensionPoint.onRegister(name, callback)
Register a callback to be executed if the list of extensions changes.

**Kind**: instance method of [<code>ExtensionPoint</code>](#ExtensionPoint)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the listener needed if it is to be removed. |
| callback | <code>function</code> | The callback function to trigger on a change. |

<a name="ExtensionPoint+offRegister"></a>

### extensionPoint.offRegister(name)
Unregister a callback from the extension list changes.

**Kind**: instance method of [<code>ExtensionPoint</code>](#ExtensionPoint)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | The name of the listener to remove. |

<a name="Plugin"></a>

## Plugin
A slimmed down representation of a plugin for the renderer.

**Kind**: global class  

* [Plugin](#Plugin)
    * [.name](#Plugin+name) : <code>string</code>
    * [.url](#Plugin+url) : <code>string</code>
    * [.activationPoints](#Plugin+activationPoints) : <code>Array.&lt;string&gt;</code>
    * [.active](#Plugin+active) : <code>boolean</code>
    * [.triggerExport(exp)](#Plugin+triggerExport)

<a name="Plugin+name"></a>

### plugin.name : <code>string</code>
Name of the package.

**Kind**: instance property of [<code>Plugin</code>](#Plugin)  
<a name="Plugin+url"></a>

### plugin.url : <code>string</code>
The electron url where this plugin is located.

**Kind**: instance property of [<code>Plugin</code>](#Plugin)  
<a name="Plugin+activationPoints"></a>

### plugin.activationPoints : <code>Array.&lt;string&gt;</code>
List of activation points.

**Kind**: instance property of [<code>Plugin</code>](#Plugin)  
<a name="Plugin+active"></a>

### plugin.active : <code>boolean</code>
Whether this plugin should be activated when its activation points are triggered.

**Kind**: instance property of [<code>Plugin</code>](#Plugin)  
<a name="Plugin+triggerExport"></a>

### plugin.triggerExport(exp)
Trigger an exported callback on the plugin's main file.

**Kind**: instance method of [<code>Plugin</code>](#Plugin)  

| Param | Type | Description |
| --- | --- | --- |
| exp | <code>string</code> | exported callback to trigger. |

<a name="activationPoints"></a>

## activationPoints : <code>object</code>
This object contains a register of plugin registrations to an activation points, and the means to work with them.

**Kind**: global namespace  

* [activationPoints](#activationPoints) : <code>object</code>
    * [.register(plugin)](#activationPoints.register) ⇒ <code>void</code>
    * [.trigger(activationPoint)](#activationPoints.trigger) ⇒ <code>Promise.&lt;Boolean&gt;</code>
    * [.remove(plugin)](#activationPoints.remove) ⇒ <code>void</code>
    * [.clear()](#activationPoints.clear) ⇒ <code>void</code>
    * [.get()](#activationPoints.get) ⇒ <code>Array.&lt;Activation&gt;</code>

<a name="activationPoints.register"></a>

### activationPoints.register(plugin) ⇒ <code>void</code>
Register a plugin with its activation points (as defined in its manifest).

**Kind**: static method of [<code>activationPoints</code>](#activationPoints)  

| Param | Type | Description |
| --- | --- | --- |
| plugin | [<code>Plugin</code>](#Plugin) | plugin object as provided by the main process. |

<a name="activationPoints.trigger"></a>

### activationPoints.trigger(activationPoint) ⇒ <code>Promise.&lt;Boolean&gt;</code>
Trigger all activations registered to the given activation point. See [Plugin](#Plugin).This will call the function with the same name as the activation point on the path specified in the plugin.

**Kind**: static method of [<code>activationPoints</code>](#activationPoints)  
**Returns**: <code>Promise.&lt;Boolean&gt;</code> - Resolves to true when the activations are complete.  

| Param | Type | Description |
| --- | --- | --- |
| activationPoint | <code>string</code> | Name of the activation to trigger |

<a name="activationPoints.remove"></a>

### activationPoints.remove(plugin) ⇒ <code>void</code>
Remove a plugin from the activations register.

**Kind**: static method of [<code>activationPoints</code>](#activationPoints)  

| Param | Type | Description |
| --- | --- | --- |
| plugin | <code>string</code> | Name of the plugin to remove. |

<a name="activationPoints.clear"></a>

### activationPoints.clear() ⇒ <code>void</code>
Remove all activations from the activation register.

**Kind**: static method of [<code>activationPoints</code>](#activationPoints)  
<a name="activationPoints.get"></a>

### activationPoints.get() ⇒ <code>Array.&lt;Activation&gt;</code>
Fetch all activations.

**Kind**: static method of [<code>activationPoints</code>](#activationPoints)  
**Returns**: <code>Array.&lt;Activation&gt;</code> - Found extension points  
<a name="extensionPoints"></a>

## extensionPoints : <code>object</code>
This object contains a register of [extension points](#ExtensionPoint) and the means to work with them.

**Kind**: global namespace  

* [extensionPoints](#extensionPoints) : <code>object</code>
    * [.add(name)](#extensionPoints.add) ⇒ <code>void</code>
    * [.remove(name)](#extensionPoints.remove) ⇒ <code>void</code>
    * [.register(ep, extension, response, [priority])](#extensionPoints.register) ⇒ <code>void</code>
    * [.unregisterAll(name)](#extensionPoints.unregisterAll)
    * [.get([ep])](#extensionPoints.get) ⇒ [<code>Object.&lt;ExtensionPoint&gt;</code>](#ExtensionPoint) \| [<code>ExtensionPoint</code>](#ExtensionPoint)
    * [.execute(name, [input])](#extensionPoints.execute) ⇒ <code>Array</code>
    * [.executeSerial(name, [input])](#extensionPoints.executeSerial) ⇒ <code>Promise.&lt;\*&gt;</code>

<a name="extensionPoints.add"></a>

### extensionPoints.add(name) ⇒ <code>void</code>
Create new extension point and add it to the registry.

**Kind**: static method of [<code>extensionPoints</code>](#extensionPoints)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the extension point. |

<a name="extensionPoints.remove"></a>

### extensionPoints.remove(name) ⇒ <code>void</code>
Remove an extension point from the registry.

**Kind**: static method of [<code>extensionPoints</code>](#extensionPoints)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the extension point |

<a name="extensionPoints.register"></a>

### extensionPoints.register(ep, extension, response, [priority]) ⇒ <code>void</code>
Create extension point if it does not exist and then register the given extension to it.

**Kind**: static method of [<code>extensionPoints</code>](#extensionPoints)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| ep | <code>string</code> |  | Name of the extension point. |
| extension | <code>string</code> |  | Unique name for the extension. |
| response | <code>Object</code> \| <code>Callback</code> |  | Object to be returned or function to be called by the extension point. |
| [priority] | <code>number</code> | <code>0</code> | Order priority for execution used for executing in serial. |

<a name="extensionPoints.unregisterAll"></a>

### extensionPoints.unregisterAll(name)
Remove extensions matching regular expression from all extension points.

**Kind**: static method of [<code>extensionPoints</code>](#extensionPoints)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>RegExp</code> | Matcher for the name of the extension to remove. |

<a name="extensionPoints.get"></a>

### extensionPoints.get([ep]) ⇒ [<code>Object.&lt;ExtensionPoint&gt;</code>](#ExtensionPoint) \| [<code>ExtensionPoint</code>](#ExtensionPoint)
Fetch extension point by name. or all extension points if no name is given.

**Kind**: static method of [<code>extensionPoints</code>](#extensionPoints)  
**Returns**: [<code>Object.&lt;ExtensionPoint&gt;</code>](#ExtensionPoint) \| [<code>ExtensionPoint</code>](#ExtensionPoint) - Found extension points  

| Param | Type | Description |
| --- | --- | --- |
| [ep] | <code>string</code> | Extension point to return |

<a name="extensionPoints.execute"></a>

### extensionPoints.execute(name, [input]) ⇒ <code>Array</code>
Call all the extensions registered to an extension point synchronously. See execute on [ExtensionPoint](#ExtensionPoint).Call this at the point in the base code where you want it to be extended.

**Kind**: static method of [<code>extensionPoints</code>](#extensionPoints)  
**Returns**: <code>Array</code> - Result of Promise.all or Promise.allSettled depending on exitOnError  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the extension point to call |
| [input] | <code>\*</code> | Parameter to provide to the extensions if they are a function |

<a name="extensionPoints.executeSerial"></a>

### extensionPoints.executeSerial(name, [input]) ⇒ <code>Promise.&lt;\*&gt;</code>
Calls all the extensions registered to the extension point in serial. See executeSerial on [ExtensionPoint](#ExtensionPoint)Call this at the point in the base code where you want it to be extended.

**Kind**: static method of [<code>extensionPoints</code>](#extensionPoints)  
**Returns**: <code>Promise.&lt;\*&gt;</code> - Result of the last extension that was called  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the extension point to call |
| [input] | <code>\*</code> | Parameter to provide to the extensions if they are a function |

<a name="plugins"></a>

## plugins : <code>object</code>
Helper functions to access the plugin management in the main process.Note that the facade needs to be imported separately as "pluggable-electron/facade" as described above.It is then available on the global window object as describe in the [Electron documentation](https://www.electronjs.org/docs/api/context-bridge)

**Kind**: global namespace  

* [plugins](#plugins) : <code>object</code>
    * [.install(plugins)](#plugins.install) ⇒ <code>Promise.&lt;(Array.&lt;Plugin&gt;\|false)&gt;</code>
    * [.uninstall(plugins, reload)](#plugins.uninstall) ⇒ <code>Promise.&lt;boolean&gt;</code>
    * [.getActive()](#plugins.getActive) ⇒ <code>Promise.&lt;Array.&lt;Plugin&gt;&gt;</code>
    * [.registerActive()](#plugins.registerActive) ⇒ <code>Promise.&lt;Array.&lt;Plugin&gt;&gt;</code>
    * [.update(plugins, reload)](#plugins.update) ⇒ <code>Promise.&lt;Array.&lt;Plugin&gt;&gt;</code>
    * [.updatesAvailable(plugin)](#plugins.updatesAvailable) ⇒ <code>Object.&lt;(string\|false)&gt;</code>
    * [.toggleActive(plugin, active)](#plugins.toggleActive) ⇒ [<code>Promise.&lt;Plugin&gt;</code>](#Plugin)

<a name="plugins.install"></a>

### plugins.install(plugins) ⇒ <code>Promise.&lt;(Array.&lt;Plugin&gt;\|false)&gt;</code>
Install a new plugin.

**Kind**: static method of [<code>plugins</code>](#plugins)  
**Returns**: <code>Promise.&lt;(Array.&lt;Plugin&gt;\|false)&gt;</code> - plugin as defined by the main process. Has property cancelled set to true if installation was cancelled in the main process.  

| Param | Type | Description |
| --- | --- | --- |
| plugins | <code>Array.&lt;(installOptions\|string)&gt;</code> | A list of NPM specifiers, or installation configuration objects. |

<a name="plugins.uninstall"></a>

### plugins.uninstall(plugins, reload) ⇒ <code>Promise.&lt;boolean&gt;</code>
Uninstall provided plugins

**Kind**: static method of [<code>plugins</code>](#plugins)  
**Returns**: <code>Promise.&lt;boolean&gt;</code> - Whether uninstalling the plugins was successful.  

| Param | Type | Description |
| --- | --- | --- |
| plugins | <code>Array.&lt;string&gt;</code> | List of names of plugins to uninstall. |
| reload | <code>boolean</code> | Whether to reload all renderers after updating the plugins. |

<a name="plugins.getActive"></a>

### plugins.getActive() ⇒ <code>Promise.&lt;Array.&lt;Plugin&gt;&gt;</code>
Fetch a list of all the active plugins.

**Kind**: static method of [<code>plugins</code>](#plugins)  
**Returns**: <code>Promise.&lt;Array.&lt;Plugin&gt;&gt;</code> - List of plugins as defined by the main process.  
<a name="plugins.registerActive"></a>

### plugins.registerActive() ⇒ <code>Promise.&lt;Array.&lt;Plugin&gt;&gt;</code>
Register all the active plugins.

**Kind**: static method of [<code>plugins</code>](#plugins)  
**Returns**: <code>Promise.&lt;Array.&lt;Plugin&gt;&gt;</code> - List of plugins as defined by the main process.  
<a name="plugins.update"></a>

### plugins.update(plugins, reload) ⇒ <code>Promise.&lt;Array.&lt;Plugin&gt;&gt;</code>
Update provided plugins to its latest version.

**Kind**: static method of [<code>plugins</code>](#plugins)  
**Returns**: <code>Promise.&lt;Array.&lt;Plugin&gt;&gt;</code> - Updated plugin as defined by the main process.  

| Param | Type | Description |
| --- | --- | --- |
| plugins | <code>Array.&lt;string&gt;</code> | List of plugins to update by name. |
| reload | <code>boolean</code> | Whether to reload all renderers after updating the plugins. |

<a name="plugins.updatesAvailable"></a>

### plugins.updatesAvailable(plugin) ⇒ <code>Object.&lt;(string\|false)&gt;</code>
Check if an update is available for provided plugins.

**Kind**: static method of [<code>plugins</code>](#plugins)  
**Returns**: <code>Object.&lt;(string\|false)&gt;</code> - Object with plugins as keys and new version if update is available or false as values.  

| Param | Type | Description |
| --- | --- | --- |
| plugin | <code>Array.&lt;string&gt;</code> | List of plugin names to check for available updates. |

<a name="plugins.toggleActive"></a>

### plugins.toggleActive(plugin, active) ⇒ [<code>Promise.&lt;Plugin&gt;</code>](#Plugin)
Toggle a plugin's active state. This determines if a plugin should be loaded in initialisation.

**Kind**: static method of [<code>plugins</code>](#plugins)  
**Returns**: [<code>Promise.&lt;Plugin&gt;</code>](#Plugin) - Updated plugin as defined by the main process.  

| Param | Type | Description |
| --- | --- | --- |
| plugin | <code>String</code> | Plugin to toggle. |
| active | <code>boolean</code> | Whether plugin should be activated (true) or deactivated (false). |

<a name="setup"></a>

## setup(options) ⇒ <code>void</code>
Set the renderer options for Pluggable Electron. Should be called before any other Pluggable Electron function in the renderer

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| options | <code>Object</code> |  |  |
| options.importer | [<code>importer</code>](#importer) |  | The callback function used to import the plugin entry points. |
| [options.presetEPs] | <code>Boolean</code> \| <code>null</code> | <code>false</code> | Whether the Extension Points have been predefined (true), can be created on the fly(false) or should not be provided through the input at all (null). |

<a name="Extension"></a>

## Extension : <code>Object</code>
An extension registered to an extension point

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Unique name for the extension. |
| response | <code>Object</code> \| <code>Callback</code> | Object to be returned or function to be called by the extension point. |
| [priority] | <code>number</code> | Order priority for execution used for executing in serial. |

<a name="installOptions"></a>

## installOptions : <code>Object.&lt;string, any&gt;</code>
The [pacote options](https://www.npmjs.com/package/pacote)used to install the plugin.

**Kind**: global typedef  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| specifier | <code>string</code> |  | the NPM specifier that identifies the package. |
| [activate] | <code>boolean</code> | <code>true</code> | Whether this plugin should be activated after installation. |

<a name="importer"></a>

## importer ⇒ <code>module</code>
Used to import a plugin entry point.Ensure your bundler does no try to resolve this import as the plugins are not known at build time.

**Kind**: global typedef  
**Returns**: <code>module</code> - The module containing the entry point function.  

| Param | Type | Description |
| --- | --- | --- |
| entryPoint | <code>string</code> | File to be imported. |

