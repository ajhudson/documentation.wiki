# 1. Layout Components

These are components which deal primarily with arranging other components on the page.

## Split\-Screen Components

Here we are passing in two components:

```
import styled from 'styled-components';

const Container = styled.div`
    display: flex;
`;

const Pane = styled.div`
    flex: 1;
`;

export const SplitScreen = ({ left: Left, right: Right}) => {
    return (
        <Container>
            <Pane>
                <Left />
            </Pane>
            <Pane>
                <Right />
            </Pane>
        </Container>
    );
}
```

---

## Split\-Screen Component Improvements

It's better to pass in components as children as it is more flexible, and we can set props on the children. 

Split screen component:

```
import styled from 'styled-components'; 
const Container = styled.div` 
    display: flex; 
`; 
const Pane = styled.div` 
    flex: ${props => props.weight}; 
`;

export const SplitScreen = ({
    children,
    leftWeight = 1,
    rightWeight = 1
}) => {
    const [left, right] = children;

    return (
        <Container>
            <Pane weight={leftWeight}>
                {left}
            </Pane>
            <Pane weight={rightWeight}>
                {right}
            </Pane>
        </Container>
    );
}
```

and this can be called as

```
import { SplitScreen } from './SplitScreen';

const LeftHandComponent = ({ name }) => {
    return <h1 style={{ backgroundColor: 'green' }}>{name}</h1>;
};

const RightHandComponent = ({ message }) => {
    return <p style={{ backgroundColor: 'red' }}>{message}</p>;
};

function App() {
    return (
        <SplitScreen leftWeight={1} rightWeight={3}>
            <LeftHandComponent name="Bob" />
            <RightHandComponent message="Hello" />
        </SplitScreen>
    );
}

export default App;

```

In the original solution, the less elegant alternative would be passing in the `leftProps`  and `rightProps`  in like so:

```
import styled from 'styled-components'; 
const Container = styled.div` 
    display: flex; 
`; 
const Pane = styled.div` 
    flex: 1; 
`; 
export const SplitScreen = ({ left: Left, right: Right, leftProps, rightProps }) => { 
    return ( 
        <Container> 
            <Pane> 
                <Left {...leftProps} /> 
            </Pane> 
            <Pane> 
                <Right {...rightProps} /> 
            </Pane> 
        </Container> 
    ); 
}
```

So passing in the children is more flexible in this regard as you don't have to pass the props in to the `<SplitScreen>` component.

---

## Lists and List Items

Imagine a JSON file with various details about a `Person`.

```
export const SmallPersonListItem = ({ person }) => {
    const { name, age } = person;

    return (
        <p>Name: {name}, Age: {age}, years</p>
    );
}
```

This implementation has no styles or has any idea how it is being displayed \(a big list, a narrow list\). 

Below is another implementation of a list with more details of a `Person` .

```
export const LargePersonListItem = ({ person }) => { 
    const { name, age, hairColour, hobbies } = person; 
    return (
        <>
            <h3>{name}</h3>
            <p>Age: {age}</p>
            <p>Hair colour: {hairColour}</p>
            <h3>Hobbies: </h3>
            <ul>
                {hobbies.map(h => <li key={h}>{h}</li>)}
            </ul>
        </> 
    ); 
}
```

Here is a more generic implementation:

```
export const RegularList = ({
    items,
    resourceName,
    itemComponent: ItemComponent
}) => {
    return (
        <>
            {items.map((item, i) => (
                <ItemComponent key={i} {...{ [resourceName]: item }} />
            ))}
        </>
    );
}

function App()  {
    return (
        <>
            <RegularList 
                items={people} 
                resourceName="person" 
                itemComponent={SmallPersonListItem} />

            <RegularList
                items={people}
                resourceName="person"
                itemComponent={LargePersonListItem} />

        </>
    );
}
```

We can pass in the implementation of a list rather like the strategy SOLID design pattern.

---

## Creating Different List Type

```
export const SmallProductListItem = ({ product }) => { 
	const { name, price } = product; 
	return ( 
		<h3>{name} - {price}</h3> 
	); 
}

export const LargeProductListItem = ({ product }) => { 
	const { name, price, description, rating } = product; 
	return ( 
		<> 
		<h3>{name}</h3> 
		<p>{price}</p> 
		<h3>Description:</h3> 
		<p>{description}</p> 
		<p>Average Rating: {rating}</p> 
		</> 
	); 
}
```

Rather than `<RegularList>` what if we wanted to have a numbered list?

```
export const NumberedList = ({ 
	items, 
	resourceName, 
	itemComponent: ItemComponent, 
}) => { 
	return ( 
		<> 
		{items.map((item, i) => ( 
			<> 
			<h3>{i + 1}</h3> 
			<ItemComponent key={i} {...{ [resourceName]: item }} /> 
			</> 
		))} 
		</> 
	) 
}
```

and then App would look like:

```
function App() { 
	return ( 
		<> 
		<RegularList 
			items={people} 
			resourceName="person" 
			itemComponent={SmallPersonListItem} /> 
		<NumberedList 
			items={people} 
			resourceName="person" 
			itemComponent={LargePersonListItem} /> 
		<RegularList 
			items={products} 
			resourceName="product" 
			itemComponent={SmallProductListItem} /> 
		<NumberedList 
			items={products} 
			resourceName="product" 
			itemComponent={LargeProductListItem} /> 
		</> 
	); 
}
```

We managed to create a few different combinations of types of list with different styles with not much effort.

---

## Modal Components

```
import { useState } from 'react'; 
import styled from 'styled-components'; 
const ModalBackground = styled.div` 
	position: fixed; 
	z-index: 1; 
	left: 0; 
	top: 0; 
	width: 100%; 
	height: 100%; 
	overflow: auto; 
	background-color: rgba(0, 0, 0, 0.5); 
`; 
const ModalBody = styled.div` 
	background-color: white; 
	margin: 10% auto; 
	padding: 20px; 
	width: 50%; 
`; 
export const Modal = ({ children }) => { 
	const [shouldShow, setShouldShow] = useState(false); 
	return ( 
		<> 
		<button onClick={() => setShouldShow(true)}>Show Modal</button> 
		{shouldShow && ( 
			<ModalBackground onClick={() => setShouldShow(false)}> 
				<ModalBody onClick={e => e.stopPropagation()}> 
					<button onClick={() => setShouldShow(false)}>Hide Modal</button> 
					{children} 
				</ModalBody> 
			</ModalBackground> 
		)} 
		</> 
	); 
}
```

Note the `stopPropagation` which will prevent the event from bubbling up and closing the modal.

This component will wrap around a component and can be used like so:

```
function App() { 
	return ( 
		<> 
		<Modal> 
			<LargeProductListItem product={products[0]} /> 
		</Modal> 
		</> 
	); 
}

export default App;
```
