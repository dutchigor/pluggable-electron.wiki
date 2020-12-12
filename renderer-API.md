# API definition for using Pluggable Electron in the renderer process

Managing the Pluggable Electron activation and extension points is done in the renderer. Additionally, helper functions are provided to manage access the plugin management from the renderer. 

## Classes

<dl>
<dt><a href="#Plugin">Plugin</a></dt>
<dd><p>A representation of a plugin in the renderer. A plugin instance is used to register it with its activation points.</p>
</dd>
<dt><a href="#ExtensionPoint">ExtensionPoint</a></dt>
<dd><p>Represents a point in the consumer&#39;s code that can be extended by a plugin.
An object containing all extension points should be required by a plugin when the activation function is triggered.
The plugin can use this to register a callback or object to the extension point.
When the extension point is triggered, the provided function will then be called or object will be returned.</p>
</dd>
</dl>

## Objects

<dl>
<dt><a href="#plugins">plugins</a> : <code>object</code></dt>
<dd><p>Helper functions to access the plugin management in the main process.</p>
</dd>
<dt><a href="#activation">activation</a> : <code>object</code></dt>
<dd><p>This object contains a register of activations and the means to work with it</p>
</dd>
<dt><a href="#extensionPoints">extensionPoints</a> : <code>object</code></dt>
<dd><p>This object contains a register of extension points and the means to work with it</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#init">init([usePluginFacade], [mockName])</a> ⇒ <code>void</code></dt>
<dd><p>Initialise the extension point registry mocking and/or enable the plugins object,
providing access to the main process plugin functions.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#Extension">Extension</a> : <code>Object</code></dt>
<dd><p>Reference to a function or object that can be called by an extension point</p>
</dd>
</dl>

<a name="Plugin"></a>

## Plugin
A representation of a plugin in the renderer. A plugin instance is used to register it with its activation points.

**Kind**: global class  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the package |
| path | <code>string</code> | The folder where this plugin is located |
| activationPoints | <code>Array.&lt;string&gt;</code> | List of activation points |
| active | <code>boolean</code> | Whether this plugin should be activated when its activation points are triggered |


