# 9. Function as a Child

An alternative to Higher Order Components is \_Function as a Child\_. Instead of passing a component as part of \`children\`, we can define a function which will receive parameters from the parent.

```
import { FC } from "react";

interface FunctionAsChildProps {

    children: () => JSX.Element;

}

const FunctionAsChild: FC<FunctionAsChildProps> = ({ children }): JSX.Element => {

    return children();

};

export default FunctionAsChild;
```

So, `<FunctionAsChild>` is a component which has a `children` prop, but instead of it being JSX, it is invoked because it is a function.

Here is an example of it's use:

```
<FunctionAsChild>

    { () => <p>Hello World</p> }

</FunctionAsChild>
```

Here is another example which should show a potential use case for using this pattern. Here is a component called \`DisplayName\` which accepts a function where a \`string\` is passed in.

```
import { FC } from "react";

interface DisplayNameProps {

    children: (firstName: string) => JSX.Element;

}

const DisplayName: FC<DisplayNameProps> = ({ children }): JSX.Element => {

    return children("Andy");

};

export default DisplayName;
```

and this is invoked as:

```
<DisplayName>

    { (firstName) => <div>Hello {firstName}</div>  }

</DisplayName>
```

Now, if we take a look at the type of `children` we can see that it is a function which:

 \- Takes a `string` as an input

 \- Returns `JSX.Element` 

To make it more flexible to work with other data types, we need to make a change here to change \`string\` to \`ReactNode\`. We've also changed the name of the input argument.

```
interface DisplayNameProps {

    children: (input: ReactNode) => JSX.Element;

}
```

This means we can now pass in strings, numbers, or JSX:

```
const DisplayName: FC<DisplayNameProps> = ({ children }): JSX.Element => {

    return children(123);

};
```

```
const DisplayName: FC<DisplayNameProps> = ({ children }): JSX.Element => {

    return children(<p>This is a paragraph</p>);

};
```

Also note that although the `DisplayNameProps` interface defines the function as having the first argument named `input` when we invoke it we can actually give it any name:

```
<DisplayName>

    { (x) => <div>Hello {x}</div>  }

</DisplayName>
```

The benefits of this pattern are as follows:

 \- We can pass in variables at runtime rather than fixed props

 \- This pattern does not force the \`children\` to use predefined prop names.

---

## Real World Example Use Case

This means that by using this pattern we could use it to load data from an API and pass the result to the children:

```
<Fetch url={url}>

    {data => <List data={data} />}

</Fetch>
```
