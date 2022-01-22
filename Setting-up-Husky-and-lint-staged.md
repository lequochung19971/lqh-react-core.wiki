Note: Make sure that you installed Eslint and Prettier in the project.
### Install
`npm i -D husky lint-staged`

### Setting up Husky pre-commit hook and lint-staged
`npx husky install`

`npx husky add .husky/pre-commit "npx --no-install lint-staged"`

Open your package.json file and add the code that I have specified at the same level as dependencies.
```
"lint-staged": {
    "*.{js,jsx,ts,tsx}": [
      "prettier --write",
      "eslint --fix"
    ]
},
```
The above code will run Prettier and ESLint rules against all js,jsx,ts,tsx staged files. You can also specify more file extensions or you can write a script for a specific folder you want.

Add `postinstall` to make sure that automatically install husky after `npm install` command is complete.
```
"scripts": {
...
   "postinstall": "husky install"
}
```



### References:
https://viblo.asia/p/nang-cao-chat-luong-code-va-hieu-qua-lam-viec-nhom-voi-husky-lint-staged-commitlint-4dbZNnMnZYM

https://dev.to/botreetechnologies/setting-up-husky-pre-commit-hook-with-eslint-prettier-and-lint-staged-for-react-and-react-native-d05

