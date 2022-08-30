<a name="getScores"></a>

## getScores
Returned when ScoreBoard.getScores component is called

**Kind**: global class  

* [getScores](#getScores)
    * [new getScores(props)](#new_getScores_new)
    * [.period](#getScores+period) : <code>String</code>
    * [.social](#getScores+social) : <code>Boolean</code>
    * [.limit](#getScores+limit) : <code>Number</code>
    * [.scoreboard](#getScores+scoreboard) : <code>NewgroundsIO.objects.ScoreBoard</code>
    * [.scores](#getScores+scores) : <code>Array.&lt;NewgroundsIO.objects.Score&gt;</code>
    * [.user](#getScores+user) : <code>NewgroundsIO.objects.User</code>

<a name="new_getScores_new"></a>

### new getScores(props)
Constructor


| Param | Type | Description |
| --- | --- | --- |
| props | <code>object</code> | An object of initial properties for this instance |
| props.period | <code>String</code> | The time-frame the scores belong to. See notes for acceptable values. |
| props.social | <code>Boolean</code> | Will return true if scores were loaded in social context ('social' set to true and a session or 'user' were provided). |
| props.limit | <code>Number</code> | The query skip that was used. |
| props.scoreboard | <code>NewgroundsIO.objects.ScoreBoard</code> | The NewgroundsIO.objects.ScoreBoard being queried. |
| props.scores | <code>Array.&lt;NewgroundsIO.objects.Score&gt;</code> | An array of NewgroundsIO.objects.Score objects. |
| props.user | <code>NewgroundsIO.objects.User</code> | The NewgroundsIO.objects.User the score list is associated with (either as defined in the 'user' param, or extracted from the current session when 'social' is set to true) |

<a name="getScores+period"></a>

### getScores.period : <code>String</code>
The time-frame the scores belong to. See notes for acceptable values.

**Kind**: instance property of [<code>getScores</code>](#getScores)  
<a name="getScores+social"></a>

### getScores.social : <code>Boolean</code>
Will return true if scores were loaded in social context ('social' set to true and a session or 'user' were provided).

**Kind**: instance property of [<code>getScores</code>](#getScores)  
<a name="getScores+limit"></a>

### getScores.limit : <code>Number</code>
The query skip that was used.

**Kind**: instance property of [<code>getScores</code>](#getScores)  
<a name="getScores+scoreboard"></a>

### getScores.scoreboard : <code>NewgroundsIO.objects.ScoreBoard</code>
The NewgroundsIO.objects.ScoreBoard being queried.

**Kind**: instance property of [<code>getScores</code>](#getScores)  
<a name="getScores+scores"></a>

### getScores.scores : <code>Array.&lt;NewgroundsIO.objects.Score&gt;</code>
An array of NewgroundsIO.objects.Score objects.

**Kind**: instance property of [<code>getScores</code>](#getScores)  
<a name="getScores+user"></a>

### getScores.user : <code>NewgroundsIO.objects.User</code>
The NewgroundsIO.objects.User the score list is associated with (either as defined in the 'user' param, or extracted from the current session when 'social' is set to true)

**Kind**: instance property of [<code>getScores</code>](#getScores)  
