<a name="ScoreBoard"></a>

## ScoreBoard
Contains information about a scoreboard.

**Kind**: global class  

* [ScoreBoard](#ScoreBoard)
    * [new ScoreBoard(props)](#new_ScoreBoard_new)
    * [.id](#ScoreBoard+id) : <code>Number</code>
    * [.name](#ScoreBoard+name) : <code>String</code>
    * [.getScores(options, callback, thisArg)](#ScoreBoard+getScores)

<a name="new_ScoreBoard_new"></a>

### new ScoreBoard(props)
Constructor


| Param | Type | Description |
| --- | --- | --- |
| props | <code>object</code> | An object of initial properties for this instance |
| props.id | <code>Number</code> | The numeric ID of the scoreboard. |
| props.name | <code>String</code> | The name of the scoreboard. |

<a name="ScoreBoard+id"></a>

### scoreBoard.id : <code>Number</code>
The numeric ID of the scoreboard.

**Kind**: instance property of [<code>ScoreBoard</code>](#ScoreBoard)  
<a name="ScoreBoard+name"></a>

### scoreBoard.name : <code>String</code>
The name of the scoreboard.

**Kind**: instance property of [<code>ScoreBoard</code>](#ScoreBoard)  
<a name="ScoreBoard+getScores"></a>

### scoreBoard.getScores(options, callback, thisArg)
Unlocks this medal, then fires a callback.

**Kind**: instance method of [<code>ScoreBoard</code>](#ScoreBoard)  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>object</code> | Options for what scores to look up. |
| options.period | <code>string</code> | The overall period to retrieve from. Can be D, W, M, Y or A. |
| options.tag | <code>string</code> | An optional tag to filter on. |
| options.social | <code>boolean</code> | Set to true to only see scores from friends. |
| options.skip | <code>Number</code> | The number of scores to skip. |
| options.limit | <code>Number</code> | The total number of scores to load. |
| callback | <code>function</code> | An optional function to call when the medal is unlocked on the server. |
| thisArg | <code>object</code> | An optional object to use as 'this' in your callback function. |

