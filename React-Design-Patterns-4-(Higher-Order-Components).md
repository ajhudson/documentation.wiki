# 4. Higher Order Components

Higher Order Components  \(or HOC for short\) are components that return another component instead of JSX. 

They are used for:

 \- Sharing complex behaviour between multiple components \(similar to container components\)

 \- Adding extra functionality to existing components

---

## Example 1: Loading a User from an API

In a previous example, we used container components to separate components which retrieved data from an API, and components which were only responsible for presentation.

HOCs can achieve the same way but with a different style of coding. As a convention, all HOCs are named with the suffix of \`with\`. Here is an example of a HOC which gets data from an API which returns a user:

```
import React, { useState, useEffect } from 'react'; 
import axios from 'axios'; 
export const withUser = (Component, userId) => { 
	return props => { 
		const [user, setUser] = useState(null); 
		useEffect(() => { 
			(async () => { 
				const response = await axios.get(`/users/${userId}`); 
				setUser(response.data); 
			})(); 
		}, []); 
		return <Component {...props} user={user} /> 
	} 
}
```

It's a little confusing to understand what is happening at first. Firstly we can see two props being passed into the component: \`Component\` is the component which has been wrapped, and `userId` is just a normal prop representing a numeric value.

Here we are returning a function where the argument being passed into the function are the `props`. This is what the `return props => {...}` means.

In the return statement, again we can see `props`. But here, we are returning the `Component` we passed in, and we are using the spread operator to apply the props onto the component. 

Then, we can see something extra: `user={user}`.  We have added an extra prop where we are padding in a user object.

We can then use the HOC as follows:

```
import UserInfo from './UserInfo';

const UserInfoWithLoader = withUser(UserInfo, 1);

function App() { 
    return ( 
        <div> 
            <UserInfoWithLoader /> 
        </div> 
    ) 
}
```

Here we a component to get data from the API which wraps around a component to display the information.

---

## Example 2: Example 2: Access Rights \(with Typescript\)

For a real world example, take a look at the `withAccessRights` HOC. This component will check to see if a user is allowed to view a component or not. 

If they are, they can view the component: 

![image](https://user-images.githubusercontent.com/15981649/193929630-2b895f7c-0b0d-42d1-ad05-3ee873e7583d.png)

otherwise they are given a message that they do not have permission to see the component:

![image](https://user-images.githubusercontent.com/15981649/193929655-b1146fc7-caa6-4115-92f4-eee52e03ba79.png)

This is the smart consent details component, and at the bottom, instead of just returning it as `export default SmartConsentDetails`, we can see it has been wrapped `withAccessRights`.

```
import { Alert } from "@mui/material";
import { Box } from "@mui/system";
import { ComponentType } from "react";
import BlockIcon from "@mui/icons-material/Block";
import useAuthState from "../../../hooks/authentication/useAuthState";
import { AccessRight, UserRole } from "../../../types/api/security-types";
import { BillingComponentContainer, InternalBillingComponentContainer } from "../../shared-styled/billing-components";
import config from "../../../config/config.json";
import ActionButton from "../../buttons/action-button";
export enum FallbackComponentType {
  Nothing,
  Button,
  Panel
}
export type AccessRightOptions = {
  description?: string;
  fallbackType?: FallbackComponentType;
  fallbackButtonText?: string;
};
function withAccessRights<T extends object>(
  Component: ComponentType<T>,
  accessRight: AccessRight,
  options: AccessRightOptions | undefined = undefined
) {
  return (props: Omit<T, keyof object>) => {
    const { authState } = useAuthState();
    const accessRightChecksOn = config.accessRightCheckSettings.enabled || false;
    const hideComponentsWhenDenied = config.accessRightCheckSettings.hideComponents || false;
    const skipAccessRightChecks = !accessRightChecksOn || authState.userRole === UserRole.Admin;
    const opts: AccessRightOptions = options || { fallbackType: FallbackComponentType.Nothing };
    if (skipAccessRightChecks) {
      return <Component {...(props as T)} />;
    }

    const isNotAllowedAccess = (): boolean => {
      if (!authState.userRole) {
        return false;
      }
      const accessRightIsAllowed = authState.accessRights.some((ar) => ar.toLowerCase() === accessRight.toLowerCase());
      const isAllowed =
        authState.userRole === UserRole.Admin || (authState.userRole === UserRole.User && accessRightIsAllowed);
      return !isAllowed;
    };

    const createReplacementPanel = (): JSX.Element => {
      return (
        <BillingComponentContainer title="Access Denied" colsPerRow={1}>
          <InternalBillingComponentContainer removePadding>
            <Box sx={{ p: 2 }}>
              <Alert severity="warning">You haven&apos;t got permissions to view {opts.description ?? "this"}.</Alert>
            </Box>
          </InternalBillingComponentContainer>
        </BillingComponentContainer>
      );
    };

    const createReplacementComponent = (): JSX.Element | null => {
      switch (opts.fallbackType) {
        case FallbackComponentType.Panel:
          return createReplacementPanel();
        default:
          return null;
      }
    };

    if (isNotAllowedAccess()) {
      const el = hideComponentsWhenDenied ? null : createReplacementComponent();
      return el;
    }

    return <Component {...(props as T)} />;
  };
}

export default withAccessRights;
```

Once again, we can see that we return a component which is declared as \`ComponentType\` \(which is Typescript for any kind of component\) and \`ComponentType\<T\>\` uses a generic constraint of `<T extends object>` which means it will accept any props.

---
