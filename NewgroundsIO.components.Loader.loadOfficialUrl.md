<a name="loadOfficialUrl"></a>

## loadOfficialUrl
Used to call the Loader.loadOfficialUrl component.

**Kind**: global class  

* [loadOfficialUrl](#loadOfficialUrl)
    * [new loadOfficialUrl(props)](#new_loadOfficialUrl_new)
    * [.redirect](#loadOfficialUrl+redirect) : <code>Boolean</code>
    * [.log_stat](#loadOfficialUrl+log_stat) : <code>Boolean</code>

<a name="new_loadOfficialUrl_new"></a>

### new loadOfficialUrl(props)
Constructor


| Param | Type | Description |
| --- | --- | --- |
| props | <code>object</code> | An object of initial properties for this instance |
| props.host | <code>String</code> | The domain hosting your app. Example: "www.somesite.com", "localHost" |
| props.redirect | <code>Boolean</code> | Set this to false to get a JSON response containing the URL instead of doing an actual redirect. |
| props.log_stat | <code>Boolean</code> | Set this to false to skip logging this as a referral event. |

<a name="loadOfficialUrl+redirect"></a>

### loadOfficialUrl.redirect : <code>Boolean</code>
Set this to false to get a JSON response containing the URL instead of doing an actual redirect.

**Kind**: instance property of [<code>loadOfficialUrl</code>](#loadOfficialUrl)  
<a name="loadOfficialUrl+log_stat"></a>

### loadOfficialUrl.log\_stat : <code>Boolean</code>
Set this to false to skip logging this as a referral event.

**Kind**: instance property of [<code>loadOfficialUrl</code>](#loadOfficialUrl)  
