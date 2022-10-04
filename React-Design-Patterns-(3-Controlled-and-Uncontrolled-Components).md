# 3. Controlled and Uncontrolled Components

**Uncontrolled Components:** the component itself keeps track of its own internal state without the use of state hooks and uses other means to keep track of it \(e.g. DOM elements, local or session storage\)

```
const MyComponent = ({ onSubmit }) => {
    const [someState, setSomeState] = useState(...);

    return ...;
}

<MyComponent onSubmit={data => doSomething(data)} />
```

**Controlled Components:** keep track of its own state internally with the use of state hooks

```
const MyComponent = ({ data, changeData, onSubmit }) => { 
    return ...; 
}

<MyComponent data={...} changeData={() => changeSomething()} onSubmit={() => submitData()} />
```

Controlled is generally preferred because the components are more reusable and easier to test as we can just pass in state rather than having set up state and mock AJAX requests etc.

---

## Example of Uncontrolled Form

Note that there are no state hooks here, it is using the DOM to handle state.

```
// Uncontrolled form
import React from 'react'; 
export const UncontrolledForm = () => {

	const nameInput = React.createRef(); 
	const ageInput = React.createRef(); 
	const hairColorInput = React.createRef();

	const handleSubmit = e => { 
		console.log(nameInput.current.value); 
		console.log(ageInput.current.value); 
		console.log(hairColorInput.current.value); 
		e.preventDefault(); 
	}

	return ( 
		<form onSubmit={handleSubmit}> 
			<input name="name" type="text" placeholder="Name" ref={nameInput} /> 
			<input name="age" type="number" placeholder="Age" ref={ageInput} /> 
			<input name="hairColor" type="text" placeholder="Hair Color" ref={hairColorInput} /> 
			<input type="submit" value="Submit" /> 
		</form> 
	); 
}
```

## Controlled Form

Note that there ARE state hooks here and so the state is being handled by the React framework.

```
// Controlled form

import { useState, useEffect } from 'react';

export const ControlledForm = () => { 
	const [nameInputError, setNameInputError] = useState(''); 
	const [name, setName] = useState(''); 
	const [age, setAge] = useState(); 
	const [hairColor, setHairColor] = useState('');

	useEffect(() => { 
		if (name.length < 2) { 
			setNameInputError('Name must be two or more characters'); 
		} else { 
			setNameInputError(''); 
		} 
	}, [name]);

	return ( 
		<form> 
			{nameInputError && <p>{nameInputError}</p>} 
			<input 
				name="name" 
				type="text" 
				placeholder="Name" 
				value={name} 
				onChange={e => setName(e.target.value)} /> 
			<input 
				name="age" 
				type="number" 
				placeholder="Age" 
				value={age} 
				onChange={e => setAge(Number(e.target.value))} /> 
			<input 
				name="hairColor" 
				type="text" 
				placeholder="Hair Color" 
				value={hairColor} 
				onChange={e => setHairColor(e.target.value)} /> 
			<button>Submit</button> 
		</form> 
	) 
} 
© 2022 GitHub, Inc.

```

---
