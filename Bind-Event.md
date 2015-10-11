The bind-event directive is the databinding equivalent of inline event handlers.  Instead of _onclick_, you use _bind-event-click_.

```html
<div bind-repeater-i="#todos.length">
    <input type="checkbox"
           bind-event-change="#todos[#i].done = thisElem.checked" />
    <span>{{#todos[#i].text}}</span>
    <input type="button" value="Delete"
           bind-event-click="#todos.splice(#i,1); doSomethingElse(event)" />
</div>
```

http://jsfiddle.net/wcoczs50/1/