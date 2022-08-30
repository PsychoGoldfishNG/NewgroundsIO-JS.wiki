<a name="loadMoreGames"></a>

## loadMoreGames
Used to call the Loader.loadMoreGames component.

**Kind**: global class  

* [loadMoreGames](#loadMoreGames)
    * [new loadMoreGames(props)](#new_loadMoreGames_new)
    * [.redirect](#loadMoreGames+redirect) : <code>Boolean</code>
    * [.log_stat](#loadMoreGames+log_stat) : <code>Boolean</code>

<a name="new_loadMoreGames_new"></a>

### new loadMoreGames(props)
Constructor


| Param | Type | Description |
| --- | --- | --- |
| props | <code>object</code> | An object of initial properties for this instance |
| props.host | <code>String</code> | The domain hosting your app. Example: "www.somesite.com", "localHost" |
| props.redirect | <code>Boolean</code> | Set this to false to get a JSON response containing the URL instead of doing an actual redirect. |
| props.log_stat | <code>Boolean</code> | Set this to false to skip logging this as a referral event. |

<a name="loadMoreGames+redirect"></a>

### loadMoreGames.redirect : <code>Boolean</code>
Set this to false to get a JSON response containing the URL instead of doing an actual redirect.

**Kind**: instance property of [<code>loadMoreGames</code>](#loadMoreGames)  
<a name="loadMoreGames+log_stat"></a>

### loadMoreGames.log\_stat : <code>Boolean</code>
Set this to false to skip logging this as a referral event.

**Kind**: instance property of [<code>loadMoreGames</code>](#loadMoreGames)  
