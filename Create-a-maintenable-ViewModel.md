First we define the main global scope:

```javascript
var MyApp= MyApp || (MyApp= {});
```

Then we define the namespace of ViewModels:

```javascript
MyApp.ViewModels = MyApp.ViewModels || (MyApp.ViewModels = {});
```

Then the file.js of the ViewModel:

```javascript
(function (ViewModels, ko) {   // the global variable in input
  'use strict'

// ... implemented ViewModel

}(MyApp.ViewModels, ko)  // the gobal parameters```

