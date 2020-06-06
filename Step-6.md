### [[Previous Step|Step 5]]

# Navigation (src/dashboard/navigation.tsx)

### Properties

* formUrl - The new form url, which will be used by the "New Item" button click event
* onSearch - The search event which will be linked to the navbar search textbox

```ts
// Navigation Properties
interface INavigationProps {
    formUrl: string;
    onSearch: (value: string) => void;
}
```

### Render

- NavBar
  - Reference the [Bootstrap documentation](https://getbootstrap.com/docs/4.4/components/navbar/) for details of the navbar component.
  - Branding
    - Set the navigation title to "Dashboard"
  - Links
    - New Item - This will display a new item form
    - Reports - This is just a placeholder
    - Administration - This is just a placeholder
    - Help
      - Create a dropdown list
      - We will use # as the href, since this is just a placeholder
      - Configure the click event to display the page in a modal popup
  - Search
    - Hide the search button
    - Define the onChange and onSearch event

```tsx
import * as React from "react";
import { Helper, SPTypes } from "gd-sprest-bs";
import { Components, Navbar } from "gd-sprest-bsx";

/**
 * Navigation
 */
export class Navigation extends React.Component<INavigationProps> {
    // Renders the filter
    render() {
        return (
            <Navbar
                brand="Dashboard"
                type={Components.NavbarTypes.Primary}
                searchBox={{
                    hideButton: true,
                    onChange: value => {
                        // Execute the search event
                        this.props.onSearch(value);
                    },
                    onSearch: value => {
                        // Execute the search event
                        this.props.onSearch(value);
                    }
                }}
                items={[
                    {
                        text: "New Item",
                        onClick: () => {
                            // Display a new item form
                            Helper.SP.ModalDialog.showModalDialog({
                                title: "New Item",
                                url: this.props.formUrl,
                                dialogReturnValueCallback: result => {
                                    // See if an item was created
                                    if (result == SPTypes.ModalDialogResult.OK) {
                                        // Refresh the page
                                        document.location.reload();
                                    }
                                }
                            });
                        }
                    },
                    {
                        text: "Reports",
                        onClick: () => { }
                    },
                    {
                        text: "Administration",
                        onClick: () => { }
                    },
                    {
                        text: "Help",
                        items: [
                            {
                                text: "Common Questions",
                                href: "#"
                            },
                            {
                                text: "How To",
                                href: "#"
                            },
                            {
                                text: "Contact",
                                href: "#"
                            }
                        ],
                        onClick: (item, ev) => {
                            // Prevent postback
                            ev.preventDefault();

                            // Display the page in a modal
                            Helper.SP.ModalDialog.showModalDialog({
                                showMaximized: true,
                                title: item.text,
                                url: item.href
                            });
                        }
                    }
                ]}
            />
        );
    }
}
```

### [[Next Step|Step 7]]