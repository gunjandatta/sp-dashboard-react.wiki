### [[Previous Step|Step 6]]

# Filter (src/dashboard/filter.tsx)

### Properties

* onFilter - The filter event which will be linked to checkbox group change event

```tsx
// Filter Properties
interface IFilterProps {
    onFilter: (value: string) => void;
}
```

### Render

- Card
  - Reference the [Bootstrap documentation](https://getbootstrap.com/docs/4.4/components/card/) for details of the card component.
  - Render within a card to give an outline to the filter
- Checkbox
  - Reference the [Bootstrap documentation](https://getbootstrap.com/docs/4.4/components/forms/#checkboxes-and-radios) for details of the checkbox component.
  - Set the "Inline" property to render them as a row
  - Create items for each choice defined in the ```src/cfg.ts``` file for the ```Status``` field
  - Set the type to be a ```Switch```
  - Set the ```onChange``` event to call this filter's change event in its properties

```tsx
import * as React from "react";
import { Card, CheckboxGroup, Components } from "gd-sprest-bsx";

/**
 * Filter
 */
export class Filter extends React.Component<IFilterProps> {
    // Renders the filter
    render() {
        return (
            <Card
                body={[
                    {
                        content: <CheckboxGroup
                            isInline={true}
                            type={Components.CheckboxGroupTypes.Switch}
                            items={[
                                { label: "Draft" },
                                { label: "Submitted" },
                                { label: "Rejected" },
                                { label: "Pending Approval" },
                                { label: "Approved" },
                                { label: "Archived" }
                            ]}
                            onChange={(item: Components.ICheckboxGroupItem) => {
                                // Call the change event
                                this.props.onFilter(item ? item.label : "");
                            }}
                        />
                    }
                ]}
            />
        );
    }
}
```

### [[Next Step|Step 8]]