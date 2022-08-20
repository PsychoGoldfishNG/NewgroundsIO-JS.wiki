<a name="BaseComponent"></a>

## BaseComponent
The base object all models will use

**Kind**: global class  

* [BaseComponent](#BaseComponent)
    * [new BaseComponent()](#new_BaseComponent_new)
    * [.host](#BaseComponent+host)
    * [.echo](#BaseComponent+echo)

<a name="new_BaseComponent_new"></a>

### new BaseComponent()
Creates a new BaseComponent

<a name="BaseComponent+host"></a>

### baseComponent.host
Many components need to pass the hosting website (or indicator this is a standalone app).
type {string}

**Kind**: instance property of [<code>BaseComponent</code>](#BaseComponent)  
<a name="BaseComponent+echo"></a>

### baseComponent.echo
All components have an optional echo property that will return the same value in a server response.
type {string}

**Kind**: instance property of [<code>BaseComponent</code>](#BaseComponent)  
