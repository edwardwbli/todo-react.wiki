# Building development environment with webpack and bable
## 1. Install dependency    

  > brew install yarn  
  > yarn add webpack webpack-dev-server path  
  > yarn add babel-loader babel-core babel-preset-es2015 babel-preset-react --dev  
  > yarn add react react-dom  

## 2. Config 

* webpack.config.js
```js
/*
    ./webpack.config.js
*/
const path = require('path');
module.exports = {
  entry: './client/index.js',
  output: {
    path: path.resolve('dist'),
    filename: 'index_bundle.js'
  },
  module: {
    loaders: [
      { test: /\.js$/, loader: 'babel-loader', exclude: /node_modules/ },
      { test: /\.jsx$/, loader: 'babel-loader', exclude: /node_modules/ }
    ]
  }
}
```

* .babelrc
```js
/* 
    ./.babelrc
*/  
{
    "presets":[
        "es2015", "react"
    ]
}
```

