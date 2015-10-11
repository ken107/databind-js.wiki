Put your binding expression inside double curly braces and use it in the content of any HTML element.
```html
<div>Hello, {{#user.name}}!</div>
```

A __binding expression__ may contain one or more __binding sources__.  For example, the following binding expression contains two binding sources.
```html
<div>{{#user.lastName + ", " + #user.firstName}}</div>
```

A __binding source__ is a data reference relative to _this_, so `#user.lastName` refers to `this.user.lastName`.  By default, _this_ refers to the window object.  When used inside a view template, _this_ refers to the view's controller (see bind-view).