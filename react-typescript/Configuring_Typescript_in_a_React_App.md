# Configuring Typescript in a React App

If adding Typescript to an existing app, then you can:

```
npm i typescript @types/react types/@react-dom @types/node
```

Once changing a `.js` file to a `.tsx` file then running `npm start` should automatically create a `tsconfig.json` file for us.

When attempting to run, then you may need to install type definitions packages such as for `react-router-dom` so to solve this you'd need to run `npm i --save-dev @types/react-router-dom` 
