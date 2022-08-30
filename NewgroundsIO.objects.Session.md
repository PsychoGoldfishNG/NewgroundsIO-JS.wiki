## Classes

<dl>
<dt><a href="#Session">Session</a></dt>
<dd><p>Contains information about the current user session.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#responseCallback">responseCallback</a> : <code>function</code></dt>
<dd></dd>
<dt><a href="#updateCallback">updateCallback</a> : <code>function</code></dt>
<dd></dd>
</dl>

<a name="Session"></a>

## Session
Contains information about the current user session.

**Kind**: global class  

* [Session](#Session)
    * [new Session(props)](#new_Session_new)
    * [.id](#Session+id) : <code>String</code>
    * [.user](#Session+user) : <code>NewgroundsIO.objects.User</code>
    * [.expired](#Session+expired) : <code>Boolean</code>
    * [.remember](#Session+remember) : <code>Boolean</code>
    * [.passport_url](#Session+passport_url) : <code>String</code>
    * [.status](#Session+status) : <code>string</code>
    * [.statusChanged](#Session+statusChanged) : <code>boolean</code>
    * [.waiting](#Session+waiting) : <code>boolean</code>
    * [.storageKey](#Session+storageKey) : <code>boolean</code>
    * [.openLoginPage()](#Session+openLoginPage)
    * [.logOut(callback, thisArg)](#Session+logOut)
    * [.cancelLogin(newStatus)](#Session+cancelLogin)
    * [.update(callback, thisArg)](#Session+update)
    * [.startSession()](#Session+startSession)
    * [.checkSession()](#Session+checkSession)
    * [.endSession(callback, thisArg)](#Session+endSession)

<a name="new_Session_new"></a>

### new Session(props)
Constructor


| Param | Type | Description |
| --- | --- | --- |
| props | <code>object</code> | An object of initial properties for this instance |
| props.id | <code>String</code> | A unique session identifier |
| props.user | <code>NewgroundsIO.objects.User</code> | If the user has not signed in, or granted access to your app, this will be null |
| props.expired | <code>Boolean</code> | If true, the session_id is expired. Use App.startSession to get a new one. |
| props.remember | <code>Boolean</code> | If true, the user would like you to remember their session id. |
| props.passport_url | <code>String</code> | If the session has no associated user but is not expired, this property will provide a URL that can be used to sign the user in. |

<a name="Session+id"></a>

### session.id : <code>String</code>
A unique session identifier

**Kind**: instance property of [<code>Session</code>](#Session)  
<a name="Session+user"></a>

### session.user : <code>NewgroundsIO.objects.User</code>
If the user has not signed in, or granted access to your app, this will be null

**Kind**: instance property of [<code>Session</code>](#Session)  
<a name="Session+expired"></a>

### session.expired : <code>Boolean</code>
If true, the session_id is expired. Use App.startSession to get a new one.

**Kind**: instance property of [<code>Session</code>](#Session)  
<a name="Session+remember"></a>

### session.remember : <code>Boolean</code>
If true, the user would like you to remember their session id.

**Kind**: instance property of [<code>Session</code>](#Session)  
<a name="Session+passport_url"></a>

### session.passport\_url : <code>String</code>
If the session has no associated user but is not expired, this property will provide a URL that can be used to sign the user in.

**Kind**: instance property of [<code>Session</code>](#Session)  
<a name="Session+status"></a>

### session.status : <code>string</code>
The current state of this session.

**Kind**: instance property of [<code>Session</code>](#Session)  
<a name="Session+statusChanged"></a>

### session.statusChanged : <code>boolean</code>
Will be true if the session state changed the last time update() was called.

**Kind**: instance property of [<code>Session</code>](#Session)  
<a name="Session+waiting"></a>

### session.waiting : <code>boolean</code>
Will be true if the current state is one where we are waiting for something to happen.

**Kind**: instance property of [<code>Session</code>](#Session)  
<a name="Session+storageKey"></a>

### session.storageKey : <code>boolean</code>
The localStorage key used to save a session id.

**Kind**: instance property of [<code>Session</code>](#Session)  
<a name="Session+openLoginPage"></a>

### session.openLoginPage()
Opens the Newgrounds Passport login page in a new browser tab.

**Kind**: instance method of [<code>Session</code>](#Session)  
<a name="Session+logOut"></a>

### session.logOut(callback, thisArg)
Logs the user out of their current session, locally and on the server, then calls a function when complete.

**Kind**: instance method of [<code>Session</code>](#Session)  

| Param | Type | Description |
| --- | --- | --- |
| callback | [<code>responseCallback</code>](#responseCallback) | The callback function. |
| thisArg | <code>object</code> | An optional object to use as 'this' in your callback function. |

<a name="Session+cancelLogin"></a>

### session.cancelLogin(newStatus)
Cancels a pending login attempt.

**Kind**: instance method of [<code>Session</code>](#Session)  

| Param | Type | Description |
| --- | --- | --- |
| newStatus | <code>function</code> | An optional status code to use if LOGIN_CANCELLED is insufficient. |

<a name="Session+update"></a>

### session.update(callback, thisArg)
Call this to update the session process and call a function if there are any changes.

**Kind**: instance method of [<code>Session</code>](#Session)  

| Param | Type | Description |
| --- | --- | --- |
| callback | [<code>updateCallback</code>](#updateCallback) | The callback function. |
| thisArg | <code>object</code> | An optional object to use as 'this' in your callback function. |

<a name="Session+startSession"></a>

### session.startSession()
This will reset our current session object, then make the API call to get a new session.

**Kind**: instance method of [<code>Session</code>](#Session)  
<a name="Session+checkSession"></a>

### session.checkSession()
This will call the API to see what the status of our current session is

**Kind**: instance method of [<code>Session</code>](#Session)  
<a name="Session+endSession"></a>

### session.endSession(callback, thisArg)
This will end the current session on the server

**Kind**: instance method of [<code>Session</code>](#Session)  

| Param | Type | Description |
| --- | --- | --- |
| callback | [<code>responseCallback</code>](#responseCallback) | The callback function. |
| thisArg | <code>object</code> | An optional object to use as 'this' in your callback function. |

<a name="responseCallback"></a>

## responseCallback : <code>function</code>
**Kind**: global typedef  

| Param | Type |
| --- | --- |
| serverResponse | <code>NewgroundsIO.objects.Response</code> | 

<a name="updateCallback"></a>

## updateCallback : <code>function</code>
**Kind**: global typedef  

| Param | Type |
| --- | --- |
| status | <code>string</code> | 

