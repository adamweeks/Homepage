---
title: "AngularJS Directive’s ‘Restrict’ Real World Guide"
slug: angularjs-directive-restrict-real-world-guide
date: 2014-09-05
description: "While trying to wrangle custom directives in AngularJS, I’ve found the restrict property a bit tough to understand even after reading the guide"
---

While trying to wrangle custom directives in AngularJS, I’ve found the **restrict** property a bit tough to understand even after reading the [guide](https://docs.angularjs.org/guide/directive):

> The `restrict` option is typically set to:
>
> - `'A'` – only matches attribute name
> - `'E'` – only matches element name
> - `'C'` – only matches class name
>
> These restrictions can all be combined as needed:
>
> - `'AEC'` – matches either attribute or element or class name

Here’s a real world example of each one in use. For these examples, we’ll define our directive as:

```

directive('exampleDirective', function(){
    return {
        restrict: 'A',
        template: 'This is an example directive',
    }
});
```

- restrict : ‘A’
- <div example-directive>
- [Plunker Example](http://plnkr.co/edit/mRWYx2BGXODYx4MjP3Jg?p=preview)
- restrict : ‘E’
- <example-directive>
- [Plunker Example](http://plnkr.co/edit/EyRI2EqMrL0iohdodSBI?p=preview)
- restrict : ‘C’
- <div class=”example-directive”>
- [Plunker Example](http://plnkr.co/edit/6WF5wZ0POaZXvAR6f0vv?p=preview)

Also notice that even though our directive is named ‘exampleDirective’, Angular converts it to ‘example-directive’ when compiling the html.
