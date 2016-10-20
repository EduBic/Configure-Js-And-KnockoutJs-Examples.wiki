First we define the main global scope:
`var MyApp= MyApp|| (MyApp= {});`

Then we define the namespace of ViewModels:
`MyApp.ViewModels = MyApp.ViewModels || (MyApp.ViewModels = {});`

Then the file.js of the ViewModel:
```javascript
(function (ViewModels, ko) {   // the global variable in input
  'use strict'

// ... implemented ViewModel

}(MyApp.ViewModels, ko)  // the gobal parameters```

```javascript
var s = "JavaScript syntax highlighting";
alert(s);
```

