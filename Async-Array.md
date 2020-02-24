`AsyncArrays` are used to store multiple values in a single variable for later use with asynchronous methods.

## Description

An `AsyncArray` is just like a regular `[Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)`, except it also comes with additional asynchronous methods.

## Common Operations

``` javascript
// Sending updates to multiple apis
const update = "Important message!";
await AsyncArray.from(['foo.bar', 'baz.qux']).asyncForEach(async api => {
  await http.post(api, update);
});
```

## Constructor

**`AsyncArray()`**

Creates `AsyncArray` object.

## Static Methods

pending

## AsyncArray instances

pending

## Instance Methods

pending

## Examples

pending