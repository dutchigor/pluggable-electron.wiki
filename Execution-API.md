# API definition for using Pluggable Electron in the renderer process

Managing the execution of Pluggable Electron activation and extension points is done in the renderer. The activation
manager needs to be [set up](#activationPoints.setup) before the other features can be used in the renderer.

The activation and execution managers can be imported in the renderer process by requiring pluggable electron. E.g.
`import { extensionPoints, activationPoints } from "pluggable-electron"`

To access the plugin manager from the renderer, the Plugin Manager must first be
[initialised](./Plugin-manager-API#init) in the main
process, and facade must be initialised in the renderer. If nodeIntegration is set to true, the facade can be imported
directly in the renderer, otherwise this needs to be imported in the preload script. Examples:
- in renderer: `const facade = require("pluggable-electron/facade")`
- in preload:
```
const { contextBridge } = require('electron')

const facade = require("pluggable-electron/facade")

contextBridge.exposeInMainWorld("plugins", facade)
```

All of the items described below can be accessed by importing Pluggable Electron in the renderer except for the Facade.
This requires a separate import as described above.

## Classes

<dl>
<dt><a href="#Activation">Activation</a></dt>
<dd><p>A representation of a plugin&#39;s registration to an activation point</p>
</dd>
<dt><a href="#ExtensionPoint">ExtensionPoint</a></dt>
<dd><p>Represents a point in the consumer&#39;s code that can be extended by a plugin.
The plugin can register a callback or object to the extension point.
When the extension point is triggered, the provided function will then be called or object will be returned.</p>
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
<dt><a href="#facade">facade</a> : <code>object</code></dt>
<dd><p>Helper functions to access the plugin management in the main process.
Note that the facade needs to be imported separately as &quot;pluggable-electron/facade&quot; as described above.
It is then available on the global window object as describe in the <a href="https://www.electronjs.org/docs/api/context-bridge">Electron documentation</a></p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#importer">importer</a> ⇒ <code>module</code></dt>
<dd><p>Used to import a plugin entry point.
Ensure your bundler does no try to resolve this import as the plugins are not known at build time.</p>
</dd>
<dt><a href="#Extension">Extension</a> : <code>Object</code></dt>
<dd><p>An extension registered to an extension point</p>
</dd>
<dt><a href="#plugin">plugin</a> : <code>Object</code></dt>
<dd><p>A representation of a plugin in the renderer.</p>
</dd>
</dl>

<a name="Activation"></a>

## Activation
A representation of a plugin's registration to an activation point

**Kind**: global class  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| importer | [<code>importer</code>](#importer) | Used to import the entry point. |


* [Activation](#Activation)
    * [.plugin](#Activation+plugin) : <code>string</code>
    * [.activationPoint](#Activation+activationPoint) : <code>string</code>
    * [.url](#Activation+url) : <code>string</code>
    * [.activated](#Activation+activated) : <code>boolean</code>
    * [.trigger(presetEPs)](#Activation+trigger) ⇒ <code>boolean</code>

<a name="Activation+plugin"></a>

### activation.plugin : <code>string</code>
Name of the registered plugin.

**Kind**: instance property of [<code>Activation</code>](#Activation)  
<a name="Activation+activationPoint"></a>

### activation.activationPoint : <code>string</code>
Name of the activation point that is registered to.

**Kind**: instance property of [<code>Activation</code>](#Activation)  
<a name="Activation+url"></a>

### activation.url : <code>string</code>
location of the file containing the activation function.

**Kind**: instance property of [<code>Activation</code>](#Activation)  
<a name="Activation+activated"></a>

### activation.activated : <code>boolean</code>
Whether the activation has been activated.

**Kind**: instance property of [<code>Activation</code>](#Activation)  
<a name="Activation+trigger"></a>

### activation.trigger(presetEPs) ⇒ <code>boolean</code>
Trigger the activation function in the plugin once,providing the list of extension points or an object with the extension point's register, execute and executeSerial functions.

**Kind**: instance method of [<code>Activation</code>](#Activation)  
**Returns**: <code>boolean</code> - Whether the activation has already been activated.  

| Param | Type | Description |
| --- | --- | --- |
| presetEPs | <code>boolean</code> \| <code>null</code> | Whether the Extension Points have been predefined (true),  can be created on the fly(false) or should not be provided through the input at all (null). |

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
| name | <code>string</code> | Name of the extension to remove. |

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

<a name="activationPoints"></a>

## activationPoints : <code>object</code>
This object contains a register of plugin registrations to an activation points, and the means to work with them.

**Kind**: global namespace  

* [activationPoints](#activationPoints) : <code>object</code>
    * [.setup(options)](#activationPoints.setup) ⇒ <code>void</code>
    * [.register(plugin)](#activationPoints.register) ⇒ <code>void</code>
    * [.trigger(activationPoint)](#activationPoints.trigger) ⇒ <code>Promise.&lt;Boolean&gt;</code>
    * [.remove(plugin)](#activationPoints.remove) ⇒ <code>void</code>
    * [.clear()](#activationPoints.clear) ⇒ <code>void</code>
    * [.get()](#activationPoints.get) ⇒ [<code>Array.&lt;Activation&gt;</code>](#Activation)

<a name="activationPoints.setup"></a>

### activationPoints.setup(options) ⇒ <code>void</code>
Set the renderer options for Pluggable Electron. Should be called before any other Pluggable Electron function in the renderer

**Kind**: static method of [<code>activationPoints</code>](#activationPoints)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| options | <code>Object</code> |  |  |
| options.importer | <code>activation~importer</code> |  | The callback function used to import the plugin entry points. |
| [options.presetEPs] | <code>Boolean</code> \| <code>null</code> | <code>false</code> | Whether the Extension Points have been predefined (true), can be created on the fly(false) or should not be provided through the input at all (null). |

<a name="activationPoints.register"></a>

### activationPoints.register(plugin) ⇒ <code>void</code>
Register a plugin with its activation points (as defined in its manifest).

**Kind**: static method of [<code>activationPoints</code>](#activationPoints)  

| Param | Type | Description |
| --- | --- | --- |
| plugin | [<code>plugin</code>](#plugin) | plugin object as provided by the main process. |

<a name="activationPoints.trigger"></a>

### activationPoints.trigger(activationPoint) ⇒ <code>Promise.&lt;Boolean&gt;</code>
Trigger all activations registered to the given activation point. See [Plugin](Plugin).This will call the function with the same name as the activation point on the path specified in the plugin.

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

### activationPoints.get() ⇒ [<code>Array.&lt;Activation&gt;</code>](#Activation)
Fetch all activations.

**Kind**: static method of [<code>activationPoints</code>](#activationPoints)  
**Returns**: [<code>Array.&lt;Activation&gt;</code>](#Activation) - Found extension points  
<a name="extensionPoints"></a>

## extensionPoints : <code>object</code>
This object contains a register of [extension points](#ExtensionPoint) and the means to work with them.

**Kind**: global namespace  

* [extensionPoints](#extensionPoints) : <code>object</code>
    * [.add(name)](#extensionPoints.add) ⇒ <code>void</code>
    * [.remove(name)](#extensionPoints.remove) ⇒ <code>void</code>
    * [.register(ep, extension, response, [priority])](#extensionPoints.register) ⇒ <code>void</code>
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

<a name="facade"></a>

## facade : <code>object</code>
Helper functions to access the plugin management in the main process.Note that the facade needs to be imported separately as "pluggable-electron/facade" as described above.It is then available on the global window object as describe in the [Electron documentation](https://www.electronjs.org/docs/api/context-bridge)

**Kind**: global namespace  

* [facade](#facade) : <code>object</code>
    * [.install(spec, [options], [activate])](#facade.install) ⇒ [<code>Promise.&lt;plugin&gt;</code>](#plugin)
    * [.uninstall(name)](#facade.uninstall) ⇒ <code>Promise.&lt;boolean&gt;</code>
    * [.getActive()](#facade.getActive) ⇒ <code>Promise.&lt;Array.&lt;plugin&gt;&gt;</code>
    * [.update(name)](#facade.update) ⇒ [<code>Promise.&lt;plugin&gt;</code>](#plugin)
    * [.toggleActive(plugin, active)](#facade.toggleActive) ⇒ [<code>Promise.&lt;plugin&gt;</code>](#plugin)

<a name="facade.install"></a>

### facade.install(spec, [options], [activate]) ⇒ [<code>Promise.&lt;plugin&gt;</code>](#plugin)
Install a new plugin.

**Kind**: static method of [<code>facade</code>](#facade)  
**Returns**: [<code>Promise.&lt;plugin&gt;</code>](#plugin) - plugin as defined by the main process. Has property cancelled set to true if installation was cancelled in the main process.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| spec | <code>string</code> |  | NPM package specifier of the plugin. Any form understood by NPM will work here.     See [npm-install](https://docs.npmjs.com/cli/v6/commands/npm-install). |
| [options] | <code>Object</code> |  | The options passed to [pacote](https://www.npmjs.com/package/pacote) to fetch the manifest, including version. |
| [activate] | <code>boolean</code> | <code>true</code> | Whether the plugin should be activated on install. |

<a name="facade.uninstall"></a>

### facade.uninstall(name) ⇒ <code>Promise.&lt;boolean&gt;</code>
Mark plugin for removal. It will then be removed the next time the plugin is initialised (as by setupPlugins in the main process).

**Kind**: static method of [<code>facade</code>](#facade)  
**Returns**: <code>Promise.&lt;boolean&gt;</code> - Whether marking the plugin was successful.  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the plugin to uninstall. |

<a name="facade.getActive"></a>

### facade.getActive() ⇒ <code>Promise.&lt;Array.&lt;plugin&gt;&gt;</code>
Fetch a list of all the active plugins.

**Kind**: static method of [<code>facade</code>](#facade)  
**Returns**: <code>Promise.&lt;Array.&lt;plugin&gt;&gt;</code> - List of plugins as defined by the main process.  
<a name="facade.update"></a>

### facade.update(name) ⇒ [<code>Promise.&lt;plugin&gt;</code>](#plugin)
Update a plugin to its latest version.

**Kind**: static method of [<code>facade</code>](#facade)  
**Returns**: [<code>Promise.&lt;plugin&gt;</code>](#plugin) - Updated plugin as defined by the main process.  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the plugin to update. |

<a name="facade.toggleActive"></a>

### facade.toggleActive(plugin, active) ⇒ [<code>Promise.&lt;plugin&gt;</code>](#plugin)
Toggle a plugin's active state. This determines if a plugin should be loaded in initialisation.

**Kind**: static method of [<code>facade</code>](#facade)  
**Returns**: [<code>Promise.&lt;plugin&gt;</code>](#plugin) - Updated plugin as defined by the main process.  

| Param | Type | Description |
| --- | --- | --- |
| plugin | <code>String</code> | Plugin to toggle. |
| active | <code>boolean</code> | Whether plugin should be activated (true) or deactivated (false). |

<a name="importer"></a>

## importer ⇒ <code>module</code>
Used to import a plugin entry point.Ensure your bundler does no try to resolve this import as the plugins are not known at build time.

**Kind**: global typedef  
**Returns**: <code>module</code> - The module containing the entry point function.  

| Param | Type | Description |
| --- | --- | --- |
| entryPoint | <code>string</code> | File to be imported. |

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

<a name="plugin"></a>

## plugin : <code>Object</code>
A representation of a plugin in the renderer.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the package. |
| url | <code>string</code> | The electron url where this plugin is located. |
| activationPoints | <code>Array.&lt;string&gt;</code> | List of activation points. |
| active | <code>boolean</code> | Whether this plugin should be activated when its activation points are triggered. |

