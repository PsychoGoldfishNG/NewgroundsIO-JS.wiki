## Classes

<dl>
<dt><a href="#Core">Core</a></dt>
<dd><p>Class for communicating with the Newgrounds.io API</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#responseCallback">responseCallback</a> : <code>function</code></dt>
<dd></dd>
</dl>

<a name="Core"></a>

## Core
Class for communicating with the Newgrounds.io API

**Kind**: global class  

* [Core](#Core)
    * [new Core(appID, aesKey)](#new_Core_new)
    * [.GATEWAY_URI](#Core+GATEWAY_URI) : <code>string</code>
    * [.debug](#Core+debug) : <code>boolean</code>
    * [.appID](#Core+appID) : <code>string</code>
    * [.componentQueue](#Core+componentQueue) : <code>array</code>
    * [.hasQueue](#Core+hasQueue) : <code>boolean</code>
    * [.host](#Core+host) : <code>boolean</code>
    * [.session](#Core+session) : <code>NewgroundsIO.objects.Session</code>
    * [.user](#Core+user) : <code>NewgroundsIO.objects.User</code>
    * [.uriParams](#Core+uriParams) : <code>object</code>
    * [.getUriParam(param, defaultValue)](#Core+getUriParam) ⇒ <code>string</code>
    * [.encrypt(jsonString)](#Core+encrypt) ⇒ <code>string</code>
    * [.queueComponent(component)](#Core+queueComponent)
    * [.executeQueue(callback, thisArg)](#Core+executeQueue)
    * [.executeComponent(component, callback, thisArg)](#Core+executeComponent)
    * [.loadComponent(component)](#Core+loadComponent)
    * [.onServerResponse(response)](#Core+onServerResponse)

<a name="new_Core_new"></a>

### new Core(appID, aesKey)
Create a Core.


| Param | Type | Description |
| --- | --- | --- |
| appID | <code>string</code> | The app id from your newgrounds project 'API Tools' page |
| aesKey | <code>string</code> | The AES-128 emcryption key from your newgrounds project 'API Tools' page |

<a name="Core+GATEWAY_URI"></a>

### core.GATEWAY\_URI : <code>string</code>
The URI to v3 of the Newgrounds.io gateway.

**Kind**: instance property of [<code>Core</code>](#Core)  
<a name="Core+debug"></a>

### core.debug : <code>boolean</code>
Set to true to enable debug mode.

**Kind**: instance property of [<code>Core</code>](#Core)  
<a name="Core+appID"></a>

### core.appID : <code>string</code>
The App ID from your App Settings page.

**Kind**: instance property of [<code>Core</code>](#Core)  
<a name="Core+componentQueue"></a>

### core.componentQueue : <code>array</code>
An array of pending components to be called via executeQueue.

**Kind**: instance property of [<code>Core</code>](#Core)  
<a name="Core+hasQueue"></a>

### core.hasQueue : <code>boolean</code>
Returns true if any components are in the execute queue.

**Kind**: instance property of [<code>Core</code>](#Core)  
<a name="Core+host"></a>

### core.host : <code>boolean</code>
Returns the host domain in web builds.

**Kind**: instance property of [<code>Core</code>](#Core)  
<a name="Core+session"></a>

### core.session : <code>NewgroundsIO.objects.Session</code>
The user session object.

**Kind**: instance property of [<code>Core</code>](#Core)  
<a name="Core+user"></a>

### core.user : <code>NewgroundsIO.objects.User</code>
The active user object.

**Kind**: instance property of [<code>Core</code>](#Core)  
<a name="Core+uriParams"></a>

### core.uriParams : <code>object</code>
An index of any parameters set in the current URL's query string.

**Kind**: instance property of [<code>Core</code>](#Core)  
<a name="Core+getUriParam"></a>

### core.getUriParam(param, defaultValue) ⇒ <code>string</code>
Gets a query parameter value from the URI hosting this game.

**Kind**: instance method of [<code>Core</code>](#Core)  

| Param | Type | Description |
| --- | --- | --- |
| param | <code>string</code> | The parameter you want to get a value for. |
| defaultValue | <code>string</code> | A value to use if the param isn't set. |

<a name="Core+encrypt"></a>

### core.encrypt(jsonString) ⇒ <code>string</code>
Encrypts a JSON-encoded string and encodes it to a base64 string.

**Kind**: instance method of [<code>Core</code>](#Core)  

| Param | Type | Description |
| --- | --- | --- |
| jsonString | <code>string</code> | The encoded JSON string to encrypt. |

<a name="Core+queueComponent"></a>

### core.queueComponent(component)
Adds a component to the Queue. Queued components are executed in a single call via executeQueue.

**Kind**: instance method of [<code>Core</code>](#Core)  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>NewgroundsIO.BaseComponent</code> | Any NewgroundsIO.components.XXXXX object |

<a name="Core+executeQueue"></a>

### core.executeQueue(callback, thisArg)
Executes any components in the queue.

**Kind**: instance method of [<code>Core</code>](#Core)  

| Param | Type | Description |
| --- | --- | --- |
| callback | [<code>responseCallback</code>](#responseCallback) | A function to fire when the queue has finished executing on the server. |
| thisArg | <code>object</code> | An optional object to use as 'this' in your callback function. |

<a name="Core+executeComponent"></a>

### core.executeComponent(component, callback, thisArg)
Executes any components in the queue.

**Kind**: instance method of [<code>Core</code>](#Core)  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>NewgroundsIO.BaseComponent</code> | Any NewgroundsIO.components.XXXXX object |
| callback | [<code>responseCallback</code>](#responseCallback) | A function to fire when the queue has finished executing on the server. |
| thisArg | <code>object</code> | An optional object to use as 'this' in your callback function. |

<a name="Core+loadComponent"></a>

### core.loadComponent(component)
Executes a component in a new browser tab. Intended for redirects, such as
those used in Loader components.

**Kind**: instance method of [<code>Core</code>](#Core)  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>NewgroundsIO.BaseComponent</code> | Any NewgroundsIO.components.XXXXX object |

<a name="Core+onServerResponse"></a>

### core.onServerResponse(response)
Override this if you need to catch responses before they are dispatched to a callback.

**Kind**: instance method of [<code>Core</code>](#Core)  

| Param | Type |
| --- | --- |
| response | <code>NewgroundsIO.objects.Response</code> | 

<a name="responseCallback"></a>

## responseCallback : <code>function</code>
**Kind**: global typedef  

| Param | Type |
| --- | --- |
| serverResponse | <code>NewgroundsIO.objects.Response</code> | 

