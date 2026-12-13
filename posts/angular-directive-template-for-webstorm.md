---
title: "Angular Directive Template for WebStorm"
slug: angular-directive-template-for-webstorm
date: 2015-06-11
description: "If you’re like me, you find yourself rewriting a lot of boilerplate code with Angular. Especially when creating new files."
---

If you’re like me, you find yourself rewriting a lot of boilerplate code with Angular. Especially when creating new files. I just started using [templates](https://www.jetbrains.com/webstorm/help/creating-and-editing-live-templates.html) in WebStorm and it is quite the time saver!

Here’s my first one I use for creating a new directive. This utilizes the `bindToController` feature of directives for Angular 1.3+.

```javascript
(function() {
    'use strict';

    angular
        .module('${moduleName}')
        .controller('${controllerName}', [${controllerName}])
        .directive('${directiveName}', [${directiveName}]);
 
    function ${controllerName}() {
        var vm = this;
 
        vm.activate = function() {
 
        };
 
        vm.activate();
    }
 
    function ${directiveName}() {
        return {
            restrict:         'E',
            scope:            {},
            templateUrl:      '',
            controller:       '${controllerName}',
            controllerAs:     'vm',
            bindToController: true,            
        };
    }
})();
```

[View this gist on GitHub](https://gist.github.com/adamweeks/89940a6ad928554eb246#file-directivetemplate-js)

Take this code and create a new template with it in WebStorm by going to Preferences, Editor, File and Code Templates, then hitting the “+” button.

Once the template is in Webstorm, you can see it in the new file window:

![Screenshot 2015-06-11 15.09.44](/images/archive/2015-06-screenshot-2015-06-11-15-09-44.png)

You’ll then be prompted to fill out all of the variables:

![Screenshot 2015-06-11 15.10.45](/images/archive/2015-06-screenshot-2015-06-11-15-10-45.png)

Hope this saves some time!

P.S. For you Sublime Text users, you can use this as a ‘trigger’ as well for use in new files!
