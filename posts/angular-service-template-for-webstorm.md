---
title: "Angular Service Template for Webstorm"
slug: angular-service-template-for-webstorm
date: 2015-09-29
description: "In keeping with my previous posts about my Webstorm templates, this is my template for creating a new Angular Service."
---

In keeping with my previous posts about my Webstorm templates, this is my template for creating a new Angular Service.

```javascript
(function() {
    'use strict';
 
    angular.module('${moduleName}', [])
        .service('${serviceName}', [${serviceName}]);

    function ${serviceName}() {
        var service = this;
    }
})();
```

[View this gist on GitHub](https://gist.github.com/adamweeks/f048647cd8e07cbc68d4#file-servicetemplate-js)

Previous Posts:

- [Directive Template](/blog/angular-directive-template-for-webstorm/)
- [Directive Unit Test Template](/blog/angular-directive-unit-test-template-for-webstorm/)
