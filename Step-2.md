### [[Previous Step|Step 1]]

# Configure Project

### Update Project Name

Update the ```./package.json``` "name" property to the project name. This name will be referenced as the output file for the solution.

```js
{
  // Referenced by webpack.config.js as the output filename.
  "name": "sp-dashboard-react"
}
```

### Add Libraries

We will be using the following libraries:

- Datatables.net
   - jquery
   - datatables.net
   - datatables.net-bs4
- gd-sprest + Bootstrap JS + React components
   - gd-sprest-bsx
- Babel React Loader
   - @babel/preset-react
- url-loader
   - Required to bundle the css reference from datatables.net-dt

Run the following commands to install the libraries.

```
npm i --save jquery datatables.net datatables.net-bs4 gd-sprest-bsx
npm i --save-dev @babel/preset-react @types/react @types/react-dom react react-dom url-loader
```

### TypeScript Configuration (tsconfig.json)

React will require the `jsx` property to be set to `react`.

```json
{
  "compilerOptions": {
    "jsx": "react"
  }
}
```

### WebPack Configuration (webpack.config.js)

#### DataTables.net

The datatables.net-bs4 css file will require the url-loader in order to bundle the images into the output file. Add the following to the module rules array.

```js
// Handle Image Files
{
  test: /\.(jpe?g|png|gif|svg)$/,
  use: "url-loader"
}
```

#### React

We will need to update the files to include the react file types.

```js
// Resolve the file names
resolve: {
    extensions: [".css", ".js", ".jsx", ".ts", ".tsx"]
}
```

Next, we will update the loaders to include react.

```js
// Handle TypeScript Files
{
    test: /\.tsx?$/,
    exclude: /node_modules/,
    use: [
        // Step 2 - Compile JavaScript ES6 to JavaScript Current Standards
        {
            loader: "babel-loader",
            options: {
                presets: ["@babel/preset-env", "@babel/preset-react"]
            }
        },
        // Step 1 - Compile TypeScript to JavaScript ES6
        {
            loader: "ts-loader"
        }
    ]
}
```

### Update Global Variables (src/strings.ts)

The last file to update is the global constants. We will be referencing them in later code files.

```ts
/**
 * Global Constants
 */
export default {
    AppElementId: "sp-dashboard-react",
    GlobalVariable: "SPDashboard",
    Lists: {
        Main: "Dashboard"
    },
    ProjectName: "SP Dashboard",
    ProjectDescription: "A basic dashboard.",
    SolutionUrl: "/sites/dev/siteassets/sp-dashboard-react/index.html"
}
```

_The solution url must match your environment._

### [[Next Step|Step 3]]