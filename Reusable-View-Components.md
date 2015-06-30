In general a view component (or simply _view_) is a template backed by a class that acts as its controller/code-behind.  There are different ways to implement view components, the following is just one way.  Suppose your templates and controllers are defined in components.html and components.js:
```html
//components.html
<div data-class="TodoList">
	<div bind-repeater-i="#todos.length"
		bind-template="TodoItem"
		bind-param-text="#todos[#i].text"
		bind-event-delete-item="this.deleteItem(#i)" />
</div>
<div data-class="TodoItem">
	{{#text}}
	<div bind-template="DeleteButton" bind-event-click="this.onDelete()" />
</div>
<div data-class="DeleteButton">
</div>
```

```javascript
//components.js
function TodoList(elem, data) {
	this.deleteItem = function(index) {
		data.todos.splice(index,1);
	}
}
function TodoItem(elem, data) {
	this.onDelete = function() {
		$(elem).triggerHandler('delete-item');
	}
}
function DeleteButton(elem, data) {
}
```

Then you can load your components as follows.  As you load each template, you add a _bind-context_ directive that instantiates the controller and set it as the context (`this`) of the template.
```javascript
//load components
dataBinder.templateInheritsData = false;
dataBinder.autoBind = false;
$("<div/>").load("components.html", function() {
	$(this).children().each(function() {
		var className = this.getAttribute("data-class");
		if (className) {
			this.setAttribute("bind-context", "new " + className + "(thisElem, data)");
			dataBinder.templates[className] = this;
		}
	});
	dataBinder.autoBind = true;
});
```

The `templateInheritsData` config is true by default, which means templates inherit all data from its parent.  If set to false, no data is inherited, any data used by the template has to be passed in using the _bind-param_ directive.  Reusable components should require all parameters to be explicitly passed in, hence we set it to false.

http://rawgit.com/ken107/kenna-js/master/examples/todolist2/todo.html
