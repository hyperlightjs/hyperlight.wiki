## About hyperlight

Hyperlight is a lightweight framework based on hyperapp and tinyhttp. 

It is targeted to build exclusively to ESM and is written in typescript. It supports JSX syntax and regular hyperscript, as well as typescript and regular javascript. 

You can import CSS files for styling but you can also use a pre-processor through esbuild plugins like [this one](https://github.com/ym-project/esbuild-stylus-loader)

## Manual Installation

For basic framework functioning you'll need the `hyperlight` and the `hyperapp` package:

```
NPM:
$ npm install hyperlight hyperapp

YARN:
$ yarn add hyperlight hyperapp

PNPM:
$ pnpm install hyperlight hyperapp
```

_(from now on I'm gonna show only the npm example)_

### JSX

If you want to write code with the JSX syntax you'll also have to install the `@hyperlight/jsx` package:
```
npm install @hyperlight/jsx
```

## Automated setup using `create-hyperlight-app`

