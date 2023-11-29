# Develop your library

## Build scripts

```shell script
# bundle library code to lib folder in the root of project.
npm build:lib 

# build Storybook
npm build:docs
```

## `src` directory structure

Development takes place inside src directory. There are two subdirectories inside:

* `lib` is where your library code should live, this code will be bundled with rollup and published to NPM. Imports from `environment` directory are forbidden, eslint will throw an error. Exports from `src/lib/index.ts` will be included in the library.

* `environment` is where your development code lives (CSS frameworks, demo code, mocks etc.). Contents will not be bundled inside library. `src/index.tsx` defines what CRA will render in browser during development.

