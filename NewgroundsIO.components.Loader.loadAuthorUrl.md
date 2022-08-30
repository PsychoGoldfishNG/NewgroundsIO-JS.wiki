<a name="loadAuthorUrl"></a>

## loadAuthorUrl
Used to call the Loader.loadAuthorUrl component.

**Kind**: global class  

* [loadAuthorUrl](#loadAuthorUrl)
    * [new loadAuthorUrl(props)](#new_loadAuthorUrl_new)
    * [.redirect](#loadAuthorUrl+redirect) : <code>Boolean</code>
    * [.log_stat](#loadAuthorUrl+log_stat) : <code>Boolean</code>

<a name="new_loadAuthorUrl_new"></a>

### new loadAuthorUrl(props)
Constructor


| Param | Type | Description |
| --- | --- | --- |
| props | <code>object</code> | An object of initial properties for this instance |
| props.host | <code>String</code> | The domain hosting your app. Example: "www.somesite.com", "localHost" |
| props.redirect | <code>Boolean</code> | Set this to false to get a JSON response containing the URL instead of doing an actual redirect. |
| props.log_stat | <code>Boolean</code> | Set this to false to skip logging this as a referral event. |

<a name="loadAuthorUrl+redirect"></a>

### loadAuthorUrl.redirect : <code>Boolean</code>
Set this to false to get a JSON response containing the URL instead of doing an actual redirect.

**Kind**: instance property of [<code>loadAuthorUrl</code>](#loadAuthorUrl)  
<a name="loadAuthorUrl+log_stat"></a>

### loadAuthorUrl.log\_stat : <code>Boolean</code>
Set this to false to skip logging this as a referral event.

**Kind**: instance property of [<code>loadAuthorUrl</code>](#loadAuthorUrl)  
