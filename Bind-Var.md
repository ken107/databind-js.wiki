Define a variable whose value is bound to an expression.
```html
<div bind-repeater-i="#todos.length"
	bind-var-item="#todos[#i]"
	bind-var-status="#todos[#i].done ? 'completed' : 'active'">
	{{#item.text}} is {{#status}}
</div>
```

##### ADVANCED
The expression can refer to the variable being defined using `thisVar`.  This is particularly useful when the variable's value need to be loaded asynchronously.  For example:
```html
<div bind-var-user-info="loadUserInfo(#userId, function(result) {thisVar.set(result)})"></div>
```