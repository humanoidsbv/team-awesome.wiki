## Install Gatsby
Execute the following command in the terminal:
`npm install -g gatsby-cli`

## Create new Gatsby project
Execute the following command in the terminal and follow the instructions:
`gatsby new team-awesome https://github.com/gatsbyjs/gatsby-starter-hello-world`

## Install dependencies
Execute the following command in the terminal:
`npm install --save gatsby-plugin-typescript gatsby-plugin-styled-components styled-components babel-plugin-styled-components`

## Install development dependencies
Execute the following command in the terminal:
`npm install --save-dev @types/react @types/react-dom @types/node`

## Configure the Gatsby plugins
Replace the contents of `gatsby-config.js` with the following code:
```
module.exports = {
  plugins: ['gatsby-plugin-typescript', 'gatsby-plugin-styled-components']
}
```

## Configure code linting
Execute the following commands in the terminal and follow the instructions:

`npm install --save-dev @typescript-eslint/parser @typescript-eslint/eslint-plugin babel-eslint eslint eslint-config-airbnb eslint-config-prettier eslint-plugin-babel eslint-plugin-import eslint-plugin-jsx-a11y eslint-plugin-prettier eslint-plugin-react`

Create an `.eslintrc` file in the root of the app and add the following lines:
```
{
  "parser": "@typescript-eslint/parser",
  "plugins": ["@typescript-eslint"],
  "extends": ["airbnb", "prettier"],
  "rules": {
    "import/extensions": [".js", ".jsx", ".ts", ".tsx"],
    "import/prefer-default-export": "off",
    "react/jsx-filename-extension": [
      "warn",
      {
        "extensions": [".jsx", ".tsx"]
      }
    ],
    "react/jsx-one-expression-per-line": "off"
  },
  "settings": {
    "import/parsers": {
      "@typescript-eslint/parser": [".ts", ".tsx"]
    },
    "import/resolver": {
      "node": {
        "extensions": [".js", ".jsx", ".ts", ".tsx"]
      }
    }
  }
}


```

Replace the `.prettierrc` contents with the following:
```
{
  "endOfLine": "lf",
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "none"
}

```

Add the following to `.vscode/settings.json`:
```
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true

```

## Run the app
Run the following command in the terminal:
`npm start`

Open `http://localhost:8000` in Chrome