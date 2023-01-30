# histar

## Table of contents

### Functions

- [all](#all)
- [any](#any)
- [chunk](#chunk)
- [compact](#compact)
- [drop](#drop)
- [dropWhile](#dropwhile)
- [enumerate](#enumerate)
- [every](#every)
- [fill](#fill)
- [filter](#filter)
- [find](#find)
- [findIndex](#findindex)
- [findLast](#findlast)
- [findLastIndex](#findlastindex)
- [first](#first)
- [flatMap](#flatmap)
- [flatMapDeep](#flatmapdeep)
- [flatMapDepth](#flatmapdepth)
- [flatten](#flatten)
- [flattenDeep](#flattendeep)
- [flattenDepth](#flattendepth)
- [head](#head)
- [includes](#includes)
- [indexOf](#indexof)
- [initial](#initial)
- [last](#last)
- [lastIndexOf](#lastindexof)
- [map](#map)
- [max](#max)
- [maxBy](#maxby)
- [min](#min)
- [minBy](#minby)
- [nth](#nth)
- [range](#range)
- [rangeRight](#rangeright)
- [reduce](#reduce)
- [reject](#reject)
- [some](#some)
- [sum](#sum)
- [tail](#tail)
- [take](#take)
- [takeWhile](#takewhile)
- [times](#times)
- [without](#without)
- [zip](#zip)
- [zipWith](#zipwith)

## Functions

### all

▸ **all**<`T`\>(`iterable`, `predicate`): `boolean`

Checks if `predicate` returns truthy for **all** elements of `iterable`.
Iteration is stopped once `predicate` returns falsey. The predicate is
invoked with three arguments: (value, index, iterable).

**Note:** This method returns `true` for
[empty iterables](https://en.wikipedia.org/wiki/Empty_set) because
[everything is true](https://en.wikipedia.org/wiki/Vacuous_truth) of
elements of empty iterables.

**`Example`**

```ts
every([true, 1, null, 'yes'], Boolean)
// => false
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to iterate over. |
| `predicate` | (`element`: `T`) => `boolean` |  |

#### Returns

`boolean`

Returns `true` if all elements pass the predicate check,
  else `false`.

#### Defined in

[every.ts:21](https://github.com/ranisalt/histar/blob/ff7bd45/src/every.ts#L21)

___

### any

▸ **any**<`T`\>(`iterable`, `predicate`): `boolean`

Checks if `predicate` returns truthy for **any** element of `iterable`.
Iteration is stopped once `predicate` returns truthy. The predicate is
invoked with one argument: (value).

**`Example`**

```ts
[...some([null, 0, 'yes', false], Boolean)]
// => true
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to iterate over. |
| `predicate` | (`element`: `T`) => `boolean` |  |

#### Returns

`boolean`

Returns `true` if any element passes the predicate check, else
  `false`.

#### Defined in

[some.ts:16](https://github.com/ranisalt/histar/blob/ff7bd45/src/some.ts#L16)

___

### chunk

▸ **chunk**<`T`\>(`iterable`, `size`): `Generator`<`Iterable`<`T`\>\>

Creates an iterable of elements split into groups the length of `size`. If
`iterable` can't be split evenly, the final chunk will be the remaining
elements.

**`Example`**

```ts
[...chunk(['a', 'b', 'c', 'd'], 2)]
// => [['a', 'b'], ['c', 'd']]

[...chunk(['a', 'b', 'c', 'd'], 3)]
// => [['a', 'b', 'c'], ['d']]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to process. |
| `size` | `number` | The length of each chunk |

#### Returns

`Generator`<`Iterable`<`T`\>\>

Returns the new iterable of chunks.

#### Defined in

[chunk.ts:22](https://github.com/ranisalt/histar/blob/ff7bd45/src/chunk.ts#L22)

___

### compact

▸ **compact**<`T`\>(`iterable`): `Generator`<`T`, `any`, `unknown`\>

Creates an iterable with all falsy values removed. The values `false`,
`null`, `0`, `""`, `undefined`, and `NaN` are considered falsy.

**`Example`**

```ts
[...compact([0, 1, false, 2, '', 3])]
// => [1, 2, 3]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to compact. |

#### Returns

`Generator`<`T`, `any`, `unknown`\>

Returns the new iterable of filtered values.

#### Defined in

[filter.ts:62](https://github.com/ranisalt/histar/blob/ff7bd45/src/filter.ts#L62)

___

### drop

▸ **drop**<`T`\>(`iterable`, `n`): `Generator`<`T`, `any`, `unknown`\>

Creates a slice of `iterable` with `n` elements dropped from the beginning.

**`Example`**

```ts
[...drop([1, 2, 3])]
// => [2, 3]

[...drop([1, 2, 3], 2)]
// => [3]

[...drop([1, 2, 3], 5)]
// => []

[...drop([1, 2, 3], 0)]
// => [1, 2, 3]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to query. |
| `n` | `number` | The number of elements to drop. |

#### Returns

`Generator`<`T`, `any`, `unknown`\>

Returns the slice of `iterable`.

#### Defined in

[drop-while.ts:63](https://github.com/ranisalt/histar/blob/ff7bd45/src/drop-while.ts#L63)

___

### dropWhile

▸ **dropWhile**<`T`\>(`iterable`, `predicate`): `Generator`<`T`\>

Creates a slice of `iterable` excluding elements dropped from the beginning.
Elements are dropped until `predicate` returns falsy. The iteratee is invoked
with one argument: (value).

**`Example`**

```ts
const users = [
  { 'user': 'barney',  'active': true },
  { 'user': 'fred',    'active': true },
  { 'user': 'pebbles', 'active': false }
]

[...dropWhile(users, ({ active }) => active)]
// => [{ 'user': 'pebbles', 'active': false }]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to query. |
| `predicate` | (`element`: `T`) => `boolean` |  |

#### Returns

`Generator`<`T`\>

Returns the slice of `iterable`.

#### Defined in

[drop-while.ts:21](https://github.com/ranisalt/histar/blob/ff7bd45/src/drop-while.ts#L21)

___

### enumerate

▸ **enumerate**<`T`\>(`iterable`, `start?`): `Iterable`<[`number`, `T`]\>

Enumerate an iterable, starting from a given number.

**`See`**

[range](#range)

**`Example`**

```ts
[...enumerate(['a', 'b', 'c'])]
// => [[0, 'a'], [1, 'b'], [2, 'c']]

[...enumerate(['a', 'b', 'c'], 1)]
// => [[1, 'a'], [2, 'b'], [3, 'c']]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | `undefined` | The iterable to enumerate. |
| `start` | `number` | `0` | The number to start from. |

#### Returns

`Iterable`<[`number`, `T`]\>

Returns an iterable of tuples, where the first element is the index
  and the second element is the value.

#### Defined in

[enumerate.ts:21](https://github.com/ranisalt/histar/blob/ff7bd45/src/enumerate.ts#L21)

___

### every

▸ **every**<`T`\>(`iterable`, `predicate`): `boolean`

Checks if `predicate` returns truthy for **all** elements of `iterable`.
Iteration is stopped once `predicate` returns falsey. The predicate is
invoked with three arguments: (value, index, iterable).

**Note:** This method returns `true` for
[empty iterables](https://en.wikipedia.org/wiki/Empty_set) because
[everything is true](https://en.wikipedia.org/wiki/Vacuous_truth) of
elements of empty iterables.

**`Example`**

```ts
every([true, 1, null, 'yes'], Boolean)
// => false
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to iterate over. |
| `predicate` | (`element`: `T`) => `boolean` |  |

#### Returns

`boolean`

Returns `true` if all elements pass the predicate check,
  else `false`.

#### Defined in

[every.ts:21](https://github.com/ranisalt/histar/blob/ff7bd45/src/every.ts#L21)

___

### fill

▸ **fill**<`T`, `U`\>(`iterable`, `value`, `start?`, `end?`): `Generator`<`T` \| `U`\>

Fills elements of `iterable` with `value` from `start` up to, but not
including, `end`.

**`Example`**

```ts
[...fill([1, 2, 3], 'a')]
// => ['a', 'a', 'a']

[...fill(Array(3), 2)]
// => [2, 2, 2]

[...fill([4, 6, 8, 10], '*', 1, 3)]
// => [4, '*', '*', 10]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |
| `U` | The type of the value to fill the iterable with. |

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | `undefined` | The iterable to fill. |
| `value` | `U` | `undefined` | The value to fill `iterable` with. |
| `start` | `number` | `0` | The start position. |
| `end` | `number` | `Number.MAX_SAFE_INTEGER` | The end position. |

#### Returns

`Generator`<`T` \| `U`\>

Returns the filled iterable.

#### Defined in

[fill.ts:23](https://github.com/ranisalt/histar/blob/ff7bd45/src/fill.ts#L23)

___

### filter

▸ **filter**<`T`\>(`iterable`, `predicate`): `Generator`<`T`, `any`, `unknown`\>

Iterates over elements of `iterable`, returning an iterable of all elements
`predicate` returns truthy for. The iteratee is invoked with one argument:
(value).

**`See`**

[reject](#reject)

**`Example`**

```ts
const users = [
  { 'user': 'barney', 'active': true },
  { 'user': 'fred',   'active': false }
]

[...filter(users, ({ active }) => active)]
// => [{ 'user': 'barney', 'active': true }]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to iterate over. |
| `predicate` | (`element`: `T`) => `boolean` |  |

#### Returns

`Generator`<`T`, `any`, `unknown`\>

Returns the new filtered iterable.

#### Defined in

[filter.ts:23](https://github.com/ranisalt/histar/blob/ff7bd45/src/filter.ts#L23)

▸ **filter**<`T`, `S`\>(`iterable`, `predicate`): `Generator`<`S`, `any`, `unknown`\>

Iterates over elements of `iterable`, returning an iterable of all elements
`predicate` returns truthy for. The iteratee is invoked with one argument:
(value).

**`See`**

[reject](#reject)

**`Example`**

```ts
const users = [
  { 'user': 'barney', 'active': true },
  { 'user': 'fred',   'active': false }
]

[...filter(users, ({ active }) => active)]
// => [{ 'user': 'barney', 'active': true }]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |
| `S` | The type of the elements in the result iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to iterate over. |
| `predicate` | (`element`: `T`) => element is S | **`Remarks`** Read more about narrowing: [Using type predicates @ typescriptlang.org](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#using-type-predicates) |

#### Returns

`Generator`<`S`, `any`, `unknown`\>

Returns the new filtered iterable.

#### Defined in

[filter.ts:31](https://github.com/ranisalt/histar/blob/ff7bd45/src/filter.ts#L31)

___

### find

▸ **find**<`T`\>(`iterator`, `predicate`): `undefined` \| `T`

Iterates over elements of `iterable`, returning the first element `predicate`
returns truthy for. The predicate is invoked with one argument: (value).

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterator` | `Iterator`<`T`, `any`, `undefined`\> | The iterator to query. |
| `predicate` | (`element`: `T`) => `boolean` |  |

#### Returns

`undefined` \| `T`

Returns the matched element, else `undefined`.

#### Defined in

[find.ts:10](https://github.com/ranisalt/histar/blob/ff7bd45/src/find.ts#L10)

___

### findIndex

▸ **findIndex**<`T`\>(`iterable`, `predicate`): `number`

This method is like [`find`](#find) except that it returns the index of the
first element `predicate` returns truthy for instead of the element itself.

**`Example`**

```ts
findIndex(users, ({ user }) => user === 'fred');
// => 1
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to inspect. |
| `predicate` | (`element`: `T`) => `boolean` |  |

#### Returns

`number`

Returns the index of the found element, else `-1`.

#### Defined in

[find-index.ts:14](https://github.com/ranisalt/histar/blob/ff7bd45/src/find-index.ts#L14)

___

### findLast

▸ **findLast**<`T`\>(`iterable`, `predicate`): `undefined` \| `T`

This method is like `find` except that it iterates over elements of
`iterable` from right to left.

**`See`**

[find](#find), [findIndex](#findindex), [findLastIndex](#findlastindex)

**`Example`**

```ts
findLast([1, 2, 3, 4], n => n % 2 == 1)
// => 3
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to inspect. |
| `predicate` | (`element`: `T`) => `boolean` |  |

#### Returns

`undefined` \| `T`

Returns the matched element, else `undefined`.

#### Defined in

[find-last.ts:15](https://github.com/ranisalt/histar/blob/ff7bd45/src/find-last.ts#L15)

___

### findLastIndex

▸ **findLastIndex**<`T`\>(`iterable`, `predicate`): `number`

This method is like `findIndex` except that it iterates over elements of
`iterable` from right to left.

**`See`**

[find](#find), [findIndex](#findindex), [findLast](#findlast)

**`Example`**

```ts
const users = [
  { 'user': 'barney',  'active': true },
  { 'user': 'fred',    'active': false },
  { 'user': 'pebbles', 'active': false }
]

findLastIndex(users, ({ user }) => user == 'pebbles')
// => 2
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to inspect. |
| `predicate` | (`element`: `T`) => `boolean` |  |

#### Returns

`number`

Returns the index of the found element, else `-1`.

#### Defined in

[find-last-index.ts:21](https://github.com/ranisalt/histar/blob/ff7bd45/src/find-last-index.ts#L21)

___

### first

▸ **first**<`T`\>(`iterable`): `undefined` \| `T`

Gets the first element of `iterable`.

**`See`**

[last](#last)

**`Example`**

```ts
head([1, 2, 3])
// => 1

head([])
// => undefined
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to query. |

#### Returns

`undefined` \| `T`

Returns the first element of `iterable`.

#### Defined in

[head.ts:16](https://github.com/ranisalt/histar/blob/ff7bd45/src/head.ts#L16)

___

### flatMap

▸ **flatMap**<`T`, `U`\>(`iterable`, `predicate`): `Generator`<`U`, `any`, `unknown`\>

Creates a flattened iterable of values by running each element in `iterable`
thru `iteratee` and flattening the mapped results. The iteratee is invoked
with one argument: (value).

**`See`**

[flatMapDeep](#flatmapdeep), [flatMapDepth](#flatmapdepth), [flatten](#flatten), [flattenDeep](#flattendeep), [flattenDepth](#flattendepth), [map](#map)

**`Example`**

```ts
const duplicate = (n) => [n, n]

[...flatMap([1, 2], duplicate)]
// => [1, 1, 2, 2]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |
| `U` | The type of the elements in the result iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to iterate over. |
| `predicate` | (`element`: `T`) => `U` |  |

#### Returns

`Generator`<`U`, `any`, `unknown`\>

Returns the new flattened iterable.

#### Defined in

[flat-map.ts:50](https://github.com/ranisalt/histar/blob/ff7bd45/src/flat-map.ts#L50)

___

### flatMapDeep

▸ **flatMapDeep**<`T`, `U`\>(`iterable`, `predicate`): `Generator`<`U`, `any`, `unknown`\>

This method is like `flatMap` except that it recursively flattens the mapped
results.

**`See`**

[flatMap](#flatmap), [flatMapDepth](#flatmapdepth), [flatten](#flatten), [flattenDeep](#flattendeep), [flattenDepth](#flattendepth), [map](#map)

**`Example`**

```ts
const duplicate = (n) => [[[n, n]]]

[...flatMapDeep([1, 2], duplicate)]
// => [1, 1, 2, 2]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |
| `U` | The type of the elements in the result iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | - |
| `predicate` | (`element`: `T`) => `U` |  |

#### Returns

`Generator`<`U`, `any`, `unknown`\>

Returns the new flattened iterable.

#### Defined in

[flat-map.ts:76](https://github.com/ranisalt/histar/blob/ff7bd45/src/flat-map.ts#L76)

___

### flatMapDepth

▸ **flatMapDepth**<`T`, `U`\>(`iterable`, `predicate`, `depth`): `Generator`<`U`, `any`, `unknown`\>

This method is like `flatMap` except that it recursively flattens the mapped
results up to `depth` times.

**`See`**

[flatMap](#flatmap), [flatMapDeep](#flatmapdeep), [flatten](#flatten), [flattenDeep](#flattendeep), [flattenDepth](#flattendepth), [map](#map)

**`Example`**

```ts
const duplicate = (n) => [[[n, n]]]

[...flatMapDepth([1, 2], duplicate, 2)]
// => [[1, 1], [2, 2]]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |
| `U` | The type of the elements in the result iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | - |
| `predicate` | (`element`: `T`) => `U` |  |
| `depth` | `number` | The maximum recursion depth. |

#### Returns

`Generator`<`U`, `any`, `unknown`\>

Returns the new flattened iterable.

#### Defined in

[flat-map.ts:22](https://github.com/ranisalt/histar/blob/ff7bd45/src/flat-map.ts#L22)

___

### flatten

▸ **flatten**<`T`\>(`iterable`): `Generator`<`T` \| `Iterable`<`T`\>, `any`, `unknown`\>

Flattens `iterable` a single level deep.

**`See`**

[flatMap](#flatmap), [flatMapDeep](#flatmapdeep), [flatMapDepth](#flatmapdepth), [flattenDeep](#flattendeep), [flattenDepth](#flattendepth)

**`Example`**

```ts
[...flatten([1, [2, [3, [4]], 5]])]
// => [1, 2, [3, [4]], 5]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T` \| `Iterable`<`T`\>\> | The iterable to flatten. |

#### Returns

`Generator`<`T` \| `Iterable`<`T`\>, `any`, `unknown`\>

Returns the new flattened iterable.

#### Defined in

[flatten.ts:61](https://github.com/ranisalt/histar/blob/ff7bd45/src/flatten.ts#L61)

___

### flattenDeep

▸ **flattenDeep**<`T`\>(`iterable`): `Generator`<`T` \| `Iterable`<`T`\>, `any`, `unknown`\>

Recursively flattens `iterable`.

**`See`**

[flatMap](#flatmap), [flatMapDeep](#flatmapdeep), [flatMapDepth](#flatmapdepth), [flatten](#flatten), [flattenDepth](#flattendepth)

**`Example`**

```ts
[...flattenDeep([1, [2, [3, [4]], 5]])]
// => [1, 2, 3, 4, 5]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T` \| `Iterable`<`T`\>\> | The iterable to flatten. |

#### Returns

`Generator`<`T` \| `Iterable`<`T`\>, `any`, `unknown`\>

Returns the new flattened iterable.

#### Defined in

[flatten.ts:46](https://github.com/ranisalt/histar/blob/ff7bd45/src/flatten.ts#L46)

___

### flattenDepth

▸ **flattenDepth**<`T`\>(`iterable`, `depth`): `Generator`<`T`\>

Recursively flatten `iterable` up to `depth` times.

**`See`**

[flatMap](#flatmap), [flatMapDeep](#flatmapdeep), [flatMapDepth](#flatmapdepth), [flattenDeep](#flattendeep)

**`Example`**

```ts
const iterable = [1, [2, [3, [4]], 5]]

[...flattenDepth(iterable, 1)]
// => [1, 2, [3, [4]], 5]

[...flattenDepth(iterable, 2)]
// => [1, 2, 3, [4], 5]
```

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to flatten. |
| `depth` | `number` | The maximum recursion depth. |

#### Returns

`Generator`<`T`\>

Returns the new flattened iterable.

#### Defined in

[flatten.ts:20](https://github.com/ranisalt/histar/blob/ff7bd45/src/flatten.ts#L20)

___

### head

▸ **head**<`T`\>(`iterable`): `undefined` \| `T`

Gets the first element of `iterable`.

**`See`**

[last](#last)

**`Example`**

```ts
head([1, 2, 3])
// => 1

head([])
// => undefined
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to query. |

#### Returns

`undefined` \| `T`

Returns the first element of `iterable`.

#### Defined in

[head.ts:16](https://github.com/ranisalt/histar/blob/ff7bd45/src/head.ts#L16)

___

### includes

▸ **includes**<`T`\>(`iterable`, `value`): `boolean`

Checks if `value` is in `iterable` using `===` for equality comparisons.

**`Example`**

```ts
includes([1, 2, 3], 1)
// => true

includes([1, 2, 3], 1, 2)
// => false
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to inspect. |
| `value` | `T` | The value to search for. |

#### Returns

`boolean`

Returns `true` if `value` is found, else `false`.

#### Defined in

[find-index.ts:66](https://github.com/ranisalt/histar/blob/ff7bd45/src/find-index.ts#L66)

___

### indexOf

▸ **indexOf**<`T`\>(`iterable`, `value`): `number`

Gets the index at which the first occurrence of `value` is found in
`iterable` using `===` for equality comparisons.

**`Example`**

```ts
indexOf([1, 2, 1, 2], 2)
// => 1
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to inspect. |
| `value` | `T` | The value to search for. |

#### Returns

`number`

Returns the index of the matched value, else `-1`.

#### Defined in

[find-index.ts:48](https://github.com/ranisalt/histar/blob/ff7bd45/src/find-index.ts#L48)

___

### initial

▸ **initial**<`T`\>(`iterable`): `Generator`<`T`\>

Gets all but the last element of `iterable`.

**`Example`**

```ts
[...initial([1, 2, 3])]
// => [1, 2]
```

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to query. |

#### Returns

`Generator`<`T`\>

Returns the slice of `iterable`.

#### Defined in

[initial.ts:11](https://github.com/ranisalt/histar/blob/ff7bd45/src/initial.ts#L11)

___

### last

▸ **last**<`T`\>(`iterable`): `undefined` \| `T`

Gets the last element of `iterable`.

**`Example`**

```ts
last([1, 2, 3])
// => 3
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to query. |

#### Returns

`undefined` \| `T`

Returns the last element of `iterable`.

#### Defined in

[last.ts:12](https://github.com/ranisalt/histar/blob/ff7bd45/src/last.ts#L12)

___

### lastIndexOf

▸ **lastIndexOf**<`T`\>(`iterable`, `value`): `number`

This method is like `indexOf` except that it iterates over elements of
`iterable` from right to left.

**`Example`**

```ts
lastIndexOf([1, 2, 1, 2], 2)
// => 3
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to inspect. |
| `value` | `T` | The value to search for. |

#### Returns

`number`

Returns the index of the matched value, else `-1`.

#### Defined in

[find-last-index.ts:56](https://github.com/ranisalt/histar/blob/ff7bd45/src/find-last-index.ts#L56)

___

### map

▸ **map**<`T`, `U`\>(`iterable`, `predicate`): `Generator`<`U`\>

Creates an iterable of values by running each element of `iterable` thru
`iteratee`. The iteratee is invoked with one argument: (value).

**`Example`**

```ts
const square = (n) => n * n

[...map([4, 8], square)]
// => [16, 64]
```

#### Type parameters

| Name |
| :------ |
| `T` |
| `U` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to iterate over. |
| `predicate` | (`element`: `T`) => `U` |  |

#### Returns

`Generator`<`U`\>

Returns the new mapped iterable.

#### Defined in

[map.ts:15](https://github.com/ranisalt/histar/blob/ff7bd45/src/map.ts#L15)

___

### max

▸ **max**<`T`\>(`iterable`): `T`

Computes the maximum value of `iteratee`.

**`Example`**

```ts
max([4, 2, 8, 6])
// => 8
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to iterate over. |

#### Returns

`T`

Returns the maximum value.

#### Defined in

[max.ts:43](https://github.com/ranisalt/histar/blob/ff7bd45/src/max.ts#L43)

___

### maxBy

▸ **maxBy**<`T`, `U`\>(`iterable`, `iteratee`): `T`

This method is like `max` except that it accepts `iteratee` which is invoked
for each element in `iteratee` to generate the criterion by which the value
is ranked. The iteratee is invoked with one argument: (value).

**`Example`**

```ts
const objects = [{ 'n': 1 }, { 'n': 2 }]

maxBy(objects, ({ n }) => n)
// => { 'n': 2 }
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |
| `U` | The type of the elements returned by the iteratee. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | - |
| `iteratee` | (`element`: `T`) => `U` |  |

#### Returns

`T`

Returns the maximum value.

#### Defined in

[max.ts:20](https://github.com/ranisalt/histar/blob/ff7bd45/src/max.ts#L20)

___

### min

▸ **min**<`T`\>(`iterable`): `T`

Computes the minimum value of `iterable`.

**`Example`**

```ts
min([4, 2, 8, 6])
// => 2
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to iterate over. |

#### Returns

`T`

Returns the minimum value.

#### Defined in

[min.ts:43](https://github.com/ranisalt/histar/blob/ff7bd45/src/min.ts#L43)

___

### minBy

▸ **minBy**<`T`, `U`\>(`iterable`, `iteratee`): `T`

This method is like `min` except that it accepts `iteratee` which is invoked
for each element in `iterable` to generate the criterion by which the value
is ranked. The iteratee is invoked with one argument: (value).

**`Example`**

```ts
const objects = [{ 'n': 1 }, { 'n': 2 }]

minBy(objects, ({ n }) => n)
// => { 'n': 1 }
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |
| `U` | The type of the elements returned by the iteratee. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to iterate over. |
| `iteratee` | (`element`: `T`) => `U` |  |

#### Returns

`T`

Returns the minimum value.

#### Defined in

[min.ts:20](https://github.com/ranisalt/histar/blob/ff7bd45/src/min.ts#L20)

___

### nth

▸ **nth**<`T`\>(`iterable`, `n`): `undefined` \| `T`

Gets the element at index `n` of `iterable`. If `n` is negative, the nth
element from the end is returned.

**`Example`**

```ts
const iterable = ['a', 'b', 'c', 'd']

nth(iterable, 1)
// => 'b'

nth(iterable, -2)
// => 'c'
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to query. |
| `n` | `number` | The index of the element to return. |

#### Returns

`undefined` \| `T`

Returns the nth element of `iterable`.

#### Defined in

[nth.ts:22](https://github.com/ranisalt/histar/blob/ff7bd45/src/nth.ts#L22)

___

### range

▸ **range**(`start`, `end?`, `step?`): `Range`

Creates an iterable of numbers (positive and/or negative) progressing from
`start` up to, but not including, `end`. A step of `-1` is used if a negative
`start` is specified without an `end` or `step`. If `end` is not specified,
it's set to `start`, and `start` is then set to `0`.

**Note:** JavaScript follows the IEEE-754 standard for resolving
floating-point values which can produce unexpected results.

**`See`**

[rangeRight](#rangeright)

**`Example`**

```ts
[...range(4)]
// => [0, 1, 2, 3]

[...range(-4)]
// => [0, -1, -2, -3]

[...range(1, 5)]
// => [1, 2, 3, 4]

[...range(0, 20, 5)]
// => [0, 5, 10, 15]

[...range(0, -4, -1)]
// => [0, -1, -2, -3]

[...range(1, 4, 0)]
// => [1, 1, 1]

[...range(0)]
// => []
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `start` | `number` | The start of the range. |
| `end?` | `number` | The end of the range. If `end` is not specified, it's set to `start`, and `start` is then set to `0`. |
| `step?` | `number` | The value to increment or decrement by. If `step` is not specified, it's set to `1` if `start` is less than `end`, otherwise `-1`. |

#### Returns

`Range`

Returns the range of numbers.

#### Defined in

[range.ts:51](https://github.com/ranisalt/histar/blob/ff7bd45/src/range.ts#L51)

___

### rangeRight

▸ **rangeRight**(`start`, `end?`, `step?`): `Range`

This method is like `range` except that it populates values in descending
order.

**`See`**

[range](#range)

**`Example`**

```ts
[...rangeRight(4)]
// => [3, 2, 1, 0]

[...rangeRight(-4)]
// => [-3, -2, -1, 0]

[...rangeRight(1, 5)]
// => [4, 3, 2, 1]

[...rangeRight(0, 20, 5)]
// => [15, 10, 5, 0]

[...rangeRight(0, -4, -1)]
// => [-3, -2, -1, 0]

[...rangeRight(1, 4, 0)]
// => [1, 1, 1]

[...rangeRight(0)]
// => []
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `start` | `number` | The start of the range. |
| `end?` | `number` | The end of the range. If `end` is not specified, it's set to `start`, and `start` is then set to `0`. |
| `step?` | `number` | The value to increment or decrement by. If `step` is not specified, it's set to `1` if `start` is less than `end`, otherwise `-1`. |

#### Returns

`Range`

Returns the range of numbers.

#### Defined in

[range.ts:138](https://github.com/ranisalt/histar/blob/ff7bd45/src/range.ts#L138)

___

### reduce

▸ **reduce**<`T`\>(`iterable`, `iteratee`): `T`

Reduces `iterable` to a value which is the accumulated result of running each
element in `iterable` thru `iteratee`, where each successive invocation is
supplied the return value of the previous. If `accumulator` is not given, the
first element of `iterable` is used as the initial value. The iteratee is
invoked with two arguments: (accumulator, value).

**`Example`**

```ts
reduce([1, 2], (sum, n) => sum + n, 0)
// => 3

reduce(Object.entries({ 'a': 1, 'b': 2, 'c': 1 }), (result, [value, key]) => {
  (result[value] || (result[value] = [])).push(key)
  return result
}, {})
// => { '1': ['a', 'c'], '2': ['b'] } (iteration order is not guaranteed)
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to iterate over. |
| `iteratee` | (`previousValue`: `T`, `currentValue`: `T`) => `T` |  |

#### Returns

`T`

Returns the accumulated value.

#### Defined in

[reduce.ts:26](https://github.com/ranisalt/histar/blob/ff7bd45/src/reduce.ts#L26)

▸ **reduce**<`T`, `Result`\>(`iterable`, `iteratee`, `initialValue`): `Result`

Reduces `iterable` to a value which is the accumulated result of running each
element in `iterable` thru `iteratee`, where each successive invocation is
supplied the return value of the previous. If `accumulator` is not given, the
first element of `iterable` is used as the initial value. The iteratee is
invoked with two arguments: (accumulator, value).

**`Example`**

```ts
reduce([1, 2], (sum, n) => sum + n, 0)
// => 3

reduce(Object.entries({ 'a': 1, 'b': 2, 'c': 1 }), (result, [value, key]) => {
  (result[value] || (result[value] = [])).push(key)
  return result
}, {})
// => { '1': ['a', 'c'], '2': ['b'] } (iteration order is not guaranteed)
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |
| `Result` | The type of the accumulated value. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to iterate over. |
| `iteratee` | (`previousValue`: `Result`, `currentValue`: `T`) => `Result` |  |
| `initialValue` | `Result` | The initial value. |

#### Returns

`Result`

Returns the accumulated value.

#### Defined in

[reduce.ts:36](https://github.com/ranisalt/histar/blob/ff7bd45/src/reduce.ts#L36)

___

### reject

▸ **reject**<`T`\>(`iterable`, `predicate`): `Generator`<`T`, `any`, `unknown`\>

The opposite of [`filter`](#filter), this method returns the elements
of `iterable` that `predicate` does **not** return truthy for.

**`Example`**

```ts
const users = [
  { 'user': 'barney', 'active': true },
  { 'user': 'fred', 'active': false }
]

[...reject(users, ({ active }) => active)]
// => [{ 'user': 'fred', 'active': false }]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | to iterate over. |
| `predicate` | (`element`: `T`) => `boolean` |  |

#### Returns

`Generator`<`T`, `any`, `unknown`\>

Returns the new filtered iterable.

#### Defined in

[filter.ts:83](https://github.com/ranisalt/histar/blob/ff7bd45/src/filter.ts#L83)

___

### some

▸ **some**<`T`\>(`iterable`, `predicate`): `boolean`

Checks if `predicate` returns truthy for **any** element of `iterable`.
Iteration is stopped once `predicate` returns truthy. The predicate is
invoked with one argument: (value).

**`Example`**

```ts
[...some([null, 0, 'yes', false], Boolean)]
// => true
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to iterate over. |
| `predicate` | (`element`: `T`) => `boolean` |  |

#### Returns

`boolean`

Returns `true` if any element passes the predicate check, else
  `false`.

#### Defined in

[some.ts:16](https://github.com/ranisalt/histar/blob/ff7bd45/src/some.ts#L16)

___

### sum

▸ **sum**(`iterable`): `undefined` \| `bigint`

Computes the sum of the values in `iterable`.

**`Example`**

```ts
sum([4, 2, 8, 6])
// => 20
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`bigint`\> | The iterable to iterate over. |

#### Returns

`undefined` \| `bigint`

Returns the sum.

#### Defined in

[sum.ts:14](https://github.com/ranisalt/histar/blob/ff7bd45/src/sum.ts#L14)

▸ **sum**(`iterable`, `start`): `bigint`

Computes the sum of the values in `iterable`.

**`Example`**

```ts
sum([4, 2, 8, 6])
// => 20
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`bigint`\> | The iterable to iterate over. |
| `start` | `bigint` | - |

#### Returns

`bigint`

Returns the sum.

#### Defined in

[sum.ts:15](https://github.com/ranisalt/histar/blob/ff7bd45/src/sum.ts#L15)

▸ **sum**(`iterable`): `undefined` \| `number`

Computes the sum of the values in `iterable`.

**`Example`**

```ts
sum([4, 2, 8, 6])
// => 20
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`number`\> | The iterable to iterate over. |

#### Returns

`undefined` \| `number`

Returns the sum.

#### Defined in

[sum.ts:16](https://github.com/ranisalt/histar/blob/ff7bd45/src/sum.ts#L16)

▸ **sum**(`iterable`, `start`): `number`

Computes the sum of the values in `iterable`.

**`Example`**

```ts
sum([4, 2, 8, 6])
// => 20
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`number`\> | The iterable to iterate over. |
| `start` | `number` | - |

#### Returns

`number`

Returns the sum.

#### Defined in

[sum.ts:17](https://github.com/ranisalt/histar/blob/ff7bd45/src/sum.ts#L17)

▸ **sum**(`iterable`): `undefined` \| `string`

Computes the sum of the values in `iterable`.

**`Example`**

```ts
sum([4, 2, 8, 6])
// => 20
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`string`\> | The iterable to iterate over. |

#### Returns

`undefined` \| `string`

Returns the sum.

#### Defined in

[sum.ts:18](https://github.com/ranisalt/histar/blob/ff7bd45/src/sum.ts#L18)

▸ **sum**(`iterable`, `start`): `string`

Computes the sum of the values in `iterable`.

**`Example`**

```ts
sum([4, 2, 8, 6])
// => 20
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`string`\> | The iterable to iterate over. |
| `start` | `string` | - |

#### Returns

`string`

Returns the sum.

#### Defined in

[sum.ts:19](https://github.com/ranisalt/histar/blob/ff7bd45/src/sum.ts#L19)

___

### tail

▸ **tail**<`T`\>(`iterable`): `Generator`<`T`, `any`, `unknown`\>

Gets all but the first element of `iterable`.

**`Example`**

```ts
[...tail([1, 2, 3])]
// => [2, 3]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to query. |

#### Returns

`Generator`<`T`, `any`, `unknown`\>

Returns the slice of `iterable`.

#### Defined in

[drop-while.ts:77](https://github.com/ranisalt/histar/blob/ff7bd45/src/drop-while.ts#L77)

___

### take

▸ **take**<`T`\>(`iterable`, `n`): `Generator`<`T`, `any`, `unknown`\>

Creates a slice of `iterable` with `n` elements taken from the beginning.

**`Example`**

```ts
[...take([1, 2, 3])]
// => [1]

[...take([1, 2, 3], 2)]
// => [1, 2]

[...take([1, 2, 3], 5)]
// => [1, 2, 3]

[...take([1, 2, 3], 0)]
// => []
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to query. |
| `n` | `number` | The number of elements to take. |

#### Returns

`Generator`<`T`, `any`, `unknown`\>

Returns the slice of `iterable`.

#### Defined in

[take-while.ts:62](https://github.com/ranisalt/histar/blob/ff7bd45/src/take-while.ts#L62)

___

### takeWhile

▸ **takeWhile**<`T`\>(`iterable`, `predicate`): `Generator`<`T`\>

Creates a slice of `iterable` with elements taken from the beginning.
Elements are taken until `predicate` returns falsey. The predicate is invoked
with one arguments: (value).

**`Example`**

```ts
const users = [
  { 'user': 'barney',  'active': true },
  { 'user': 'fred',    'active': true },
  { 'user': 'pebbles', 'active': false }
]

[...takeWhile(users, ({ active }) => active)]
// => [
  { 'user': 'barney',  'active': true },
  { 'user': 'fred',    'active': true }
]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to query. |
| `predicate` | (`element`: `T`) => `boolean` |  |

#### Returns

`Generator`<`T`\>

Returns the slice of `iterable`.

#### Defined in

[take-while.ts:24](https://github.com/ranisalt/histar/blob/ff7bd45/src/take-while.ts#L24)

___

### times

▸ **times**<`T`\>(`n`, `iteratee`): `Generator`<`T`, `any`, `unknown`\>

Invokes the iteratee `n` times, returning an iterable of the results of each
invocation. The iteratee is invoked with one argument: (index).

**`Example`**

```ts
[...times(3, String)]
// => ['0', '1', '2']

[...times(4, () => 0)]
// => [0, 0, 0, 0]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `n` | `number` | The number of times to invoke `iteratee`. |
| `iteratee` | (`element`: `number`) => `T` |  |

#### Returns

`Generator`<`T`, `any`, `unknown`\>

Returns the iterable of results.

#### Defined in

[times.ts:20](https://github.com/ranisalt/histar/blob/ff7bd45/src/times.ts#L20)

___

### without

▸ **without**<`T`\>(`iterable`, `...values`): `Generator`<`T`, `any`, `unknown`\>

Creates an iterable excluding all given values using `===` for equality
comparisons.

**`Example`**

```ts
[...without([2, 1, 2, 3], 1, 2)]
// => [3]
```

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable` | `Iterable`<`T`\> | The iterable to inspect. |
| `...values` | `T`[] | The values to exclude. |

#### Returns

`Generator`<`T`, `any`, `unknown`\>

Returns the new iterable of filtered values.

#### Defined in

[without.ts:16](https://github.com/ranisalt/histar/blob/ff7bd45/src/without.ts#L16)

___

### zip

▸ **zip**<`T`, `U`\>(`iterable1`, `iterable2`): `Generator`<[`T`, `U`], `any`, `unknown`\>

Creates an array of grouped elements, the first of which contains the first
elements of the given arrays, the second of which contains the second
elements of the given arrays, and so on.

**`See`**

[zipWith](#zipwith)

**`Example`**

```ts
[...zip(['a', 'b'], [1, 2])]
// => [['a', 1], ['b', 2]]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the first iterable. |
| `U` | The type of the elements in the second iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable1` | `Iterable`<`T`\> | First array to process. |
| `iterable2` | `Iterable`<`U`\> | Second array to process. |

#### Returns

`Generator`<[`T`, `U`], `any`, `unknown`\>

Returns the new array of grouped elements.

#### Defined in

[zip-with.ts:58](https://github.com/ranisalt/histar/blob/ff7bd45/src/zip-with.ts#L58)

___

### zipWith

▸ **zipWith**<`T`, `U`, `V`\>(`iterable1`, `iterable2`, `iteratee`): `Generator`<`V`\>

This method is like `zip` except that it accepts `iteratee` to specify how
grouped values should be combined. The iteratee is invoked with the elements
of each group: (...group).

**`See`**

[zip](#zip)

**`Example`**

```ts
[...zipWith([1, 2], [10, 20], (a, b) => a + b)]
// => [11, 22]
```

#### Type parameters

| Name | Description |
| :------ | :------ |
| `T` | The type of the elements in the first iterable. |
| `U` | The type of the elements in the second iterable. |
| `V` | The type of the elements in the result iterable. |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iterable1` | `Iterable`<`T`\> | First array to process. |
| `iterable2` | `Iterable`<`U`\> | Second array to process. |
| `iteratee` | (`a`: `T`, `b`: `U`) => `V` |  |

#### Returns

`Generator`<`V`\>

Returns the new array of grouped elements.

#### Defined in

[zip-with.ts:19](https://github.com/ranisalt/histar/blob/ff7bd45/src/zip-with.ts#L19)
