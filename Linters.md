# Code quality tools

Since you are creating library to share with the community, code quality matters a lot. Template provides eslint and stylelint configurations to improve and maintain your code. Code linting is performed inside IDE and when you commit your code.

Thus, every time you commit something [husky](https://github.com/typicode/husky) will run [lint-staged](https://github.com/okonet/lint-staged) with `eslint --fix` and `stylelint --fix` commands on staged files, preventing you from committing badly formatted code. You can change or disable this behavior inside `.linstagedrc` config file. Before each push tests will run in the same manner.

### Troubleshooting

If pre-commit hooks not work (e.g., your code is not linted after commit), run `npm run prepare` in your project folder.

## `eslint`

```shell script
npm lint:js # runs eslint in src directory
npm fix:js # runs eslint in src directory with --fix parameter
```

Template extends `@typescript-eslint/recommended`, `eslint-plugin-react-hooks/recommended`, `eslint-plugin-ssr-friendly/recommended`, `eslint-plugin-storybook/recommended` rules. I added `prettier` to force consistent formatting. Config is available here: `.eslintrc.cjs`.

## `stylelint`

Template includes [stylelint](https://stylelint.io/), to check CSS/SASS/LESS files with [stylelint-config-standard](https://github.com/stylelint/stylelint-config-standard) set of rules. Config is available here: `.stylelintrc`.