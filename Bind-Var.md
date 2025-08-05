Define a variable whose value is bound to an expression. The variable is available to binding statements declared on this element and all its descendants.

```html
<div bind-repeater-i="#todos.length"
	bind-var-item="#todos[#i]"
	bind-var-status="#todos[#i].done ? 'completed' : 'active'">
	{{#item.text}} is {{#status}}
</div>
```

> Note: Variables declared on the same element cannot refer to each other (because HTML attributes are unordered). Therefore, we added a special `bind-var0-` directive that will be processed before `bind-var-`. When you find yourself needing to declare variables that depend on other variables on the same element, use `bind-var0-`.