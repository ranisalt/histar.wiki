What are iterators?
-------------------

In JavaScript, an iterator is an object that defines a sequence and potentially a return value upon its termination. It is used to iterate over collections of data, such as arrays, maps, and sets, and provides a way to access each element of the collection one at a time.

Iterators work by providing a `next()` method, which returns an object with two properties: `value` and `done`. The `value` property contains the current value of the iteration, while the `done` property is a boolean flag that indicates whether the iteration is complete.

Iterators are used in JavaScript in conjunction with the `for...of` loop, which provides a convenient way to iterate over a collection of data. The `for...of` loop automatically calls the `next()` method on the iterator until the `done` flag is set to true.

Iterators are also useful for creating custom iterable objects. To do this, an object must implement a method named `[Symbol.iterator]`, which returns an iterator object. This allows custom objects to be iterated over using the `for...of` loop.

Overall, iterators provide a powerful and flexible way to iterate over collections of data in JavaScript, and they are an important part of the language's built-in iteration capabilities.

Here's how you can create an iterator in JavaScript:

1. Define an object with a property called `[Symbol.iterator]`. The value of this property should be a function that returns an iterator object.

```javascript
const myIterable = {
  [Symbol.iterator]: function* () {
    yield 1;
    yield 2;
    yield 3;
  }
}
```

In this example, we have defined an object called `myIterable` that has a `[Symbol.iterator]` property. The value of this property is a generator function that returns an iterator object.

2. Define a function that uses the iterator to loop through the elements of the iterable.

```javascript
function iterateMyIterable() {
  for (let value of myIterable) {
    console.log(value);
  }
}
```

In this example, we have defined a function called `iterateMyIterable` that uses a `for...of` loop to iterate through the elements of `myIterable`.

3. Call the function to iterate through the iterable.

```javascript
iterateMyIterable();
// Output: 1, 2, 3
```

When you call `iterateMyIterable`, it will loop through the elements of `myIterable` and print their values to the console.

Note that in this example, we used a generator function to create the iterator object. However, you can also create an iterator object using an object with a `next()` method that returns an object with a value property and a done property. See how it is done in [`src/range.ts`](https://github.com/ranisalt/histar/blob/19f408952c42324f5db943fb836b9f57186c3c5b/src/range.ts#L59-L84).