* [Plugin](#Plugin)
    * [new Plugin(pluginImport)](#new_Plugin_new)
    * [.register()](#Plugin+register) ⇒ <code>void</code>

<a name="new_Plugin_new"></a>

### new Plugin(pluginImport)
Create new instance of Plugin


| Param | Type | Description |
| --- | --- | --- |
| pluginImport | <code>Object</code> | The plugin details as provided by the main process. |

<a name="Plugin+register"></a>

### plugin.register() ⇒ <code>void</code>
Register this plugin with its activation points and set it to active.This ensures that when this activation point is triggered, the relevant activation function will be called on this plugin.

**Kind**: instance method of [<code>Plugin</code>](#Plugin)  
<a name="ExtensionPoint"></a>

## ExtensionPoint
Represents a point in the consumer's code that can be extended by a plugin.An object containing all extension points should be required by a plugin when the activation function is triggered.The plugin can use this to register a callback or object to the extension point.When the extension point is triggered, the provided function will then be called or object will be returned.

**Kind**: global class  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the extension point |


* [ExtensionPoint](#ExtensionPoint)
    * [.register(name, response, priority)](#ExtensionPoint+register) ⇒ <code>void</code>
    * [.execute(input, exitOnError)](#ExtensionPoint+execute) ⇒ <code>Promise.&lt;Array&gt;</code>
    * [.executeSerial(input)](#ExtensionPoint+executeSerial) ⇒ <code>Promise.&lt;\*&gt;</code>

<a name="ExtensionPoint+register"></a>

### extensionPoint.register(name, response, priority) ⇒ <code>void</code>
Register new extension with this extension point.The registered response will be executed (for callback) or returned (for object) when the extension point is executed (see below).

**Kind**: instance method of [<code>ExtensionPoint</code>](#ExtensionPoint)  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| name | <code>string</code> |  | See [Extension](#Extension) |
| response | <code>Object</code> \| <code>Callback</code> |  | See [Extension](#Extension) |
| priority | <code>number</code> | <code>0</code> | See [Extension](#Extension) |

<a name="ExtensionPoint+execute"></a>

### extensionPoint.execute(input, exitOnError) ⇒ <code>Promise.&lt;Array&gt;</code>
Execute (if callback) or return (if object) the response for each extension registered to this extension point.

**Kind**: instance method of [<code>ExtensionPoint</code>](#ExtensionPoint)  
**Returns**: <code>Promise.&lt;Array&gt;</code> - Result of Promise.all or Promise.allSettled depending on exitOnError  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| input | <code>\*</code> |  | Input to be provided as a parameter to each callback |
| exitOnError | <code>boolean</code> | <code>true</code> | Whether to move to the next extension or stop if an error is encountered |

<a name="ExtensionPoint+executeSerial"></a>

### extensionPoint.executeSerial(input) ⇒ <code>Promise.&lt;\*&gt;</code>
Execute (if callback) or return (if object) the response for each extension registered to this extension point in serial,feeding the result from the last response as input to the next.

**Kind**: instance method of [<code>ExtensionPoint</code>](#ExtensionPoint)  
**Returns**: <code>Promise.&lt;\*&gt;</code> - Result of the last extension that was called  

| Param | Type | Description |
| --- | --- | --- |
| input | <code>\*</code> | Input to be provided as a parameter to the 1st callback |

<a name="plugins"></a>

## plugins : <code>object</code>
Helper functions to access the plugin management in the main process.

**Kind**: global namespace  

* [plugins](#plugins) : <code>object</code>
    * [.install(spec, [options], [activate])](#plugins.install) ⇒ [<code>Plugin</code>](#Plugin)
    * [.uninstall(name)](#plugins.uninstall) ⇒ <code>boolean</code>
    * [.getActive()](#plugins.getActive) ⇒ <code>Promise.&lt;Array.&lt;Plugin&gt;&gt;</code>
    * [.update(name)](#plugins.update) ⇒ [<code>Promise.&lt;Plugin&gt;</code>](#Plugin)
    * [.toggleActive(plugin, active)](#plugins.toggleActive) ⇒ [<code>Plugin</code>](#Plugin)

<a name="plugins.install"></a>

### plugins.install(spec, [options], [activate]) ⇒ [<code>Plugin</code>](#Plugin)
Install a new plugin.

**Kind**: static method of [<code>plugins</code>](#plugins)  
**Returns**: [<code>Plugin</code>](#Plugin) - New plugin  

| Param | Type | Description |
| --- | --- | --- |
| spec | <code>string</code> | NPM package specifier of the plugin. Any form understood by NPM will work here.     See [npm-install](https://docs.npmjs.com/cli/v6/commands/npm-install). |
| [options] | <code>Object</code> | The options passed to pacote to fetch the manifest, including version. |
| [activate] | <code>boolean</code> | Whether the plugin should be activated on install |

<a name="plugins.uninstall"></a>

### plugins.uninstall(name) ⇒ <code>boolean</code>
Mark plugin for removal. It will then be removed the next time the plugin is intialised (as by initPlugin in the main process).

**Kind**: static method of [<code>plugins</code>](#plugins)  
**Returns**: <code>boolean</code> - Whether marking the plugin was successful  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the plugin to uninstall. |

<a name="plugins.getActive"></a>

### plugins.getActive() ⇒ <code>Promise.&lt;Array.&lt;Plugin&gt;&gt;</code>
Fetch a list of all the active plugins.

**Kind**: static method of [<code>plugins</code>](#plugins)  
**Returns**: <code>Promise.&lt;Array.&lt;Plugin&gt;&gt;</code> - List of plugin instances  
<a name="plugins.update"></a>

### plugins.update(name) ⇒ [<code>Promise.&lt;Plugin&gt;</code>](#Plugin)
Update a plugin to its latest version

**Kind**: static method of [<code>plugins</code>](#plugins)  
**Returns**: [<code>Promise.&lt;Plugin&gt;</code>](#Plugin) - Updated plugin  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the plugin to update |

<a name="plugins.toggleActive"></a>

### plugins.toggleActive(plugin, active) ⇒ [<code>Plugin</code>](#Plugin)
Toggle a plugin's active state. This determines if a plugin should be loaded in initialisation.

**Kind**: static method of [<code>plugins</code>](#plugins)  
**Returns**: [<code>Plugin</code>](#Plugin) - Plugin with updated activation state  

| Param | Type | Description |
| --- | --- | --- |
| plugin | [<code>Plugin</code>](#Plugin) | Plugin to toggle |
| active | <code>boolean</code> | Whether plugin should be activated (true) or deactivated (false) |

<a name="activation"></a>

## activation : <code>object</code>
This object contains a register of activations and the means to work with it

**Kind**: global namespace  
<a name="activation.trigger"></a>

### activation.trigger(activationPoint, passEps) ⇒ <code>void</code>
Trigger all activations registered to the given activation point. See [Plugin](#Plugin).This will call the function with the same name as the activation point on the path specified in the plugin.

**Kind**: static method of [<code>activation</code>](#activation)  

| Param | Type | Description |
| --- | --- | --- |
| activationPoint | <code>string</code> | Name of the activation to trigger |
| passEps | <code>boolean</code> | Whether to include the extension points as a parameter in the trigger |

<a name="extensionPoints"></a>

## extensionPoints : <code>object</code>
This object contains a register of extension points and the means to work with it

**Kind**: global namespace  

* [extensionPoints](#extensionPoints) : <code>object</code>
    * [.add(name)](#extensionPoints.add) ⇒ <code>void</code>
    * [.get(eps)](#extensionPoints.get) ⇒ [<code>Array.&lt;ExtensionPoint&gt;</code>](#ExtensionPoint)
    * [.execute(name, input, exitOnError)](#extensionPoints.execute) ⇒ <code>Promise.&lt;Array&gt;</code>
    * [.executeSerial(name, input)](#extensionPoints.executeSerial) ⇒ <code>Promise.&lt;\*&gt;</code>

<a name="extensionPoints.add"></a>

### extensionPoints.add(name) ⇒ <code>void</code>
Create new extension point and add it to the registry.

**Kind**: static method of [<code>extensionPoints</code>](#extensionPoints)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the extension point |

<a name="extensionPoints.get"></a>

### extensionPoints.get(eps) ⇒ [<code>Array.&lt;ExtensionPoint&gt;</code>](#ExtensionPoint)
Fetch extension points by name, or all if no names are provided.

**Kind**: static method of [<code>extensionPoints</code>](#extensionPoints)  
**Returns**: [<code>Array.&lt;ExtensionPoint&gt;</code>](#ExtensionPoint) - Found extension points  

| Param | Type | Description |
| --- | --- | --- |
| eps | <code>Array.&lt;string&gt;</code> | List of names of extension points to fetch |

<a name="extensionPoints.execute"></a>

### extensionPoints.execute(name, input, exitOnError) ⇒ <code>Promise.&lt;Array&gt;</code>
Call all the extensions registered to the extension point in parallel. See execute on [ExtensionPoint](#ExtensionPoint).Call this at the point in the base code where you want it to be extended.

**Kind**: static method of [<code>extensionPoints</code>](#extensionPoints)  
**Returns**: <code>Promise.&lt;Array&gt;</code> - Result of Promise.all or Promise.allSettled depending on exitOnError  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the extension point to call |
| input | <code>\*</code> | Parameter to provide to the extensions if they are a function |
| exitOnError | <code>boolean</code> | Whether to move to the next extension or stop if an error is encountered |

<a name="extensionPoints.executeSerial"></a>

### extensionPoints.executeSerial(name, input) ⇒ <code>Promise.&lt;\*&gt;</code>
Calls all the extensions registered to the extension point in serial. See executeSerial on [ExtensionPoint](#ExtensionPoint)Call this at the point in the base code where you want it to be extended.

**Kind**: static method of [<code>extensionPoints</code>](#extensionPoints)  
**Returns**: <code>Promise.&lt;\*&gt;</code> - Result of the last extension that was called  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the extension point to call |
| input | <code>\*</code> | Parameter to provide to the extensions if they are a function |

<a name="init"></a>

## init([usePluginFacade], [mockName]) ⇒ <code>void</code>
Initialise the extension point registry mocking and/or enable the plugins object,providing access to the main process plugin functions.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [usePluginFacade] | <code>boolean</code> | <code>true</code> | Whether to enable to plugins object |
| [mockName] | <code>string</code> |  | Name of the module to mock the registry of extension point to |

<a name="Extension"></a>

## Extension : <code>Object</code>
Reference to a function or object that can be called by an extension point

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the extension |
| response | <code>Object</code> \| <code>Callback</code> | Object to be returned or function to be called by the extension point |
| [priority] | <code>number</code> | Order priority for execution used for executing in serial |

