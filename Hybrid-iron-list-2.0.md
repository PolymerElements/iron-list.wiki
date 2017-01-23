# Requirements to make iron-list 2.0 work with Polymer 1.0:

1. Templatizer:

Dependency in v2:
```js
const templatizer = new Polymer.Templatizer();
this._ctor = templatizer.templatize(this._template, {
  instanceProps: instanceProps,
  fwdHostPropToInstance: this._fwdHostPropToInstance.bind(this),
  fwdInstancePropToHost: this._fwdInstancePropToHost.bind(this)
});
```

Dependency in v1:
```js
behaviors: [
 Polymer.Templatizer
]
```

Stamping a template in v2:
```js
 var stampedTemplate = new this._ctor(this);
```

Stamping a template in v1:
```js
 var stampedTemplate = this.stamp(null);
```
