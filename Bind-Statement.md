Use this directive to manipulate the DOM when your data changes.  For example:

```html
<!-- set visibility -->
<div bind-statement-1="thisElem.style.display = (#x ? 'block' : 'none')"></div>

<!-- style -->
<span bind-statement-1="thisElem.style.fontWeight = (#x ? 'bold' : 'normal')"></span>

<!-- toggle class -->
<div bind-statement-1="$(thisElem).toggleClass('active', #x)"></div>

<!-- change image src -->
<img bind-statement-1="thisElem.src = (#x ? 'checked.png' : 'unchecked.png')" />

<!-- set values of form elements -->
<input type="text" bind-statement-1="thisElem.value = #x" />
<input type="checkbox" bind-statement-1="thisElem.checked = #x" />

<!-- combined example -->
<div bind-repeater-i="#todos.length"
	bind-statement-1="thisElem.style.display = (#todos[#i].done && #hideInactive ? 'none' : 'block')"
	bind-statement-2="thisElem.style.textDecoration = (#todos[#i].done ? 'line-through' : '')"
	bind-statement-3="thisElem.className = (#i%2 == 0 ? 'even-row' : 'odd-row')">
	{{#todos[#i].text}}
</div>
```

Note the statement-_id_ can be any string, it is there only to make the attribute name unique, as required by HTML.  You may want to use a descriptive string as the _id_, for example: `bind-statement-hide-inactive` or `bind-statement-strike-done`.