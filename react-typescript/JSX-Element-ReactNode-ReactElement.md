# JSX.Element / ReactNode / ReactElement

## ReactElement

Is an object with a type and props:

```
 type Key = string | number

 interface ReactElement<P = any, T extends string | JSXElementConstructor<any> = string | JSXElementConstructor<any>> {

    type: T;

    props: P;

    key: Key | null;

}
```

## ReactNode

Is a ReactElement, a ReactFragment \( `<></>` \), a string, a number or an array of ReactNodes, or null, or undefined, or boolean:

```
type ReactText = string | number;

type ReactChild = ReactElement | ReactText;

interface ReactNodeArray extends Array<ReactNode> {}

type ReactFragment = {} | ReactNodeArray;

type ReactNode = ReactChild | ReactFragment | ReactPortal | boolean | null | undefined;
```

## JSX.Element

Is a ReactElement with the generic type for props and type being any. It exists as variables libraries can implement JSX in their own way, therefore JSX is a global namespace that then gets set by the library, React sets it like this:

```
declare global {

  namespace JSX {

    interface Element extends React.ReactElement<any, any> { }

  }

}
```

Example:

```
<p> // <- ReactElement = JSX.Element

   <Custom> // <- ReactElement = JSX.Element

     {true && "test"} // <- ReactNode

  </Custom>

 </p>
```

---

TL;DR

`ReactNode` is returned with `render()` in class components.

`JSX.Element | null` is returned by functional components.
