## About hyperlight

Hyperlight is a lightweight framework based on [Hyperapp]() and [tinyhttp](https://github.com/talentlessguy/tinyhttp). 

It is targeted to build exclusively to ESM and is written in TypeScript. It supports JSX syntax and regular HyperScript, as well as [Typescript](https://www.typescriptlang.org/) and regular JavaScript.

The framework supports styling with CSS imports, as well as pre-processors which can be accomplished using [Esbuild plugins](https://esbuild.github.io/plugins/#finding-plugins) (example: [Stylus plugin](https://github.com/ym-project/esbuild-stylus-loader))

## Project setup
### Automated installation using `create-hyperlight-app`

> This is still work in progress, checkout [#4](../../issues/4) for progress status

### Manual Installation

For basic framework functioning you'll need the `hyperlight` and the `hyperapp` package:

```sh
NPM:
$ npm install hyperlight hyperapp

YARN:
$ yarn add hyperlight hyperapp

PNPM:
$ pnpm install hyperlight hyperapp
```

#### JSX

If you want to write code with the JSX syntax you'll also have to install the `@hyperlight/jsx` package:
```
npm install @hyperlight/jsx
```

## CLI

There are a few commands that you need to remember (or can just write down in the package.json):

### Development
#### `hyperlight dev --host [host] --port [port] --directory [directory]`

Start the development server with live reload and no caching / static generation, the arguments are:
- __--host__: this is the IP or FQDN where the http server will try to listen.
- __--port__: this is the port where the server will try to listen (remember that non-sudo users can't listen on ports below `1024`)
- __--directory__: the process will chdir (change the current working directory) to it if this option is specified

### Production
#### `hyperlight build [directory]`

Build the current directory, or a given `[directory]` if specified, making it ready for production via `hyperlight serve`.

At this point the `src/` is not needed anymore, so if you want to exclude it from a docker image, for example, you can do it. Remember tho to inclue the directory `.cache/` as the built files are outputted there.

### `hyperlight serve --host [host] --port [port] --directory [directory] --disable-cache`

Starts the production-ready web server (built with [tinyhttp](https://github.com/talentlessguy/tinyhttp/)), the arguments are:
- __--host__: Same as [development](#development)
- __--port__: Same as [development](#development)
- __--directory__: Same as [development](#development)
- __--disable-cache__: Disable the browser headers responsible for browser cachine. This is useful if you already have a reverse proxy and don't want to interfere with its headers