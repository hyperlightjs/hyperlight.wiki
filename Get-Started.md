## About hyperlight

Hyperlight is a lightweight framework based on hyperapp and tinyhttp. It is targeted to build exclusively to ESM and is written in typescript. This doesn't mean you can't use it with regular javascript! You can even use it just by writing [hyperscript](https://github.com/BRA1L0R/hyperlight/tree/master/examples/hyperscript) (without jsx).

## Installation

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