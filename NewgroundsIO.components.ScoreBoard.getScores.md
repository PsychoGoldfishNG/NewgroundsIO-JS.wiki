<a name="getScores"></a>

## getScores
Used to call the ScoreBoard.getScores component.

**Kind**: global class  

* [getScores](#getScores)
    * [new getScores(props)](#new_getScores_new)
    * [.id](#getScores+id) : <code>Number</code>
    * [.period](#getScores+period) : <code>String</code>
    * [.tag](#getScores+tag) : <code>String</code>
    * [.social](#getScores+social) : <code>Boolean</code>
    * [.user](#getScores+user) : <code>mixed</code>
    * [.skip](#getScores+skip) : <code>Number</code>
    * [.limit](#getScores+limit) : <code>Number</code>

<a name="new_getScores_new"></a>

### new getScores(props)
Constructor


| Param | Type | Description |
| --- | --- | --- |
| props | <code>object</code> | An object of initial properties for this instance |
| props.id | <code>Number</code> | The numeric ID of the scoreboard. |
| props.period | <code>String</code> | The time-frame to pull scores from (see notes for acceptable values). |
| props.tag | <code>String</code> | A tag to filter results by. |
| props.social | <code>Boolean</code> | If set to true, only social scores will be loaded (scores by the user and their friends). This param will be ignored if there is no valid session id and the 'user' param is absent. |
| props.user | <code>mixed</code> | A user's ID or name.  If 'social' is true, this user and their friends will be included. Otherwise, only scores for this user will be loaded. If this param is missing and there is a valid session id, that user will be used by default. |
| props.skip | <code>Number</code> | An integer indicating the number of scores to skip before starting the list. Default = 0. |
| props.limit | <code>Number</code> | An integer indicating the number of scores to include in the list. Default = 10. |

<a name="getScores+id"></a>

### getScores.id : <code>Number</code>
The numeric ID of the scoreboard.

**Kind**: instance property of [<code>getScores</code>](#getScores)  
<a name="getScores+period"></a>

### getScores.period : <code>String</code>
The time-frame to pull scores from (see notes for acceptable values).

**Kind**: instance property of [<code>getScores</code>](#getScores)  
<a name="getScores+tag"></a>

### getScores.tag : <code>String</code>
A tag to filter results by.

**Kind**: instance property of [<code>getScores</code>](#getScores)  
<a name="getScores+social"></a>

### getScores.social : <code>Boolean</code>
If set to true, only social scores will be loaded (scores by the user and their friends). This param will be ignored if there is no valid session id and the 'user' param is absent.

**Kind**: instance property of [<code>getScores</code>](#getScores)  
<a name="getScores+user"></a>

### getScores.user : <code>mixed</code>
A user's ID or name.  If 'social' is true, this user and their friends will be included. Otherwise, only scores for this user will be loaded. If this param is missing and there is a valid session id, that user will be used by default.

**Kind**: instance property of [<code>getScores</code>](#getScores)  
<a name="getScores+skip"></a>

### getScores.skip : <code>Number</code>
An integer indicating the number of scores to skip before starting the list. Default = 0.

**Kind**: instance property of [<code>getScores</code>](#getScores)  
<a name="getScores+limit"></a>

### getScores.limit : <code>Number</code>
An integer indicating the number of scores to include in the list. Default = 10.

**Kind**: instance property of [<code>getScores</code>](#getScores)  
