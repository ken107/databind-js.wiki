By default the dataBinder auto-binds the entire document as soon as it is ready, by calling:
```javascript
dataBinder.dataBind(document.body, window);
```

You can disable auto-binding with `dataBinder.autoBind = false` and call dataBind manually:
```javascript
dataBinder.dataBind(elem, context);
```
where _context_ is the value of `this` in your binding expressions, and contains your data binding sources.
