<a name="BaseObject"></a>

## BaseObject
The base object all models will use

**Kind**: global class  

* [BaseObject](#BaseObject)
    * [new BaseObject()](#new_BaseObject_new)
    * [.type](#BaseObject+type) : <code>string</code>
    * [.isValid()](#BaseObject+isValid) ⇒ <code>boolean</code>
    * [.setCore(core)](#BaseObject+setCore)
    * [.toJSON()](#BaseObject+toJSON) ⇒ <code>object</code>
    * [.toSecureJSON()](#BaseObject+toSecureJSON) ⇒ <code>string</code>

<a name="new_BaseObject_new"></a>

### new BaseObject()
Creates a new BaseObject

<a name="BaseObject+type"></a>

### baseObject.type : <code>string</code>
Used to tell serialization that this is an object model.

**Kind**: instance property of [<code>BaseObject</code>](#BaseObject)  
<a name="BaseObject+isValid"></a>

### baseObject.isValid() ⇒ <code>boolean</code>
Returns true if all required properties are set.

**Kind**: instance method of [<code>BaseObject</code>](#BaseObject)  
<a name="BaseObject+setCore"></a>

### baseObject.setCore(core)
Recursively links a core instance.

**Kind**: instance method of [<code>BaseObject</code>](#BaseObject)  

| Param | Type |
| --- | --- |
| core | <code>NewgroundsIO</code> | 

<a name="BaseObject+toJSON"></a>

### baseObject.toJSON() ⇒ <code>object</code>
Returns an object suitable for serializing to a JSON string.

**Kind**: instance method of [<code>BaseObject</code>](#BaseObject)  
<a name="BaseObject+toSecureJSON"></a>

### baseObject.toSecureJSON() ⇒ <code>string</code>
Serializes this object to an encrypted JSON string

**Kind**: instance method of [<code>BaseObject</code>](#BaseObject)  
