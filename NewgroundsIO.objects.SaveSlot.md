## Classes

<dl>
<dt><a href="#SaveSlot">SaveSlot</a></dt>
<dd><p>Contains information about a CloudSave slot.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#getDataCallback">getDataCallback</a> : <code>function</code></dt>
<dd></dd>
<dt><a href="#responseCallback">responseCallback</a> : <code>function</code></dt>
<dd></dd>
</dl>

<a name="SaveSlot"></a>

## SaveSlot
Contains information about a CloudSave slot.

**Kind**: global class  

* [SaveSlot](#SaveSlot)
    * [new SaveSlot(props)](#new_SaveSlot_new)
    * [.id](#SaveSlot+id) : <code>Number</code>
    * [.size](#SaveSlot+size) : <code>Number</code>
    * [.datetime](#SaveSlot+datetime) : <code>String</code>
    * [.timestamp](#SaveSlot+timestamp) : <code>Number</code>
    * [.url](#SaveSlot+url) : <code>String</code>
    * [.hasData](#SaveSlot+hasData)
    * [.getData(callback, thisArg)](#SaveSlot+getData)
    * [.setData(data, callback, thisArg)](#SaveSlot+setData)
    * [.clearData(callback, thisArg)](#SaveSlot+clearData)
    * [.getDate()](#SaveSlot+getDate) ⇒ <code>Date</code>

<a name="new_SaveSlot_new"></a>

### new SaveSlot(props)
Constructor


| Param | Type | Description |
| --- | --- | --- |
| props | <code>object</code> | An object of initial properties for this instance |
| props.id | <code>Number</code> | The slot number. |
| props.size | <code>Number</code> | The size of the save data in bytes. |
| props.datetime | <code>String</code> | A date and time (in ISO 8601 format) representing when this slot was last saved. |
| props.timestamp | <code>Number</code> | A unix timestamp representing when this slot was last saved. |
| props.url | <code>String</code> | The URL containing the actual save data for this slot, or null if this slot has no data. |

<a name="SaveSlot+id"></a>

### saveSlot.id : <code>Number</code>
The slot number.

**Kind**: instance property of [<code>SaveSlot</code>](#SaveSlot)  
<a name="SaveSlot+size"></a>

### saveSlot.size : <code>Number</code>
The size of the save data in bytes.

**Kind**: instance property of [<code>SaveSlot</code>](#SaveSlot)  
<a name="SaveSlot+datetime"></a>

### saveSlot.datetime : <code>String</code>
A date and time (in ISO 8601 format) representing when this slot was last saved.

**Kind**: instance property of [<code>SaveSlot</code>](#SaveSlot)  
<a name="SaveSlot+timestamp"></a>

### saveSlot.timestamp : <code>Number</code>
A unix timestamp representing when this slot was last saved.

**Kind**: instance property of [<code>SaveSlot</code>](#SaveSlot)  
<a name="SaveSlot+url"></a>

### saveSlot.url : <code>String</code>
The URL containing the actual save data for this slot, or null if this slot has no data.

**Kind**: instance property of [<code>SaveSlot</code>](#SaveSlot)  
<a name="SaveSlot+hasData"></a>

### saveSlot.hasData
This will be true if this save slot has any saved data.

**Kind**: instance property of [<code>SaveSlot</code>](#SaveSlot)  
<a name="SaveSlot+getData"></a>

### saveSlot.getData(callback, thisArg)
Loads the save file for this slot then passes its contents to a callback function.

**Kind**: instance method of [<code>SaveSlot</code>](#SaveSlot)  

| Param | Type | Description |
| --- | --- | --- |
| callback | [<code>getDataCallback</code>](#getDataCallback) | A function to call when your data is loaded. |
| thisArg | <code>object</code> | An optional object to use as 'this' in your callback function. |

<a name="SaveSlot+setData"></a>

### saveSlot.setData(data, callback, thisArg)
Unlocks this medal, then fires a callback.

**Kind**: instance method of [<code>SaveSlot</code>](#SaveSlot)  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>string</code> | The data, in a serialized string, you want to save. |
| callback | [<code>responseCallback</code>](#responseCallback) | An optional function to call when the data is saved on the server. |
| thisArg | <code>object</code> | An optional object to use as 'this' in your callback function. |

<a name="SaveSlot+clearData"></a>

### saveSlot.clearData(callback, thisArg)
Clears all data from this slot, then fires a callback

**Kind**: instance method of [<code>SaveSlot</code>](#SaveSlot)  

| Param | Type | Description |
| --- | --- | --- |
| callback | [<code>responseCallback</code>](#responseCallback) | An optional function to call when the data is cleared from the server. |
| thisArg | <code>object</code> | An optional object to use as 'this' in your callback function. |

<a name="SaveSlot+getDate"></a>

### saveSlot.getDate() ⇒ <code>Date</code>
Gets the date this slot was last updated.

**Kind**: instance method of [<code>SaveSlot</code>](#SaveSlot)  
<a name="getDataCallback"></a>

## getDataCallback : <code>function</code>
**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>string</code> | The data loaded from the server |

<a name="responseCallback"></a>

## responseCallback : <code>function</code>
**Kind**: global typedef  

| Param | Type |
| --- | --- |
| serverResponse | <code>NewgroundsIO.objects.Response</code> | 

