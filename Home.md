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
* rename* new
* renew

