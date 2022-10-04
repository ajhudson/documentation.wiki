# Declaring Components and Props in Typescript

## Class components

```
interface Props {
    children: React.ReactNode;
}

interface State {
    hasError: boolean;
}

class HelloWorld extends React.Component<Props, State> {
    constructor(props: Props) {
        super(props);
        this.state = { hasError: false };
    }

    ...
}
```

## Functional components

```

function NavigationLink(props: { label: string; to: string; } {
    return (
        <Link style={{ fontSize: 24 }}>{ props.label.toLowerCase() }</Link>
    )
}

```
