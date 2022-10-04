# 2. Container Components

These are components which take care of loading and managing data for their child components. Our components shouldn't know where the data is coming from or how it is bing managed.

```
// User info
export const UserInfo = ({ user }) => {

	const { name, age, hairColor, hobbies } = user || {};

	return user ? (

		<>

		<h3>{name}</h3>

		<p>Age: {age} years</p>

		<p>Hair Color: {hairColor}</p>

		<h3>Hobbies:</h3>

		<ul>

			{hobbies.map(hobby => <li key={hobby}>{hobby}</li>)}

		</ul>

		</>

	) : <p>Loading...</p>;

}

// Current user loader
import React, { useState, useEffect } from 'react';

import axios from 'axios';
 

export const CurrentUserLoader = ({ children }) => {

	const [user, setUser] = useState(null);

	useEffect(() => {

		(async () => {

			const response = await axios.get('/current-user');

			setUser(response.data);

		})();

	}, []);

	return (

		<>

		{React.Children.map(children, child => {

			if (React.isValidElement(child)) {

				return React.cloneElement(child, { user });

			}

			return child;

		})}

		</>

	);

}

// App
import { CurrentUserLoader } from './CurrentUserLoader';

import { UserInfo } from './UserInfo';

function App() {

	return (

		<CurrentUserLoader>

			<UserInfo />

		</CurrentUserLoader>

	);

}

export default App;
```

Although the user loader has separation of concerns, it can only load the current user. It would be more flexible if we could load any user by the ID.

---

```

// UserLoader
import React, { useState, useEffect } from 'react';

import axios from 'axios';

export const UserLoader = ({ userId, children }) => {

	const [user, setUser] = useState(null);

	useEffect(() => {

		(async () => {

			const response = await axios.get(`/users/${userId}`);

			setUser(response.data);

		})();

	}, [userId]);

	return (

		<>

		{React.Children.map(children, child => {

			if (React.isValidElement(child)) {

				return React.cloneElement(child, { user });

			}

			return child;

		})}

		</>

	);

};

// App
import { CurrentUserLoader } from './CurrentUserLoader';

import { UserLoader } from './UserLoader';

import { UserInfo } from './UserInfo';

function App() {

	return (

		<>

		<UserLoader userId="123">

			<UserInfo />

		</UserLoader>

		<UserLoader userId="234">

			<UserInfo />

		</UserLoader>

		<UserLoader userId="345">

			<UserInfo />

		</UserLoader>

		</>

	);

};

export default App;

```

Here we have  created `UserLoader` will load an individual user where we pass in the ID via a prop. This makes it much more reusable.

---

Next step is a generic component which will load any type of resource from the server.  Rather than `userId` as a prop, we now have `resourceUrl` and `resourceName` passed in instead. This means we can use the same component for loading either products, users or anything else.

```
// User info
export const UserInfo = ({ user }) => {

	const { name, age, hairColor, hobbies } = user || {};

	return user ? (

		<>

		<h3>{name}</h3>

		<p>Age: {age} years</p>

		<p>Hair Color: {hairColor}</p>

		<h3>Hobbies:</h3>

		<ul>

			{hobbies.map(hobby => <li key={hobby}>{hobby}</li>)}

		</ul>

		</>

	) : <p>Loading...</p>;

}

// Product info
export const ProductInfo = ({ product }) => {

	const { name, price, description, rating } = product || {};

	return product ? (

		<>

		<h3>{name}</h3>

		<p>{price}</p>

		<h3>Description:</h3>

		<p>{description}</p>

		<p>Average Rating: {rating}</p>

		</>

	) : <p>Loading...</p>;

}

// Resource loader
import React, { useState, useEffect } from 'react';

import axios from 'axios';

export const ResourceLoader = ({ resourceUrl, resourceName, children }) => {

	const [state, setState] = useState(null);

	useEffect(() => {

		(async () => {

			const response = await axios.get(resourceUrl);

			setState(response.data);

		})();

	}, [resourceUrl]);

	return (

		<>

		{React.Children.map(children, child => {

			if (React.isValidElement(child)) {

				return React.cloneElement(child, { [resourceName]: state });

			}

			return child;

		})}

		</>

	);

};

// App
import { CurrentUserLoader } from './CurrentUserLoader';

import { UserLoader } from './UserLoader';

import { ResourceLoader } from './ResourceLoader';

import { ProductInfo } from './ProductInfo';

import { UserInfo } from './UserInfo';

function App() {

	return (

		<>

		<ResourceLoader resourceUrl="/users/123" resourceName="user">

			<UserInfo />

		</ResourceLoader>

		<ResourceLoader resourceUrl="/products/1234" resourceName="product">

			<ProductInfo />

		</ResourceLoader>

		</>

	);

}

export default App;
```

---

The `ResourceLoader` component is probably abstracted enough now, but we could take it further where we don't pass in a URL, but instead pass in a function which is passed in via a prop. This means that the component does not even know the nature of the data coming into the component, it doesn't have to be a URL, it could be anything. This is what the `DataSource` component does.

```
// UserInfo
export const UserInfo = ({ user }) => {

	const { name, age, hairColor, hobbies } = user || {};

	return user ? (

		<>

		<h3>{name}</h3>

		<p>Age: {age} years</p>

		<p>Hair Color: {hairColor}</p>

		<h3>Hobbies:</h3>

		<ul>

			{hobbies.map(hobby => <li key={hobby}>{hobby}</li>)}

		</ul>

		</>

	) : <p>Loading...</p>;

}

// DataSource
import React, { useState, useEffect } from 'react';

export const DataSource = ({ getDataFunc = () => {}, resourceName, children }) => {

	const [state, setState] = useState(null);

	useEffect(() => {

		(async () => {

			const data = await getDataFunc();

			setState(data);

		})();

	}, [getDataFunc]);

	return (

		<>

		{React.Children.map(children, child => {

			if (React.isValidElement(child)) {

				return React.cloneElement(child, { [resourceName]: state });

			}

			return child;

		})}

		</>

	);

}

// App
import axios from 'axios';

import { CurrentUserLoader } from './CurrentUserLoader';

import { UserLoader } from './UserLoader';

import { DataSource } from './DataSource';

import { ResourceLoader } from './ResourceLoader';

import { ProductInfo } from './ProductInfo';

import { UserInfo } from './UserInfo';
 

const getServerData = url => async () => {

	const response = await axios.get(url);

	return response.data;

}
 

function App() {

	return (

		<>

		<DataSource getDataFunc={getServerData('/users/123')} resourceName="user">

			<UserInfo />

		</DataSource>

		</>

	);

}

export default App;
```
