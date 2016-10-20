First of all, the file **script.js**.
We have this namespaces:

```javascript
var MyApp = MyApp || (MyApp = {});

MyApp.ViewModels = MyApp.ViewModels || (MyApp.ViewModels = {});
```

Now we build a ViewModel in **MyApp.ViewModels** scope:

```javascript
(function(ViewModels, ko) {
    'use strict'
    
    MyApp.ViewModels.myVM = function () {
        var self = this;
        
        self.field = ko.observable("Title Page");
        self.inButton = ko.observable("internalFunction");
        self.outButton = ko.observable("externalFunction");
        
        self.internalFunction = function () {
            console.log("interalFunction called");
        };
    };
    
    // alternative way for define function
    
    MyApp.ViewModels.myVM.externalFunction = function () {
        console.log("anotherFunction called");
    };
    
})(MyApp.ViewModels, ko);
```

Now we see how to data-bind this:

```html
<head>
  <script type="text/javascript" src="js/script.js"></script>
</head>

<body>
<div id="content">       
  <h1 id="title" data-bind="text: field"></h1>

  <input id="btn" type="button" data-bind="value: inButton, click: internalFunction">
  <input id="btn2" type="button" data-bind="value: outButton, click: MyApp.ViewModels.myVM.externalFunction"> 

</div>

<script>
  ko.applyBindings(new MyApp.ViewModels.myVM);
</script>
</body>
```