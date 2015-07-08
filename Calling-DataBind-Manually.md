By default the dataBinder auto-binds the entire document as soon as it is ready, by calling:
```javascript
$(document).ready(function() {
	$(document.body).dataBind(window);
})
```

You can disable auto-binding `dataBinder.autoBind = false` and call dataBind manually:
```javascript
$(elem).dataBind(context);
```
where _context_ contains your data sources and is the value of `this` in your binding expressions.
