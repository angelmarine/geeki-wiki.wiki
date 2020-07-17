## What is Babel?
- Babel is a transpiler (special type of compiler that translates high-level to high-level).
- Babel understands **JSX** (which is an extended version of Javascript that is convenient for implementing React.js) and converts it to a format that can run on browser, **Javascript**.
- But it is just like an empty compiling container, so it needs to be given specific configurations/rules to compile.
- In Babel, configurations/rules are provided as **presets** or **plug-ins**.

```
o Preset: a set of plugins used to support particular language features

Examples)
- "es2015": Adds support for ES2015 (or ES6) JavaScript
- "react": Adds support for JSX


o Plugin: for more specific and different uses (such as transform, misc, syntax)
```

## Presets and plugins can be configured in two ways 

1. Using **.babelrc** file
```javascript
{
  "presets": [
    "es2015",
    "react",
    "stage-3"
  ],
  "plugins": ["transform-class-properties"]
}
```

2. Using **package.json** file
```javascript
{
  "babel": {      // nest configurations under "babel"
    "presets": [
      "es2015",
      "react",
      "stage-3"
    ],
    "plugins": ["transform-class-properties"]
  }
}
```