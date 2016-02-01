#Results List
The Results List can be added via HTML or programatically with JavaScript.

###HTML
To add a Search Box to your Web application through HTML simply add the following -
```html
<sense-search-input id="myInput"></sense-search-input>
```
You will need to specify an Id which should be unique. On page load this element will be transformed into standard block of HTML and an Object Reference will be added to the **senseSearch.inputs** Object. To access the Object you can reference it as follows - 
``` javascript
var myInput = senseSearch.inputs["myInput"];   //"myInput" is the Id we used above
```
###Programatically
To create a Search Box programatically you can call _new SenseSearchInput()_. The method accepts a single parameter -

**id** - A unique identifier for the Object/Element

The method returns an object with the following properties - 

**element** - An element which can be added to the DOM
**object** - A reference to the new Sense Search Input

You then need to call the .attach() method of the new Input to attach it to the senseSearch object. This method accepts a single parameter -
* `options` - A JSON object containing any additional configuration options you wish to specify
  * `mode` - (String) 'associations' or 'simple'. Used to determine the behaviour of the Search Box. Defaults to 'associations'.
  * `searchFields` - (String) An array of values used to control which fields are searched. Defaults to all fields.
  * `suggestFields` - (String) An array of values used to control which fields are included in suggestions. Defaults to all fields.

Example:
``` javascript
var config = {
   host: "localhost",
   port: "4848",
   app: "Executive Dashboard"
};

var myInput = new SenseSearchInput("myInput");
document.getElementsByTagName("body")[0].appendChild(myInput.element);
senseSearch.connect(config, function(){
   myInput.object.attach();
});
```