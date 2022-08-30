<a name="loadNewgrounds"></a>

## loadNewgrounds
Used to call the Loader.loadNewgrounds component.

**Kind**: global class  

* [loadNewgrounds](#loadNewgrounds)
    * [new loadNewgrounds(props)](#new_loadNewgrounds_new)
    * [.redirect](#loadNewgrounds+redirect) : <code>Boolean</code>
    * [.log_stat](#loadNewgrounds+log_stat) : <code>Boolean</code>

<a name="new_loadNewgrounds_new"></a>

### new loadNewgrounds(props)
Constructor


| Param | Type | Description |
| --- | --- | --- |
| props | <code>object</code> | An object of initial properties for this instance |
| props.host | <code>String</code> | The domain hosting your app. Example: "www.somesite.com", "localHost" |
| props.redirect | <code>Boolean</code> | Set this to false to get a JSON response containing the URL instead of doing an actual redirect. |
| props.log_stat | <code>Boolean</code> | Set this to false to skip logging this as a referral event. |

<a name="loadNewgrounds+redirect"></a>

### loadNewgrounds.redirect : <code>Boolean</code>
Set this to false to get a JSON response containing the URL instead of doing an actual redirect.

**Kind**: instance property of [<code>loadNewgrounds</code>](#loadNewgrounds)  
<a name="loadNewgrounds+log_stat"></a>

### loadNewgrounds.log\_stat : <code>Boolean</code>
Set this to false to skip logging this as a referral event.

**Kind**: instance property of [<code>loadNewgrounds</code>](#loadNewgrounds)  
