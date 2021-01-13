## About Hyperlight

Hyperlight is a lightweight framework based on [Hyperapp]() and [tinyhttp](https://github.com/talentlessguy/tinyhttp). 

It is targeted to build exclusively to ESM and is written in TypeScript. It supports JSX syntax and regular HyperScript, as well as [TypeScript](https://www.typescriptlang.org/) and regular JavaScript.

The framework supports styling with CSS imports, as well as pre-processors which can be accomplished using [Esbuild plugins](https://esbuild.github.io/plugins/#finding-plugins) (example: [Stylus plugin](https://github.com/ym-project/esbuild-stylus-loader))

## Project setup

### Automated installation using `create-hyperlight-app`

> This is still work in progress, checkout [#4](../../issues/4) for progress status

### Manual Installation

For basic framework functioning you'll need the `hyperlight` and the `hyperapp` package:

```sh
# npm
$ npm i hyperlight hyperapp

# yarn
$ yarn add hyperlight hyperapp

# pnpm
$ pnpm i hyperlight hyperapp
```

#### JSX

To enable JSX support install the `@hyperlight/jsx` package:
```
$ npm install @hyperlight/jsx
```

And import `jsx` function on top of page file:

```jsx
import { jsx } from '@hyperlight/jsx'

export default () => <h1>Hello World</h1>
```

## CLI

There are a few commands that you need to remember (or can just write down in the package.json):

### Development
#### `hyperlight dev --host [host] --port [port] --directory [directory]`

Start the development server with live reload and no caching / static generation, the arguments are:
- __--host__: IP or FQDN the http server will listen on.
- __--port__: HTTP server port
- __--directory__: project directory

### Production
#### `hyperlight build [directory]`

Build the current directory, or a given `[directory]` if specified, making it ready for production via `hyperlight serve`.

The build result will be located in the `.cache` folder.

### `hyperlight serve --host [host] --port [port] --directory [directory] --disable-cache`

Starts the production-ready web server (built with [tinyhttp](https://github.com/talentlessguy/tinyhttp/)), the arguments are:
- __--host__: Same as [development](#development)
- __--port__: Same as [development](#development)
- __--directory__: Same as [development](#development)
- __--disable-cache__: Disable the browser headers responsible for browser caching. This is useful when reverse proxy already sets it's own cache headers

### `hyperlight export --directory [directory] --output [directory]]`

Export the project into a ready-to-serve directory. Currently doesn't support slugs, check [#24](../../issues/24) for status, the arguments are:

- __--directory__: Same as [development](#development)
- __--output__: Output directory, default is `dist/`

## Creating pages

`pages/` is the directory that must contain all the files that have to be bundled. 

Each file must default export either JSX or hyperscript like this:

```tsx
import { jsx } from '@hyperlight/jsx'

export default (state: any) => <h1>Hello World: {state.name}</h1>

export const getInitialState = () => ({
  name: "Pietro"
})
```

As you can see the `getInitialState` function returns an object which represents the state that will be used by the app and the server-side renderer.

## Data fetching

There are two ways to fetch data server-side:
- `getInitialState`
- `getServerSideState`

### `getInitialState`

```tsx
export const getInitialState = () => ({
  state1: "state text",
  state2: {
    key1: "Hello",
    key2: "World",
  }
})
```

__getInitialState__ is an exported function that must return an object representing the initial state of the page. 

It does not get called with any parameters. 

Runs once in production and each time the page is requested during development.

More about `getInitialState` [here](insertlink) (not yet written)

### `getInitialState`

```tsx
export const getInitialState = (ctx: Context) => ({
  state: {
    state1: "Hello World"
  }
})
```

__getServerSideState__ is another exported function that must return a [ServerSideState](insertlink) (not yet written)

It get called with a [Context](insertlink) (not yet written) parameter, an object that contains a [Request](https://tinyhttp.v1rtl.site/docs#request) and a [Response](https://tinyhttp.v1rtl.site/docs#response)

It gets runt every time the page is requested, both in production and development.

More about `getServerSideState` [here](insertlink) (not yet written)