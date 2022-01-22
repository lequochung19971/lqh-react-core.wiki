### Type
| Type | Description |
| ------------- | ------------- |
| build | Changes that affect the build system or external dependencies (example scopes: gulp, broccoli, npm)  |
| ci | Changes to our CI configuration files and scripts (example scopes: Gitlab CI, Circle, BrowserStack, SauceLabs)  |
| chore | A code change that external user won't see (eg: change to .gitignore file or .prettierrc/eslint file)  |
| feat | A new feature |
| fix | A bug fix |
| docs | Documentation related changes |
| refactor | A code that neither fix bug nor adds a feature. (eg: You can use this when there are semantic changes like renaming a variable/ function name) |
| perf | A code that improves performance |
| style | A code that is related to styling |
| test | Adding new test or making changes to existing test |
| revert | Reverts a previous commit |

- Example: chore:remove styled-component package
### References: 
- [CommitLint](https://github.com/conventional-changelog/commitlint)