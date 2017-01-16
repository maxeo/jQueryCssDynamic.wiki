# Usage

## Base
With CssDynamic you can add properties like standard css method of jQuery

**Syntax:**
````javascript
//jQuery standard
$(element).css(property,value)
//jQuery dynamic
$(element).cssDynamic(property,value)
````
You can also pass an object like new standard of jQuery

**Syntax:**
````javascript
//jQuery standard
$(element).css({
   property1:value1,
   property1:value1
})
//jQuery dynamic
$(element).cssDynamic({
   property1:value1,
   property1:value1
})
````
Next parameter is the action that you're going to do (default is `add`). The actions can be:
* add
* new
* remove
* rename
* renew

## Add
You can add a new roule to an existing stylesheet (you can use the follow parameter to select it).
If it doesn't exist create it
**Exemple:**
````javascript
$('.myClass').cssDynamic('color','#DDD','add', 'idStylesheet')

//another use

$('.myClass').cssDynamic({
   'color':'#DDD',
   'font-weight':'bold'
},'add', 'idStylesheet')

//or

$('.myClass').cssDynamic('color','#DDD')
/* `add` like action and `cssDynamic` like id of stylesheet are default parameters */

````

