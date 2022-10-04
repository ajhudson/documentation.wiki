# React Children

The React `children` prop is a special property which allows several types of objects to passed in.

## The FC Generic Type

The `FC` type is a generic type which means \_functional component\_ and it accepts a generic interface or type which determines what props can be passed into the component:

```
type Props = {

  title: string,

};

const Page: React.FC<Props> = ({ title, children }) => (

  <div>

    <h1>{title}</h1>

    {children}

  </div>

);
```

Note that `children` is not defined in the type. It is already a part of `FC`, but it is good practice to explicitly define it in types/interfaces so that other developers are aware that the component expects children.

## Explicitly Defining Children Prop Type

The `children` prop can be declared as optional in an interface/type like so `children?: string`.

As well as strings and numbers, the return type for \`children\` can be one of:

 \- `JSX.Element` \- Will allow JSX to be passed in only \(no strings\)

 \- `ReactChild` \- Will allow JSX, strings and numbers

 \- `ReactNode` \- Is the most flexible and will allow JSX, multiple JSX, strings, numbers, fragments, portals etc

Also, if you need multiple elements then be sure to declare a union type to take in a single or an array:

```
type Props = {

    title: string;

    children: JSX.Elememt | JSX.Element[];

}
```

---

## References

[https://www.carlrippon.com/react\-children\-with\-typescript/](https://www.carlrippon.com/react-children-with-typescript/) 
