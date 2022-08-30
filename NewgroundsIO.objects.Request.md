<a name="Request"></a>

## Request
A top-level wrapper containing any information needed to authenticate the application/user and any component calls being made.

**Kind**: global class  

* [Request](#Request)
    * [new Request(props)](#new_Request_new)
    * [.execute](#Request+execute) : <code>NewgroundsIO.objects.Execute</code> \| <code>Array.&lt;NewgroundsIO.objects.Execute&gt;</code>
    * [.debug](#Request+debug) : <code>Boolean</code>
    * [.echo](#Request+echo) : <code>mixed</code>
    * [.app_id](#Request+app_id) ⇒ <code>string</code>
    * [.session_id](#Request+session_id) ⇒ <code>string</code>

<a name="new_Request_new"></a>

### new Request(props)
Constructor


| Param | Type | Description |
| --- | --- | --- |
| props | <code>object</code> | An object of initial properties for this instance |
| props.app_id | <code>String</code> | Your application's unique ID. |
| props.execute | <code>NewgroundsIO.objects.Execute</code> \| <code>Array.&lt;NewgroundsIO.objects.Execute&gt;</code> | A NewgroundsIO.objects.Execute object, or array of one-or-more NewgroundsIO.objects.Execute objects. |
| props.session_id | <code>String</code> | An optional login session id. |
| props.debug | <code>Boolean</code> | If set to true, calls will be executed in debug mode. |
| props.echo | <code>mixed</code> | An optional value that will be returned, verbatim, in the NewgroundsIO.objects.Response object. |

<a name="Request+execute"></a>

### request.execute : <code>NewgroundsIO.objects.Execute</code> \| <code>Array.&lt;NewgroundsIO.objects.Execute&gt;</code>
A NewgroundsIO.objects.Execute object, or array of one-or-more NewgroundsIO.objects.Execute objects.

**Kind**: instance property of [<code>Request</code>](#Request)  
<a name="Request+debug"></a>

### request.debug : <code>Boolean</code>
If set to true, calls will be executed in debug mode.

**Kind**: instance property of [<code>Request</code>](#Request)  
<a name="Request+echo"></a>

### request.echo : <code>mixed</code>
An optional value that will be returned, verbatim, in the NewgroundsIO.objects.Response object.

**Kind**: instance property of [<code>Request</code>](#Request)  
<a name="Request+app_id"></a>

### request.app\_id ⇒ <code>string</code>
Gets the appID from a core object

**Kind**: instance property of [<code>Request</code>](#Request)  
<a name="Request+session_id"></a>

### request.session\_id ⇒ <code>string</code>
Gets the Session ID from a core object

**Kind**: instance property of [<code>Request</code>](#Request)  
