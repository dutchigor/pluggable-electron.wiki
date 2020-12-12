# API definition for using Pluggable Electron in the main process

Managing the Pluggable Electron plugin registry and handling the plugin files is done in the main process. Files are stored and the registry is persisted in a plugin folder provided by the consumer. Initialise the plugin to load the registry from file with the initPlugins function. To access the plugins from the renderer, run the useRenderer function.

## Classes

<dl>
<dt><a href="#Plugin">Plugin</a> ⇐ <code><a href="#new_Package_new">Package</a></code></dt>
<dd><p>An NPM package that can be used as a Pluggable Electron plugin</p>
</dd>
</dl>

## Objects

<dl>
<dt><a href="#register">register</a> : <code>object</code></dt>
<dd><p>Provides access to the plugins stored by Pluggable Electron</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#init">init([useRendererFacade], [pluginsPath])</a> ⇒ <code>Promise.&lt;Array.&lt;Plugin&gt;&gt;</code></dt>
<dd><p>Load plugins persisted in the plugin folder defined in pluginsPath.</p>
</dd>
<dt><a href="#installPlugin">installPlugin(spec, [options])</a> ⇒ <code><a href="#Plugin">Plugin</a></code></dt>
<dd><p>Create and install a new plugin for the given specifier</p>
</dd>
</dl>

<a name="Plugin"></a>

## Plugin ⇐ [<code>Package</code>](#new_Package_new)
An NPM package that can be used as a Pluggable Electron plugin

**Kind**: global class  
**Extends**: [<code>Package</code>](#new_Package_new)  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| path | <code>string</code> | The folder where this plugin is located |
| origin | <code>string</code> | Original specification provided to fetch the package |
| installOptions | <code>Object</code> | Options provided to pacote when fetching the manifest |
| name | <code>string</code> | Name of the package |
| version | <code>string</code> | Version of the package as defined in the manifest |
| activationPoints | <code>Array.&lt;string&gt;</code> | List of activation points. @see Activation |
| dependencies | <code>Array.&lt;{package: string}&gt;</code> | A list of dependencies as defined in the manifest |


* [Plugin](#Plugin) ⇐ [<code>Package</code>](#new_Package_new)
    * [.update()](#Plugin+update) ⇒ [<code>Plugin</code>](#Plugin)
    * [.uninstall()](#Plugin+uninstall) ⇒ [<code>Plugin</code>](#Plugin)
    * [.setActive(active)](#Plugin+setActive) ⇒ [<code>Plugin</code>](#Plugin)

<a name="Plugin+update"></a>

### plugin.update() ⇒ [<code>Plugin</code>](#Plugin)
Check for updates and install if available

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

<a name="register"></a>

## register : <code>object</code>
Provides access to the plugins stored by Pluggable Electron

**Kind**: global namespace  

* [register](#register) : <code>object</code>
    * [.getPlugin(name)](#register.getPlugin) ⇒ [<code>Plugin</code>](#Plugin)
    * [.getAllPlugins()](#register.getAllPlugins) ⇒ [<code>Array.&lt;Plugin&gt;</code>](#Plugin)
    * [.getActivePlugins()](#register.getActivePlugins) ⇒ [<code>Array.&lt;Plugin&gt;</code>](#Plugin)

<a name="register.getPlugin"></a>

### register.getPlugin(name) ⇒ [<code>Plugin</code>](#Plugin)
Get a plugin from the stored plugins

**Kind**: static method of [<code>register</code>](#register)  
**Returns**: [<code>Plugin</code>](#Plugin) - Retrieved plugin  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | Name of the plugin to retrieve |

<a name="register.getAllPlugins"></a>

### register.getAllPlugins() ⇒ [<code>Array.&lt;Plugin&gt;</code>](#Plugin)
Get list of all plugin objects

**Kind**: static method of [<code>register</code>](#register)  
**Returns**: [<code>Array.&lt;Plugin&gt;</code>](#Plugin) - All plugin objects  
<a name="register.getActivePlugins"></a>

### register.getActivePlugins() ⇒ [<code>Array.&lt;Plugin&gt;</code>](#Plugin)
Get list of active plugin objects

**Kind**: static method of [<code>register</code>](#register)  
**Returns**: [<code>Array.&lt;Plugin&gt;</code>](#Plugin) - Active plugin objects  
<a name="init"></a>

## init([useRendererFacade], [pluginsPath]) ⇒ <code>Promise.&lt;Array.&lt;Plugin&gt;&gt;</code>
Load plugins persisted in the plugin folder defined in pluginsPath.

**Kind**: global function  
**Returns**: <code>Promise.&lt;Array.&lt;Plugin&gt;&gt;</code> - A list of active plugins  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [useRendererFacade] | <code>boolean</code> | <code>true</code> | Whether to make a facade to the plugins available in the renderer |
| [pluginsPath] | <code>string</code> | <code>&quot;&lt;appData&gt;/plugins&quot;</code> | Optional path to the plugins folder |

<a name="installPlugin"></a>

## installPlugin(spec, [options]) ⇒ [<code>Plugin</code>](#Plugin)
Create and install a new plugin for the given specifier

**Kind**: global function  
**Returns**: [<code>Plugin</code>](#Plugin) - New plugin  

| Param | Type | Description |
| --- | --- | --- |
| spec | <code>string</code> | The specifier used to locate the package (from NPM or local file) |
| [options] | <code>Object</code> | Optional options passed to pacote to fetch the manifest |

