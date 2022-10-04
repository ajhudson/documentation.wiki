# Tips

When using the `children` prop, it can either be a single element or it could be children. In the receiving component, we use a method to convert all children to an array:

```
import React, { useState } from "react";

export const SomeComponent = ({ children, otherProp }) => {
    const elements = React.Children.toArray(children);
    const firstElement = elements[0];

    if (React.isValidElement(firstElement)) {
        const clonedElement = React.cloneElement(firstElement, { otherProp });
        // do stuff with the element
    }
};

```
