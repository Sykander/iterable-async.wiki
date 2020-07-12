`AsyncArrays` are used to store multiple values in a single variable for later use with asynchronous methods.

## Description

An `AsyncArray` is just like a regular [`Array`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array), except it also comes with additional asynchronous methods.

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

* [Async Filter](#user-content-async-filter)
* [Async Find Index](#user-content-async-find-index)
* [Async Find](#user-content-async-find)
* [Async For Each](#user-content-async-for-each)
* [Async Map Sort](#user-content-async-map-sort)
* [Async Map](#user-content-async-map)
* [Async Reduce](#user-content-async-reduce)
* [Async Sort](#user-content-async-sort)

## AsyncArray instances

pending

## Instance Methods

pending

## Examples

pending