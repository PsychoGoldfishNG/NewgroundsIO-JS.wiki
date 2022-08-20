<a name="BaseResult"></a>

## BaseResult
The base object all models will use

**Kind**: global class  

* [BaseResult](#BaseResult)
    * [new BaseResult()](#new_BaseResult_new)
    * [.echo](#BaseResult+echo) : <code>string</code>
    * [.error](#BaseResult+error) : <code>NewgroundsIO.objects.Error</code>
    * [.success](#BaseResult+success) : <code>boolean</code>
    * [.component()](#BaseResult+component) : <code>string</code>

<a name="new_BaseResult_new"></a>

### new BaseResult()
Creates a new BaseResult

<a name="BaseResult+echo"></a>

### baseResult.echo : <code>string</code>
All components can send an echo string. They will be returned in this property.

**Kind**: instance property of [<code>BaseResult</code>](#BaseResult)  
<a name="BaseResult+error"></a>

### baseResult.error : <code>NewgroundsIO.objects.Error</code>
If there was an error with the component, this will be an Error object.

**Kind**: instance property of [<code>BaseResult</code>](#BaseResult)  
<a name="BaseResult+success"></a>

### baseResult.success : <code>boolean</code>
If the component was successful, this will be true. If not, you can check the error property for details.

**Kind**: instance property of [<code>BaseResult</code>](#BaseResult)  
<a name="BaseResult+component"></a>

### baseResult.component() : <code>string</code>
The name of the component that was called to yield this result.

**Kind**: instance method of [<code>BaseResult</code>](#BaseResult)  
