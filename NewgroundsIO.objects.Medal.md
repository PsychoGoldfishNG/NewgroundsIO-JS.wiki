## Classes

<dl>
<dt><a href="#Medal">Medal</a></dt>
<dd><p>Contains information about a medal.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#responseCallback">responseCallback</a> : <code>function</code></dt>
<dd></dd>
</dl>

<a name="Medal"></a>

## Medal
Contains information about a medal.

**Kind**: global class  

* [Medal](#Medal)
    * [new Medal(props)](#new_Medal_new)
    * [.id](#Medal+id) : <code>Number</code>
    * [.name](#Medal+name) : <code>String</code>
    * [.description](#Medal+description) : <code>String</code>
    * [.icon](#Medal+icon) : <code>String</code>
    * [.value](#Medal+value) : <code>Number</code>
    * [.difficulty](#Medal+difficulty) : <code>Number</code>
    * [.secret](#Medal+secret) : <code>Boolean</code>
    * [.unlocked](#Medal+unlocked) : <code>Boolean</code>
    * [.unlock(callback, thisArg)](#Medal+unlock)

<a name="new_Medal_new"></a>

### new Medal(props)
Constructor


| Param | Type | Description |
| --- | --- | --- |
| props | <code>object</code> | An object of initial properties for this instance |
| props.id | <code>Number</code> | The numeric ID of the medal. |
| props.name | <code>String</code> | The name of the medal. |
| props.description | <code>String</code> | A short description of the medal. |
| props.icon | <code>String</code> | The URL for the medal's icon. |
| props.value | <code>Number</code> | The medal's point value. |
| props.difficulty | <code>Number</code> | The difficulty id of the medal. |
| props.secret | <code>Boolean</code> |  |
| props.unlocked | <code>Boolean</code> | This will only be set if a valid user session exists. |

<a name="Medal+id"></a>

### medal.id : <code>Number</code>
The numeric ID of the medal.

**Kind**: instance property of [<code>Medal</code>](#Medal)  
<a name="Medal+name"></a>

### medal.name : <code>String</code>
The name of the medal.

**Kind**: instance property of [<code>Medal</code>](#Medal)  
<a name="Medal+description"></a>

### medal.description : <code>String</code>
A short description of the medal.

**Kind**: instance property of [<code>Medal</code>](#Medal)  
<a name="Medal+icon"></a>

### medal.icon : <code>String</code>
The URL for the medal's icon.

**Kind**: instance property of [<code>Medal</code>](#Medal)  
<a name="Medal+value"></a>

### medal.value : <code>Number</code>
The medal's point value.

**Kind**: instance property of [<code>Medal</code>](#Medal)  
<a name="Medal+difficulty"></a>

### medal.difficulty : <code>Number</code>
The difficulty id of the medal.

**Kind**: instance property of [<code>Medal</code>](#Medal)  
<a name="Medal+secret"></a>

### medal.secret : <code>Boolean</code>
**Kind**: instance property of [<code>Medal</code>](#Medal)  
<a name="Medal+unlocked"></a>

### medal.unlocked : <code>Boolean</code>
This will only be set if a valid user session exists.

**Kind**: instance property of [<code>Medal</code>](#Medal)  
<a name="Medal+unlock"></a>

### medal.unlock(callback, thisArg)
Unlocks this medal, then fires a callback.

**Kind**: instance method of [<code>Medal</code>](#Medal)  

| Param | Type | Description |
| --- | --- | --- |
| callback | [<code>responseCallback</code>](#responseCallback) | An optional function to call when the medal is unlocked on the server. |
| thisArg | <code>object</code> | An optional object to use as 'this' in your callback function. |

<a name="responseCallback"></a>

## responseCallback : <code>function</code>
**Kind**: global typedef  

| Param | Type |
| --- | --- |
| serverResponse | <code>NewgroundsIO.objects.Response</code> | 

