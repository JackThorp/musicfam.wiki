View the Ractive pages at [ractivejs.org](http://www.ractivejs.org)

## Decorators
Decorators are the Ractive equivalent of directives. A decorator is a function that can be used to manipulate the DOM dynamically. Decorators can be attached to HTML elements by adding the decorator name (and any additional arguments) as an attribute, like so: <span decorator='tooltip:This is a tooltip'>.

Decorator functions must be registered with Ractive and must return a teardown function to explicitly state behaviour if the DOM element is removed. The decorator function itself takes two arguments; the DOM element, and extra arguments (which can be specified using a colon in the attributes value).

It is recommended that any variables used in your decorator such as class names, element names, offsets etc are defined and used as properties of the function. e.g tooltipDecorator = function(node, content){...}; tooltipDecorator.classname="short-word";

### Decorators in playlist.js
Decorators are used to initialise and teardown forms with parsley form validation. Read the commented decorator at [webclient/src/js/services/parsley-decorator](https://github.com/JackThorp/playlist.js/blob/master/web-client/src/js/services/parsley-decorator.es6) 