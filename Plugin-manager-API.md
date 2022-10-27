# API definition for using Pluggable Electron in the main process

Managing the Pluggable Electron plugin registry and handling the plugin files is done using the plugin manager in the
main process. Files are stored and the registry is persisted in a plugin folder provided by the consumer.
[Initialise](#init) the plugin to load the registry from file with the init function.

The plugin manager can be imported in the main process by requiring pluggable electron. E.g. `const pe =
require("pluggable-electron")`

## Classes

<dl>
<dt><a href="#Plugin">Plugin</a></dt>
<dd><p>An NPM package that can be used as a Pluggable Electron plugin.
Used to hold all the information and functions necessary to handle the plugin lifecycle.</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#init">init(options)</a> ⇒ <code><a href="#pluginManager">pluginManager</a></code> | <code>Object</code></dt>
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
<dt><a href="#confirmInstall">confirmInstall</a> ⇒ <code>Promise.&lt;boolean&gt;</code></dt>
<dd><p>This function is executed when plugins are installed to verify that the user indeed wants to install the plugin.</p>
</dd>
<dt><a href="#installOptions">installOptions</a> : <code>Object.&lt;string, any&gt;</code></dt>
<dd><p>The <a href="https://www.npmjs.com/package/pacote">pacote</a>
options used to install the plugin with some extra options.</p>
</dd>
<dt><a href="#pluginManager">pluginManager</a> : <code>Object</code></dt>
<dd><p>Provides access to the plugins stored by Pluggable Electron</p>
</dd>
</dl>

<a name="Plugin"></a>

## Plugin
An NPM package that can be used as a Pluggable Electron plugin.Used to hold all the information and functions necessary to handle the plugin lifecycle.

**Kind**: global class  

* [Plugin](#Plugin)
    * [new Plugin([origin], [options])](#new_Plugin_new)
    * [.specifier](#Plugin+specifier) : <code>string</code>
    * [.active](#Plugin+active) : <code>boolean</code>
    * [.subscribe(name, cb)](#Plugin+subscribe)
    * [.unsubscribe(name)](#Plugin+unsubscribe)
    * [.update(version)](#Plugin+update) ⇒ <code>boolean</code>
    * [.isUpdateAvailable()](#Plugin+isUpdateAvailable) ⇒
    * [.uninstall()](#Plugin+uninstall) ⇒ <code>Promise</code>
    * [.setActive(active)](#Plugin+setActive) ⇒ [<code>Plugin</code>](#Plugin)

<a name="new_Plugin_new"></a>

### new Plugin([origin], [options])
Set installOptions with defaults for options that have not been provided.


| Param | Type | Description |
| --- | --- | --- |
| [origin] | <code>string</code> | Original specification provided to fetch the package. |
| [options] | <code>Object</code> | Options provided to pacote when fetching the manifest. |

<a name="Plugin+specifier"></a>

### plugin.specifier : <code>string</code>
Package name with version number.

**Kind**: instance property of [<code>Plugin</code>](#Plugin)  
<a name="Plugin+active"></a>

### plugin.active : <code>boolean</code>
Whether the plugin should be registered with its activation points.

**Kind**: instance property of [<code>Plugin</code>](#Plugin)  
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

### plugin.update(version) ⇒ <code>boolean</code>
Check for updates and install if available.

**Kind**: instance method of [<code>Plugin</code>](#Plugin)  
**Returns**: <code>boolean</code> - Whether an update was performed.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| version | <code>string</code> | <code>false</code> | The version to update to. |

<a name="Plugin+isUpdateAvailable"></a>

### plugin.isUpdateAvailable() ⇒
Check if a new version of the plugin is available at the origin.

**Kind**: instance method of [<code>Plugin</code>](#Plugin)  
**Returns**: the latest available version if a new version is available or false if not.  
<a name="Plugin+uninstall"></a>

### plugin.uninstall() ⇒ <code>Promise</code>
Remove plugin and refresh renderers.

**Kind**: instance method of [<code>Plugin</code>](#Plugin)  
<a name="Plugin+setActive"></a>

### plugin.setActive(active) ⇒ [<code>Plugin</code>](#Plugin)
Set a plugin's active state. This determines if a plugin should be loaded on initialisation.

**Kind**: instance method of [<code>Plugin</code>](#Plugin)  
**Returns**: [<code>Plugin</code>](#Plugin) - This plugin  

| Param | Type | Description |
| --- | --- | --- |
| active | <code>boolean</code> | State to set _active to |

<a name="init"></a>

## init(options) ⇒ [<code>pluginManager</code>](#pluginManager) \| <code>Object</code>
Sets up the required communication between the main and renderer processes.Additionally sets the plugins up using [usePlugins](#usePlugins) if a pluginsPath is provided.

**Kind**: global function  
**Returns**: [<code>pluginManager</code>](#pluginManager) \| <code>Object</code> - A set of functions used to manage the plugin lifecycle if usePlugins is provided.  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| options | <code>Object</code> |  | configuration for setting up the renderer facade. |
| [options.confirmInstall] | [<code>confirmInstall</code>](#confirmInstall) |  | Function to validate that a plugin should be installed. |
| [options.useFacade] | <code>Boolean</code> | <code>true</code> | Whether to make a facade to the plugins available in the renderer. |
| [options.pluginsPath] | <code>string</code> |  | Optional path to the plugins folder. |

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
<a name="confirmInstall"></a>

## confirmInstall ⇒ <code>Promise.&lt;boolean&gt;</code>
This function is executed when plugins are installed to verify that the user indeed wants to install the plugin.

**Kind**: global typedef  
**Returns**: <code>Promise.&lt;boolean&gt;</code> - Whether to proceed with the plugin installation  

| Param | Type | Description |
| --- | --- | --- |
| plg | <code>Array.&lt;string&gt;</code> | The specifiers used to locate the packages (from NPM or local file) |

<a name="installOptions"></a>

## installOptions : <code>Object.&lt;string, any&gt;</code>
The [pacote](https://www.npmjs.com/package/pacote)options used to install the plugin with some extra options.

**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| specifier | <code>string</code> | the NPM specifier that identifies the package. |
| [activate] | <code>boolean</code> | Whether this plugin should be activated after installation. Defaults to true. |

<a name="pluginManager"></a>

## pluginManager : <code>Object</code>
Provides access to the plugins stored by Pluggable Electron

**Kind**: global typedef  
**Properties**

| Name | Type |
| --- | --- |
| getPlugin | <code>getPlugin</code> | 
| getAllPlugins | <code>getAllPlugins</code> | 
| getActivePlugins | <code>getActivePlugins</code> | 
| installPlugins | <code>installPlugins</code> | 
| removePlugin | <code>removePlugin</code> | 


* [pluginManager](#pluginManager) : <code>Object</code>
    * [.getPlugin(name)](#pluginManager.getPlugin) ⇒ [<code>Plugin</code>](#Plugin)
    * [.getAllPlugins()](#pluginManager.getAllPlugins) ⇒ [<code>Array.&lt;Plugin&gt;</code>](#Plugin)
    * [.getActivePlugins()](#pluginManager.getActivePlugins) ⇒ [<code>Array.&lt;Plugin&gt;</code>](#Plugin)
    * [.removePlugin(name, persist)](#pluginManager.removePlugin) ⇒ <code>boolean</code>
    * [.installPlugins(plugins, [store])](#pluginManager.installPlugins) ⇒ <code>Promise.&lt;Array.&lt;Plugin&gt;&gt;</code>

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
<a name="pluginManager.removePlugin"></a>

### pluginManager.removePlugin(name, persist) ⇒ <code>boolean</code>
Remove plugin from store and maybe save stored plugins to file

**Kind**: static method of [<code>pluginManager</code>](#pluginManager)  
**Returns**: <code>boolean</code> - Whether the delete was successful  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the plugin to remove |
| persist | <code>boolean</code> | Whether to save the changes to plugins to file |

<a name="pluginManager.installPlugins"></a>

### pluginManager.installPlugins(plugins, [store]) ⇒ <code>Promise.&lt;Array.&lt;Plugin&gt;&gt;</code>
Create and install a new plugin for the given specifier.

**Kind**: static method of [<code>pluginManager</code>](#pluginManager)  
**Returns**: <code>Promise.&lt;Array.&lt;Plugin&gt;&gt;</code> - New plugin  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| plugins | <code>Array.&lt;(installOptions\|string)&gt;</code> |  | A list of NPM specifiers, or installation configuration objects. |
| [store] | <code>boolean</code> | <code>true</code> | Whether to store the installed plugins in the store |

