# 8. Partially Applied Components

If a component has a lot of props which are set by default, then a partially applied component will allow you to override them by implementing a higher order component to do so:

```
export const partiallyApply = (Component, partialProps) => {

	return props => {

		return <Component {...partialProps} {...props} />

	}

}

export const Button = ({ size, color, text, ...props }) => {

	return (

		<button style={{

			padding: size === 'large' ? '32px' : '8px',

			fontSize: size === 'large' ? '32px' : '16px',

			backgroundColor: color,

		}} {...props}>{text}</button>

	);

}

export const DangerButton = partiallyApply(Button, { color: 'red' });

export const BigSuccessButton = partiallyApply(Button, { color: 'green', size: 'large' });
```

App.js

```
function App() {

	return (

		<>

		<DangerButton text="Don't do it!" />

		<BigSuccessButton text="Yes!!!" />

		</>

	);

}

export default App;
```
