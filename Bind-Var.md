Define a variable whose value is bound to an expression. The variable is available to binding statements declared on this element and all its descendants.

```html
<div bind-repeater-i="#todos.length"
	bind-var-item="#todos[#i]"
	bind-var-status="#todos[#i].done ? 'completed' : 'active'">
	{{#item.text}} is {{#status}}
</div>
```

> _Note_: Variables declared on the same element cannot reference each other (because HTML attributes are unordered). Therefore, we added a `bind-var2-` directive for this special case. Variables defined with `bind-var2-` can reference those defined by `bind-var-` on the same element.