<a name="BaseComponent"></a>

## BaseComponent
The base object all models will use

**Kind**: global class  

* [BaseComponent](#BaseComponent)
    * [new BaseComponent()](#new_BaseComponent_new)
    * [.host](#BaseComponent+host) : <code>string</code>
    * [.echo](#BaseComponent+echo) : <code>string</code>

<a name="new_BaseComponent_new"></a>

### new BaseComponent()
Creates a new BaseComponent

<a name="BaseComponent+host"></a>

### baseComponent.host : <code>string</code>
Many components need to pass the hosting website (or indicator this is a standalone app).

**Kind**: instance property of [<code>BaseComponent</code>](#BaseComponent)  
<a name="BaseComponent+echo"></a>

### baseComponent.echo : <code>string</code>
All components have an optional echo property that will return the same value in a server response.

**Kind**: instance property of [<code>BaseComponent</code>](#BaseComponent)  
