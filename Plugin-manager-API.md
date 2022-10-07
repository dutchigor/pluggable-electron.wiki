# API definition for using Pluggable Electron in the main process

Managing the Pluggable Electron plugin registry and handling the plugin files is done using the plugin manager in the
main process. Files are stored and the registry is persisted in a plugin folder provided by the consumer.
[Initialise](#init) the plugin to load the registry from file with the init function.

The plugin manager can be imported in the main process by requiring pluggable electron. E.g. `const pe =
require("pluggable-electron")`

## Classes

<dl>
<dt><a href="#Plugin">Plugin</a> ⇐ <code><a href="#new_Package_new">Package</a></code></dt>
<dd><p>An NPM package that can be used as a Pluggable Electron plugin.
Used to hold all the information and functions necessary to handle the plugin lifecycle.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#init">init(facade, [pluginsPath])</a> ⇒ <code><a href="#pluginManager">pluginManager</a></code> | <code>Object</code></dt>
<dd><p>Sets up the required communication between the main and renderer processes.
Additionally sets the plugins up using <a href="#usePlugins">usePlugins</a> if a pluginsPath is provided.</p>
</dd>
<dt><a href="#usePlugins">usePlugins(pluginsPath)</a> ⇒ <code><a href="#pluginManager">pluginManager</a></code></dt>
<dd><p>Set Pluggable Electron up to run from the pluginPath folder if it is provided and
load plugins persisted in that folder.</p>
</dd>
<dt><a href="#getStore">getStore()</a> ⇒ <code><a href="#pluginManager">pluginManager</a></code></dt>
<dd><p>Returns the publicly available store functions.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#pluginManager">pluginManager</a></dt>
<dd><p>Provides access to the plugins stored by Pluggable Electron</p>
</dd>
</dl>

<a name="Plugin"></a>

## Plugin ⇐ [<code>Package</code>](#new_Package_new)
An NPM package that can be used as a Pluggable Electron plugin.Used to hold all the information and functions necessary to handle the plugin lifecycle.

**Kind**: global class  
**Extends**: [<code>Package</code>](#new_Package_new)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| origin | <code>string</code> | Original specification provided to fetch the package. |
| installOptions | <code>Object</code> | Options provided to pacote when fetching the manifest. |
| name | <code>name</code> | The name of the plugin as defined in the manifest. |
| url | <code>string</code> | Electron URL where the package can be accessed. |
| version | <code>string</code> | Version of the package as defined in the manifest. |
| activationPoints | <code>Array.&lt;string&gt;</code> | List of [activation points](./Execution-API#activationPoints). |
| main | <code>string</code> | The entry point as defined in the main entry of the manifest. |


* [Plugin](#Plugin) ⇐ [<code>Package</code>](#new_Package_new)
    * [.subscribe(name, cb)](#Plugin+subscribe)
    * [.unsubscribe(name)](#Plugin+unsubscribe)
    * [.update()](#Plugin+update) ⇒ [<code>Plugin</code>](#Plugin)
    * [.uninstall()](#Plugin+uninstall) ⇒ [<code>Plugin</code>](#Plugin)
    * [.setActive(active)](#Plugin+setActive) ⇒ [<code>Plugin</code>](#Plugin)

<a name="Plugin+subscribe"></a>

### plugin.subscribe(name, cb)
Subscribe to updates of this plugin

**Kind**: instance method of [<code>Plugin</code>](#Plugin)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | name of the callback to register |
| cb | <code>callback</code> | The function to execute on update |

<a name="Plugin+unsubscribe"></a>

### plugin.unsubscribe(name)
Remove subscription

**Kind**: instance method of [<code>Plugin</code>](#Plugin)  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | name of the callback to remove |

<a name="Plugin+update"></a>

### plugin.update() ⇒ [<code>Plugin</code>](#Plugin)
Check for updates and install if available.

**Kind**: instance method of [<code>Plugin</code>](#Plugin)  
**Returns**: [<code>Plugin</code>](#Plugin) - This plugin  
<a name="Plugin+uninstall"></a>

### plugin.uninstall() ⇒ [<code>Plugin</code>](#Plugin)
Mark plugin for removal. It will then be removed the next time the plugin is initialised (as by initPlugin in the main process).

**Kind**: instance method of [<code>Plugin</code>](#Plugin)  
**Returns**: [<code>Plugin</code>](#Plugin) - This plugin  
<a name="Plugin+setActive"></a>

### plugin.setActive(active) ⇒ [<code>Plugin</code>](#Plugin)
Set a plugin's active state. This determines if a plugin should be loaded on initialisation.

**Kind**: instance method of [<code>Plugin</code>](#Plugin)  
**Returns**: [<code>Plugin</code>](#Plugin) - This plugin  

| Param | Type | Description |
| --- | --- | --- |
| active | <code>boolean</code> | State to set _active to |

<a name="init"></a>

## init(facade, [pluginsPath]) ⇒ [<code>pluginManager</code>](#pluginManager) \| <code>Object</code>
Sets up the required communication between the main and renderer processes.Additionally sets the plugins up using [usePlugins](#usePlugins) if a pluginsPath is provided.

**Kind**: global function  
**Returns**: [<code>pluginManager</code>](#pluginManager) \| <code>Object</code> - A set of functions used to manage the plugin lifecycle if usePlugins is provided.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| facade | <code>Object</code> |  | configuration for setting up the renderer facade. |
| facade.confirmInstall | <code>confirmInstall</code> |  | Function to validate that a plugin should be installed. |
| [facade.use] | <code>Boolean</code> | <code>true</code> | Whether to make a facade to the plugins available in the renderer. |
| [pluginsPath] | <code>string</code> |  | Optional path to the plugins folder. |

<a name="usePlugins"></a>

## usePlugins(pluginsPath) ⇒ [<code>pluginManager</code>](#pluginManager)
Set Pluggable Electron up to run from the pluginPath folder if it is provided andload plugins persisted in that folder.

**Kind**: global function  
**Returns**: [<code>pluginManager</code>](#pluginManager) - A set of functions used to manage the plugin lifecycle.  

| Param | Type | Description |
| --- | --- | --- |
| pluginsPath | <code>string</code> | Path to the plugins folder. Required if not yet set up. |

<a name="getStore"></a>

## getStore() ⇒ [<code>pluginManager</code>](#pluginManager)
Returns the publicly available store functions.

**Kind**: global function  
**Returns**: [<code>pluginManager</code>](#pluginManager) - A set of functions used to manage the plugin lifecycle.  
<a name="pluginManager"></a>

## pluginManager
Provides access to the plugins stored by Pluggable Electron

**Kind**: global typedef  

* [pluginManager](#pluginManager)
    * [.getPlugin(name)](#pluginManager.getPlugin) ⇒ [<code>Plugin</code>](#Plugin)
    * [.getAllPlugins()](#pluginManager.getAllPlugins) ⇒ [<code>Array.&lt;Plugin&gt;</code>](#Plugin)
    * [.getActivePlugins()](#pluginManager.getActivePlugins) ⇒ [<code>Array.&lt;Plugin&gt;</code>](#Plugin)
    * [.installPlugin(spec, [options], [store])](#pluginManager.installPlugin) ⇒ [<code>Promise.&lt;Plugin&gt;</code>](#Plugin)

<a name="pluginManager.getPlugin"></a>

### pluginManager.getPlugin(name) ⇒ [<code>Plugin</code>](#Plugin)
Get a plugin from the stored plugins.

**Kind**: static method of [<code>pluginManager</code>](#pluginManager)  
**Returns**: [<code>Plugin</code>](#Plugin) - Retrieved plugin  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the plugin to retrieve |

<a name="pluginManager.getAllPlugins"></a>

### pluginManager.getAllPlugins() ⇒ [<code>Array.&lt;Plugin&gt;</code>](#Plugin)
Get list of all plugin objects.

**Kind**: static method of [<code>pluginManager</code>](#pluginManager)  
**Returns**: [<code>Array.&lt;Plugin&gt;</code>](#Plugin) - All plugin objects  
<a name="pluginManager.getActivePlugins"></a>

### pluginManager.getActivePlugins() ⇒ [<code>Array.&lt;Plugin&gt;</code>](#Plugin)
Get list of active plugin objects.

**Kind**: static method of [<code>pluginManager</code>](#pluginManager)  
**Returns**: [<code>Array.&lt;Plugin&gt;</code>](#Plugin) - Active plugin objects  
<a name="pluginManager.installPlugin"></a>

### pluginManager.installPlugin(spec, [options], [store]) ⇒ [<code>Promise.&lt;Plugin&gt;</code>](#Plugin)
Create and install a new plugin for the given specifier.

**Kind**: static method of [<code>pluginManager</code>](#pluginManager)  
**Returns**: [<code>Promise.&lt;Plugin&gt;</code>](#Plugin) - New plugin  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| spec | <code>String</code> |  | The specifier used to locate the package (from NPM or local file) |
| [options] | <code>Object</code> |  | Optional options passed to [pacote](https://www.npmjs.com/package/pacote) to fetch the manifest |
| [store] | <code>boolean</code> | <code>true</code> | Whether to store the installed plugin in the store |

