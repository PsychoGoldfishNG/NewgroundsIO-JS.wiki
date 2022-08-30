<a name="Execute"></a>

## Execute
Contains all the information needed to execute an API component.

**Kind**: global class  

* [Execute](#Execute)
    * [new Execute(props)](#new_Execute_new)
    * [.component](#Execute+component) : <code>String</code>
    * [.parameters](#Execute+parameters) : <code>Object</code> \| <code>Array.&lt;Object&gt;</code>
    * [.secure](#Execute+secure) : <code>String</code>
    * [.echo](#Execute+echo) : <code>mixed</code>
    * [.setComponent(component)](#Execute+setComponent)
    * [.isValid()](#Execute+isValid) ⇒ <code>Boolean</code>
    * [.toJSON()](#Execute+toJSON) ⇒ <code>object</code>

<a name="new_Execute_new"></a>

### new Execute(props)
Constructor


| Param | Type | Description |
| --- | --- | --- |
| props | <code>object</code> | An object of initial properties for this instance |
| props.component | <code>String</code> | The name of the component you want to call, ie 'App.connect'. |
| props.parameters | <code>Object</code> \| <code>Array.&lt;Object&gt;</code> | An object of parameters you want to pass to the component. |
| props.secure | <code>String</code> | A an encrypted NewgroundsIO.objects.Execute object or array of NewgroundsIO.objects.Execute objects. |
| props.echo | <code>mixed</code> | An optional value that will be returned, verbatim, in the NewgroundsIO.objects.Result object. |

<a name="Execute+component"></a>

### execute.component : <code>String</code>
The name of the component you want to call, ie 'App.connect'.

**Kind**: instance property of [<code>Execute</code>](#Execute)  
<a name="Execute+parameters"></a>

### execute.parameters : <code>Object</code> \| <code>Array.&lt;Object&gt;</code>
An object of parameters you want to pass to the component.

**Kind**: instance property of [<code>Execute</code>](#Execute)  
<a name="Execute+secure"></a>

### execute.secure : <code>String</code>
A an encrypted NewgroundsIO.objects.Execute object or array of NewgroundsIO.objects.Execute objects.

**Kind**: instance property of [<code>Execute</code>](#Execute)  
<a name="Execute+echo"></a>

### execute.echo : <code>mixed</code>
An optional value that will be returned, verbatim, in the NewgroundsIO.objects.Result object.

**Kind**: instance property of [<code>Execute</code>](#Execute)  
<a name="Execute+setComponent"></a>

### execute.setComponent(component)
Set a component object to execute

**Kind**: instance method of [<code>Execute</code>](#Execute)  

| Param | Type | Description |
| --- | --- | --- |
| component | <code>NewgroundsIO.BaseComponent</code> | Any NGIO component object |

<a name="Execute+isValid"></a>

### execute.isValid() ⇒ <code>Boolean</code>
Validate this object (overrides default valdator)

**Kind**: instance method of [<code>Execute</code>](#Execute)  
<a name="Execute+toJSON"></a>

### execute.toJSON() ⇒ <code>object</code>
Override the default toJSON handler and use encryption on components that require it

**Kind**: instance method of [<code>Execute</code>](#Execute)  
**Returns**: <code>object</code> - A native JS object that can be converted to a JSON string  
