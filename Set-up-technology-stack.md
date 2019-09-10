## Install Gatsby
Execute the following command in the terminal:
`npm install -g gatsby-cli`

## Create new Gatsby project
Execute the following command in the terminal and follow the instructions:
`gatsby new team-awesome https://github.com/gatsbyjs/gatsby-starter-hello-world`

## Install CSS dependencies
Execute the following command in the terminal:
`npm install --save-dev autoprefixer gatsby-plugin-postcss gatsby-plugin-react-svg postcss-custom-media postcss-custom-properties postcss-import postcss-modules-scope postcss-url`

Replace the contents of `gatsby-config.js` with the following code:
```
module.exports = {
  plugins: [
    {
      resolve: `gatsby-plugin-postcss`,
      options: {
        cssLoaderOptions: {
          camelCase: false,
        },
        postCssPlugins: [
          require('postcss-import'),
          require('postcss-url'),
          require('postcss-custom-properties')({ preserve: false }),
          require('postcss-custom-media'),
          require('postcss-modules-scope'),
          require('autoprefixer')
        ]
      }
    },
    {
      resolve: 'gatsby-plugin-react-svg',
      options: {
        rule: {
          include: /assets/
        }
      }
    }
  ]
}
```

## Configure code linting
Execute the following commands in the terminal and follow the instructions:

`npm install --save-dev babel-eslint eslint eslint-config-airbnb eslint-config-prettier eslint-plugin-babel eslint-plugin-import eslint-plugin-jsx-a11y eslint-plugin-prettier eslint-plugin-react`

Create an `.eslintrc` file in the root of the app and add the following lines:
```
{
  "extends": ["airbnb", "prettier"],
  "env": {
    "browser": true,
    "node": true
  },
  "parser": "babel-eslint",
  "plugins": ["babel", "prettier"],
  "root": true,
  "rules": {
    "comma-dangle": ["error", "never"],
    "prettier/prettier": ["error"]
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
  "trailingComma": "es5"
}

```

Create an `.eslintrc` file in the directory `./pages/` and add the following lines:
```
{
  "extends": "../../.eslintrc",
  "rules": {
    "react/jsx-filename-extension": [1, { "extensions": [".js", ".jsx"] }]
  }
}
```

## Run the app
Run the following command in the terminal:
`npm start`

Open `http://localhost:8000` in Chrome