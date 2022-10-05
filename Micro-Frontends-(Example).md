# Micro Frontend Example (NOTE: NOT YET COMPLETED)

 - My example which works but not yet documented: [https://github.com/ajhudson/micro-frontend-example](https://github.com/ajhudson/micro-frontend-example)
 - [https://github.com/rautio/react\-micro\-frontend\-example](https://github.com/rautio/react-micro-frontend-example) 

1. Create React apps:

`npx create-react-app container-app` 

`npx create-react-app first-micro-app` 

---

1. Install webpack dependencies:

`npm i --save-dev webpack webpack-cli html-webpack-plugin webpack-dev-server interpolate-html-plugin css-loader webpack-manifest-plugin babel-loader`  

---

1. Add the following to both 

---

1. Rename 

---

1. Create a file called 

---

1. Add 

---

1. Add a 

```
const HtmlWebpackPlugin = require("html-webpack-plugin");

const ModuleFederationPlugin = require("webpack/lib/container/ModuleFederationPlugin");

const InterpolateHtmlPlugin = require("interpolate-html-plugin");

const { WebpackManifestPlugin } = require("webpack-manifest-plugin");

const webpack = require("webpack");

const path = require("path");

const { dependencies } = require("./package.json");

module.exports = {

  entry: {

    app: "./src/index",

  },

  mode: "development",

  devServer: {

    static: {

      directory: path.join(__dirname, "public"),

    },

    port: 3001,

    hot: false,

  },

  module: {

    rules: [

      {

        test: /\.(js|jsx)?$/,

        exclude: /node_modules/,

        use: [

          {

            loader: "babel-loader",

            options: {

              presets: ["@babel/preset-env", "@babel/preset-react"],

            },

          },

        ],

      },

      {

        test: /\.css$/i,

        use: ["style-loader", "css-loader"],

      },

    ],

  },

  plugins: [

    new ModuleFederationPlugin({

      name: "FirstMicroApp",

      filename: "moduleEntry.js",

      exposes: {

        "./App": "./src/App",

      },

      shared: {

        ...dependencies,

        react: {

          singleton: true,

          requiredVersion: dependencies["react"],

        },

        "react-dom": {

          singleton: true,

          requiredVersion: dependencies["react-dom"],

        },

      },

    }),

    new HtmlWebpackPlugin({

      template: "./public/index.html",

    }),

    new InterpolateHtmlPlugin({

      PUBLIC_URL: "static",

    }),

    new WebpackManifestPlugin(),

    new webpack.HotModuleReplacementPlugin(),

  ],

  resolve: {

    extensions: [".js", ".jsx"],

  },

  target: "web",

};
```

---

1. `App.js`

```
import React from "react";

import "./App.css";

const RemoteApp = React.lazy(() => import("FirstMicroApp/App"));

function App() {

  return (

    <div className="App">

      <RemoteApp />

    </div>

  );

}

export default App;
```

---

1. Add a 

```
const HtmlWebpackPlugin = require("html-webpack-plugin");

const ModuleFederationPlugin = require("webpack/lib/container/ModuleFederationPlugin");

const InterpolateHtmlPlugin = require("interpolate-html-plugin");

const { WebpackManifestPlugin } = require("webpack-manifest-plugin");

const { dependencies } = require("./package.json");

module.exports = {

  entry: "./src/index",

  mode: "development",

  devServer: {

    port: 3000,

  },

  module: {

    rules: [

      {

        test: /\.(js|jsx)?$/,

        exclude: /node_modules/,

        use: [

          {

            loader: "babel-loader",

            options: {

              presets: ["@babel/preset-env", "@babel/preset-react"],

            },

          },

        ],

      },

      {

        test: /\.css$/i,

        use: ["style-loader", "css-loader"],

      },

    ],

  },

  plugins: [

    new ModuleFederationPlugin({

      name: "Host",

      remotes: {

        FirstMicroApp: `FirstMicroApp@http://localhost:3001/moduleEntry.js`,

      },

      shared: {

        ...dependencies,

        react: {

          singleton: true,

          requiredVersion: dependencies["react"],

        },

        "react-dom": {

          singleton: true,

          requiredVersion: dependencies["react-dom"],

        },

      },

    }),

    new HtmlWebpackPlugin({

      template: "./public/index.html",

    }),

    new InterpolateHtmlPlugin({

      PUBLIC_URL: "static",

    }),

    new WebpackManifestPlugin(),

  ],

  resolve: {

    extensions: [".js", ".jsx"],

  },

  target: "web",

};
```
