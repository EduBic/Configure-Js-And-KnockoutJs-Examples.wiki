First we define the main global scope:

```javascript
var MyApp = MyApp || (MyApp = {});
```

Then we define the namespace of ViewModels:

```javascript
MyApp.ViewModels = MyApp.ViewModels || (MyApp.ViewModels = {});
```

Then the file.js of the ViewModel:

```javascript
(function (ViewModels, ko) {   // global variables in input
  'use strict'
  
  ViewModels.MyViewModel = function () {   // ViewModels stay for MyApp.ViewModels
    // ... implemented ViewModel
  };

}(MyApp.ViewModels, ko)  // gobal parameters
```

