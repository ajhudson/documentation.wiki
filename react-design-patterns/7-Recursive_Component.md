# 7. Recursive Component

App.js:

```

import { RecursiveComponent } from "./RecursiveComponent";

const nestedObject = {

	a: 1,

	b: {

		b1: 4,

		b2: {

			b23: 'Hello',

		},

		b3: {

			b31: {

				message: 'Hi',

			},

			b32: {

				message: 'Hi',

			}

		}

	},

	c: {

		c1: 2,

		c2: 3,

	}

}

function App() {

	return (

		<RecursiveComponent data={nestedObject} />

	);

}

export default App;
```

Recursive Component:

```
const isObject = x => typeof x === 'object' && x !== null;

export const RecursiveComponent = ({ data }) => {

	if (!isObject(data)) {

		return (

			<li>{data}</li>

		);

	}

	const pairs = Object.entries(data);

	return (

		<>

		{pairs.map(([key, value]) => (

			<li>

				{key}:

				<ul>

					<RecursiveComponent data={value} />

				</ul>

			</li>

		))}

		</>

	);

}
```
