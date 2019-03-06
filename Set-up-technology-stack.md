## Initialize the app
Execute the following command in the terminal and follow the instructions:
`npm init`

## Install initial dependencies
Execute the following command in the terminal
`npm install --save next react react-dom prop-types`

## Configure scripts
Add the following to `package.json`:
```
  "scripts": {
    "dev": "next",
    "build": "next build",
    "start": "next start"
  }
```
## Ignore dependencies in version control
Create a `.gitignore` file in the root of the app and add the following line:
```
.next/
node_modules/
.DS_Store

```

## Set file formatting defaults
Create an `.editorconfig` file in the root of the app and add the following lines:
```
[*]
charset = utf-8
indent_size = 2
indent_style = space
insert_final_newline = true
trim_trailing_whitespace = true

```

## Configure code linting
Execute the following commands in the terminal and follow the instructions:

`npm install --save @zeit/next-sass node-sass`

`npm install --save-dev babel-eslint eslint eslint-config-airbnb eslint-plugin-babel eslint-plugin-import eslint-plugin-jsx-a11y eslint-plugin-react`

Create an `.eslintrc` file in the root of the app and add the following lines:
```
{
  "extends": "airbnb",
  "env": {
    "browser": true,
    "node": true
  },
  "parser": "babel-eslint",
  "plugins": ["babel"],
  "root": true,
  "rules": {
    "comma-dangle": [ "error", "never" ]
  }
}

```
## Create initial page
Create an `index.js` file in the directory `./pages/` and add the following line:
```
export default () => <div>Welcome to Team Awesome!</div>;

```

## Extend linting for pages
Create an `.eslintrc` file in the directory `./pages/` and add the following lines:
```
{
  "extends": "../.eslintrc",
  "rules": {
    "react/jsx-filename-extension": [1, { "extensions": [".js", ".jsx"] }]
  }
}
```

## Run the app
Run the following command in the terminal:
`npm run dev`

Open `http://localhost:3000` in Chrome

## Configure Sass
Create a `next.config.js` file in the root directory and add the following lines:
```
const withSass = require('@zeit/next-sass');

module.exports = withSass();
```

Create a `_document.js` file in the directory `./pages/` and add the following lines:
```
import React from 'react';
import Document, { Head, Main, NextScript } from 'next/document';

export default class MyDocument extends Document {
  render() {
    return (
      <html lang="en">
        <Head>
          <link rel="stylesheet" href="/_next/static/style.css" />
        </Head>
        <body>
          <Main />
          <NextScript />
        </body>
      </html>
    );
  }
}
```