By default the dataBinder auto-binds the entire document as soon as it is ready, by calling:
```javascript
$(document).ready(function() {
	$(document.body).dataBind(window, window);
})
```

You can disable auto-binding `dataBinder.autoBind = false` and call dataBind manually.  The method signature is:
```javascript
$(elem).dataBind(data, context);
```
where:
* _data_ is an object containing your binding sources
* _context_ is the value of the `this` keyword in your binding expressions
