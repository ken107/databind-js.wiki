To define custom directives, set `dataBinder.onDataBinding` to a function that will be called before each node is bound.  Inside this function you can process your custom directives by macro-expanding them into binding directives.  For example:

```javascript
dataBinder.onDataBinding = function(node) {
	//visibility
	var expr = node.getAttribute("xx-visible");
	if (expr) node.setAttribute("bind-statement-set-visibility", expr + " ? $(thisElem).fadeIn() : $(thisElem).fadeOut()");
	
	//calling a global function to do the job
	expr = node.getAttribute("xx-transform");
	if (expr) node.setAttribute("bind-statement-set-transform", "window.setTransform(thisElem, " + expr + ")");
	
	//conditional
	expr = node.getAttribute("xx-if");
	if (expr) node.setAttribute("bind-repeater-i", expr + " ? 1 : 0");
};
```
Here's the TodoList example completely using custom directives:

http://rawgit.com/ken107/kenna-js/master/examples/todolist3/todo.html