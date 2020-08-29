### [[Previous Step|Step 3]]

# Main File (src/index.tsx)

- We will need to configure the datatables.net library
   - Reference [this blog post](https://dattabase.com/blog/typescript-and-datatables.net) for additional details
- Define the global variable for this solution to make the configuration available
- Get the element referenced in ```assets/index.html``` and render the dashboard to it

```tsx
import * as React from "react";
import { render } from "react-dom";
import { Configuration } from "./cfg";
import { Dashboard } from "./dashboard";
import Strings from "./strings";

// Import the datatables.net library
import "jquery";
import "datatables.net";
import "datatables.net-bs4";

// Create the global variable for this solution
window[Strings.GlobalVariable] = {
    Configuration
}

// Get the main element to render the solution to
let el = document.getElementById(Strings.AppElementId);
if (el) {
    // Initialize the dashboard
    render(<Dashboard />, el);
} else {
    // Log
    console.log("[" + Strings.ProjectName + "] Error finding the element with id '" + Strings.AppElementId + "'");
}
```

### [[Next Step|Step 5]]