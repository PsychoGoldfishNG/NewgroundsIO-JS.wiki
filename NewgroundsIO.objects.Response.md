<a name="Response"></a>

## Response
Contains all return output from an API request.

**Kind**: global class  

* [Response](#Response)
    * [new Response(props)](#new_Response_new)
    * [.app_id](#Response+app_id) : <code>String</code>
    * [.success](#Response+success) : <code>Boolean</code>
    * [.debug](#Response+debug) : <code>NewgroundsIO.objects.Debug</code>
    * [.result](#Response+result) : <code>NewgroundsIO.BaseResult</code> \| <code>Array.&lt;NewgroundsIO.BaseResult&gt;</code>
    * [.error](#Response+error) : <code>NewgroundsIO.objects.Error</code>
    * [.api_version](#Response+api_version) : <code>String</code>
    * [.help_url](#Response+help_url) : <code>String</code>
    * [.echo](#Response+echo) : <code>mixed</code>

<a name="new_Response_new"></a>

### new Response(props)
Constructor


| Param | Type | Description |
| --- | --- | --- |
| props | <code>object</code> | An object of initial properties for this instance |
| props.app_id | <code>String</code> | Your application's unique ID |
| props.success | <code>Boolean</code> | If false, there was a problem with your 'request' object. Details will be in the error property. |
| props.debug | <code>NewgroundsIO.objects.Debug</code> | Contains extra information you may need when debugging (debug mode only). |
| props.result | <code>NewgroundsIO.BaseResult</code> \| <code>Array.&lt;NewgroundsIO.BaseResult&gt;</code> | This will be a NewgroundsIO.results.XXXXXX object, or an array containing one-or-more NewgroundsIO.results.XXXXXX objects. |
| props.error | <code>NewgroundsIO.objects.Error</code> | This will contain any error info if the success property is false. |
| props.api_version | <code>String</code> | If there was an error, this will contain the current version number of the API gateway. |
| props.help_url | <code>String</code> | If there was an error, this will contain the URL for our help docs. |
| props.echo | <code>mixed</code> | If you passed an 'echo' value in your request object, it will be echoed here. |

<a name="Response+app_id"></a>

### response.app\_id : <code>String</code>
Your application's unique ID

**Kind**: instance property of [<code>Response</code>](#Response)  
<a name="Response+success"></a>

### response.success : <code>Boolean</code>
If false, there was a problem with your 'request' object. Details will be in the error property.

**Kind**: instance property of [<code>Response</code>](#Response)  
<a name="Response+debug"></a>

### response.debug : <code>NewgroundsIO.objects.Debug</code>
Contains extra information you may need when debugging (debug mode only).

**Kind**: instance property of [<code>Response</code>](#Response)  
<a name="Response+result"></a>

### response.result : <code>NewgroundsIO.BaseResult</code> \| <code>Array.&lt;NewgroundsIO.BaseResult&gt;</code>
This will be a NewgroundsIO.results.XXXXXX object, or an array containing one-or-more NewgroundsIO.results.XXXXXX objects.

**Kind**: instance property of [<code>Response</code>](#Response)  
<a name="Response+error"></a>

### response.error : <code>NewgroundsIO.objects.Error</code>
This will contain any error info if the success property is false.

**Kind**: instance property of [<code>Response</code>](#Response)  
<a name="Response+api_version"></a>

### response.api\_version : <code>String</code>
If there was an error, this will contain the current version number of the API gateway.

**Kind**: instance property of [<code>Response</code>](#Response)  
<a name="Response+help_url"></a>

### response.help\_url : <code>String</code>
If there was an error, this will contain the URL for our help docs.

**Kind**: instance property of [<code>Response</code>](#Response)  
<a name="Response+echo"></a>

### response.echo : <code>mixed</code>
If you passed an 'echo' value in your request object, it will be echoed here.

**Kind**: instance property of [<code>Response</code>](#Response)  
