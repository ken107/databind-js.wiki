To define custom directives, set `dataBinder.onDataBinding` to a function that will be called before each node is bound.  Inside this function you can process your custom directives by macro-expanding them into binding directives.  For example:

```javascript
dataBinder.onDataBinding = function(node) {
	var expr = node.getAttribute("xx-value");
	if (expr) node.setAttribute("bind-statement-set-value", "thisElem.value = " + expr);
	
	expr = node.getAttribute("xx-visible");
	if (expr) node.setAttribute("bind-statement-set-visible", "$(thisElem).toggle(" + expr + ")");
	
	expr = node.getAttribute("xx-if");
	if (expr) node.setAttribute("bind-repeater-if", expr + " ? 1 : 0");
	
	//calling some function to do the work
	expr = node.getAttribute("xx-transform");
	if (expr) node.setAttribute("bind-statement-set-transform", "window.setTransform(thisElem, " + expr + ")");
};
```
For a full-fledged example, see the source of this TodoList:

https://rawgit.com/ken107/kenna-js/master/examples/todolist3/todo.html