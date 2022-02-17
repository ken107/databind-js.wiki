Put your **binding expression** inside double curly braces and insert it in the text content of any element.
```html
<div>Hello, {{#user.name}}!</div>
```

A binding expression can contain one or more **binding sources**.  For example, the following expression contains two binding sources:
```html
<div>{{#user.lastName + ", " + #user.firstName}}</div>
```

A binding source is a data reference relative to _this_, so `#user.lastName` refers to `this.user.lastName`.  By default, _this_ refers to the window object.  When used inside a view template, _this_ refers to the view controller object (see bind-view).