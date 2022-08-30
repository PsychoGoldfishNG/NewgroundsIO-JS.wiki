<a name="Debug"></a>

## Debug
Contains extra debugging information.

**Kind**: global class  

* [Debug](#Debug)
    * [new Debug(props)](#new_Debug_new)
    * [.exec_time](#Debug+exec_time) : <code>String</code>
    * [.request](#Debug+request) : <code>NewgroundsIO.objects.Request</code>

<a name="new_Debug_new"></a>

### new Debug(props)
Constructor


| Param | Type | Description |
| --- | --- | --- |
| props | <code>object</code> | An object of initial properties for this instance |
| props.exec_time | <code>String</code> | The time, in milliseconds, that it took to execute a request. |
| props.request | <code>NewgroundsIO.objects.Request</code> | A copy of the request object that was posted to the server. |

<a name="Debug+exec_time"></a>

### debug.exec\_time : <code>String</code>
The time, in milliseconds, that it took to execute a request.

**Kind**: instance property of [<code>Debug</code>](#Debug)  
<a name="Debug+request"></a>

### debug.request : <code>NewgroundsIO.objects.Request</code>
A copy of the request object that was posted to the server.

**Kind**: instance property of [<code>Debug</code>](#Debug)  
