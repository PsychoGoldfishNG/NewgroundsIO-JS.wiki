<a name="loadReferral"></a>

## loadReferral
Used to call the Loader.loadReferral component.

**Kind**: global class  

* [loadReferral](#loadReferral)
    * [new loadReferral(props)](#new_loadReferral_new)
    * [.referral_name](#loadReferral+referral_name) : <code>String</code>
    * [.redirect](#loadReferral+redirect) : <code>Boolean</code>
    * [.log_stat](#loadReferral+log_stat) : <code>Boolean</code>

<a name="new_loadReferral_new"></a>

### new loadReferral(props)
Constructor


| Param | Type | Description |
| --- | --- | --- |
| props | <code>object</code> | An object of initial properties for this instance |
| props.host | <code>String</code> | The domain hosting your app. Example: "www.somesite.com", "localHost" |
| props.referral_name | <code>String</code> | The name of the referral (as defined in your "Referrals & Events" settings). |
| props.redirect | <code>Boolean</code> | Set this to false to get a JSON response containing the URL instead of doing an actual redirect. |
| props.log_stat | <code>Boolean</code> | Set this to false to skip logging this as a referral event. |

<a name="loadReferral+referral_name"></a>

### loadReferral.referral\_name : <code>String</code>
The name of the referral (as defined in your "Referrals & Events" settings).

**Kind**: instance property of [<code>loadReferral</code>](#loadReferral)  
<a name="loadReferral+redirect"></a>

### loadReferral.redirect : <code>Boolean</code>
Set this to false to get a JSON response containing the URL instead of doing an actual redirect.

**Kind**: instance property of [<code>loadReferral</code>](#loadReferral)  
<a name="loadReferral+log_stat"></a>

### loadReferral.log\_stat : <code>Boolean</code>
Set this to false to skip logging this as a referral event.

**Kind**: instance property of [<code>loadReferral</code>](#loadReferral)  
