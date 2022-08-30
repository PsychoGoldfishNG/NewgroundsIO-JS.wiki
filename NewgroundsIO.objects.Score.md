<a name="Score"></a>

## Score
Contains information about a score posted to a scoreboard.

**Kind**: global class  

* [Score](#Score)
    * [new Score(props)](#new_Score_new)
    * [.user](#Score+user) : <code>NewgroundsIO.objects.User</code>
    * [.value](#Score+value) : <code>Number</code>
    * [.formatted_value](#Score+formatted_value) : <code>String</code>
    * [.tag](#Score+tag) : <code>String</code>

<a name="new_Score_new"></a>

### new Score(props)
Constructor


| Param | Type | Description |
| --- | --- | --- |
| props | <code>object</code> | An object of initial properties for this instance |
| props.user | <code>NewgroundsIO.objects.User</code> | The user who earned score. If this property is absent, the score belongs to the active user. |
| props.value | <code>Number</code> | The integer value of the score. |
| props.formatted_value | <code>String</code> | The score value in the format selected in your scoreboard settings. |
| props.tag | <code>String</code> | The tag attached to this score (if any). |

<a name="Score+user"></a>

### score.user : <code>NewgroundsIO.objects.User</code>
The user who earned score. If this property is absent, the score belongs to the active user.

**Kind**: instance property of [<code>Score</code>](#Score)  
<a name="Score+value"></a>

### score.value : <code>Number</code>
The integer value of the score.

**Kind**: instance property of [<code>Score</code>](#Score)  
<a name="Score+formatted_value"></a>

### score.formatted\_value : <code>String</code>
The score value in the format selected in your scoreboard settings.

**Kind**: instance property of [<code>Score</code>](#Score)  
<a name="Score+tag"></a>

### score.tag : <code>String</code>
The tag attached to this score (if any).

**Kind**: instance property of [<code>Score</code>](#Score)  
