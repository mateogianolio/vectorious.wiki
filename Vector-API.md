A vector is a one-dimensional representation of data, analogous to an array. Under the hood it is by default represented by a `Float64Array`.

A `Vector` can be created with a regular array:

```javascript
var vector = new Vector([1, 2, 3]);
```

or with a `TypedArray`:

```javascript
var data = new Uint8Array([1, 2, 3]);
var vector = new Vector(data);
// vector is now of type Uint8Array
```

or with a `Matrix`:

```javascript
var matrix = new Matrix([[1], [2], [3]]);
var vector = new Vector(matrix);
// vector is now a two-dimensional representation of the matrix
```

The following vector operations and methods are implemented in ```vector.js```.

### List of properties
* [```x```, ```y```, ```z``` and ```w```](#x-y-z-and-w)
* [length](#length)

#### x, y, z and w

Short-hands for getting/setting the first four elements of a vector.

```javascript
var a = new Vector([1, 2, 3, 4]);

a.x = 4;
// [4, 2, 3, 4]

a.x + a.w;
// 8

a.y = a.z;
// [4, 3, 3, 4]
```

#### length

Returns the length of a vector.

```javascript
new Vector([1, 2, 3, 4]).length; // 4
```

### List of methods

* [```add```](#add)
* [```subtract```](#subtract)
* [```binOp```](#binop)
* [```scale```](#scale)
* [```normalize```](#normalize)
* [```dot```](#dot)
* [```magnitude```](#magnitude)
* [```angle```](#angle)
* [```project```](#project)
* [```fill```](#fill)
* [```zeros```](#zeros)
* [```ones```](#ones)
* [```range```](#range)
* [```random```](#random)
* [```equals```](#equals)
* [```get```](#get)
* [```min```](#min)
* [```max```](#max)
* [```set```](#set)
* [```combine```](#combine)
* [```push```](#push)
* [```map```](#map)
* [```each```](#each)
* [```reduce```](#reduce)
* [```toString```](#tostring)
* [```toArray```](#toarray)

#### add

```javascript
// (Vector, Vector) => (Vector)
Vector.add = function(a, b)

// (this, Vector) => (this)
Vector.prototype.add = function(vector)
```

Add two vectors together.

```javascript
var a = new Vector([1, 2, 3]),
    b = new Vector([4, 5, 6]);

Vector.add(a, b);
// [5, 7, 9]

a.add(b);
// a := [5, 7, 9]
```

#### subtract

```javascript
// (Vector, Vector) => (Vector)
Vector.subtract = function(a, b)

// (this, Vector) => (this)
Vector.prototype.subtract = function(vector)
```

Subtract two vectors.

```javascript
var a = new Vector([1, 2, 3]),
    b = new Vector([4, 5, 6]);

Vector.subtract(a, b);
// [-3, -3, -3]

a.subtract(b);
// a := [-3, -3, -3]
```

#### binOp

```javascript
// (Vector, Vector, Function) => (Vector)
Vector.binOp = function(a, b, op)

// (this, Vector, Function) => (this)
Vector.prototype.binOp = function(vector, op)
```

Combines two vectors by applying a binary operation function `op(x, y, index)` on all elements of the same index.

```javascript
var a = new Vector([1, 2, 3]),
    b = new Vector([4, 5, 6]);

Vector.binOp(a, b, function (x, y) {
  return x - y;
});
// [-3, -3, -3]

a.binOp(b, function (x, y) {
  return x * y;
});
// a := [4, 10, 18]
```

#### scale

```javascript
// (Vector, Number) => (Vector)
Vector.scale = function(vector, scalar)

// (this, Vector) => (this)
Vector.prototype.scale = function(scalar)
```

Multiply a vector by a [scalar](http://en.wikipedia.org/wiki/Scalar_multiplication).

```javascript
var a = new Vector([1, 2, 3]);

Vector.scale(a, 2);
// [2, 4, 6]

a.scale(2);
// a := [2, 4, 6]
```

#### normalize

```javascript
// (Vector) => (Vector)
Vector.normalize = function()

// (this) => (this)
Vector.prototype.normalize = function()
```

[Normalize](http://en.wikipedia.org/wiki/Unit_vector) a vector.

```javascript
var a = new Vector([1, 2, 3]);

Vector.normalize(a);
// [0.2672612419124244, 0.5345224838248488, 0.8017837257372732]

a.normalize();
// a := [0.2672612419124244, 0.5345224838248488, 0.8017837257372732]
```

#### dot

```javascript
// (Vector, Vector) => (Number)
Vector.dot = function(a, b)

// (this, Vector) => (Number)
Vector.prototype.dot = function(vector)
```

Get the [dot product](http://en.wikipedia.org/wiki/Dot_product) of two vectors.

```javascript
var a = new Vector([1, 2, 3]),
    b = new Vector([4, 5, 6]);

Vector.dot(a, b);
a.dot(b);
// 32
```

#### magnitude

```javascript
// (this) => (Number)
Vector.prototype.magnitude = function()
```

Get [magnitude (norm)](http://en.wikipedia.org/wiki/Norm_(mathematics)#Euclidean_norm) of vector.

```javascript
var a = new Vector([1, 2, 3]);

a.magnitude();
// 3.7416573867739413
```

#### angle

```javascript
// (Vector, Vector) => (Angle)
Vector.angle = function(a, b)

// (this, Vector) => (Angle)
Vector.prototype.angle = function(vector)
```

Get the angle (in radians) between two vectors.

```javascript
var a = new Vector([0, 1]),
    b = new Vector([1, 0]);

Vector.angle(a, b);
a.angle(b);
// 1.5707963267948966 (π/2)
```

#### project

```javascript
// (Vector, Vector) => (Vector)
Vector.project = function(a, b)

// (this, Vector) => (Vector)
Vector.prototype.project = function(vector)
```

[Project](http://en.wikipedia.org/wiki/Vector_projection) a vector onto another vector.

```javascript
var a = new Vector([1, 2, 3]),
    b = new Vector([4, 5, 6]);

Vector.project(a, b);
// [1.6623376623376624, 2.077922077922078, 2.4935064935064934]

a.project(b);
// b := [1.6623376623376624, 2.077922077922078, 2.4935064935064934]
```

#### fill

```javascript
// (Number, [Number]) => (Vector)
Vector.fill = function (count, [value], [type])
```

Create a vector of ```count``` elements of value ```value```. ```value``` defaults to 0 if not specified and ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

```javascript
Vector.fill(5);
/// [0, 0, 0, 0, 0]

Vector.fill(5, 2);
/// [2, 2, 2, 2, 2]
```

#### zeros

```javascript
// (Number) => (Vector)
Vector.zeros = function(count, [type])
```

Create a vector of ```count``` zeros. ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

```javascript
Vector.zeros(5);
// [0, 0, 0, 0, 0]
```

#### ones

```javascript
// (Number) => (Vector)
Vector.ones = function(count, [type])
```

Create a vector of ```count``` ones. ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

```javascript
Vector.ones(5);
// [1, 1, 1, 1, 1]
```

#### range

```javascript
// (Number, [Number], Number) => (Vector)
Vector.range = function(start, [step], end, [type])
```

Create a vector containing the range from ```start``` to ```end``` in steps of ```step``` (optional). ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

```javascript
Vector.range(0, 5);
// [0, 1, 2, 3, 4]

Vector.range(0, 0.5, 2);
// [0, 0.5, 1, 1.5]

Vector.range(5, 0);
// [5, 4, 3, 2, 1]

Vector.range(2, 0.5, 0);
// [2, 1.5, 1, 0.5]
```

#### random

**WARNING: Read [#113](https://github.com/mateogianolio/vectorious/issues/113) before using this method. It might get deprecated or changed in future versions.**

```javascript
// (Number) => (Vector)
Vector.random = function(count, [deviation], [mean], [type])
```

Create a vector of `count` elements containing random values according to 
a normal distribution of standard `deviation` and `mean`. `type` is optional 
and specifies the type of `TypedArray` used in computations.

```javascript
Vector.random(3);
// e.g. [0.9449769428465515, 0.07831531320698559, 0.15513482666574419]

Vector.random(3, 4, -4);
// e.g. [-0.9220099672675133, -0.20406165812164545, -3.104398760944605]
```

#### equals

```javascript
// (Vector, Vector) => (Boolean)
Vector.equals = function(a, b)

// (this, Vector) => (Boolean)
Vector.prototype.equals = function(vector)
```

Compare two vectors.

```javascript
var a = new Vector([1, 2, 3]),
    b = new Vector([4, 5, 6]);

Vector.equals(a, b);
a.equals(b);
// false

b = new Vector([1, 2, 3]);

Vector.equals(a, b);
a.equals(b);
// true
```

#### get

```javascript
// (this, Number) => (Number)
Vector.prototype.get = function(index)
```

Get value of an element at ```index```.

```javascript
var a = new Vector([1, 2, 3]);

a.get(1);
// 2

a.get(2);
// 3
```

#### min

```javascript
// (this) => (Number)
Vector.prototype.min = function()
```

Get the minimum value of a vector.

```javascript
var a = new Vector([1, 2, 3]);

a.min();
// 1
```

#### max

```javascript
// (this) => (Number)
Vector.prototype.max = function()
```

Get the maximum value of a vector.

```javascript
var a = new Vector([1, 2, 3]);

a.max();
// 3
```

#### set

```javascript
// (this, Number, Number) => (this)
Vector.prototype.set = function(index, value)
```

Set value of an element at ```index```.

```javascript
var a = new Vector([1, 2, 3]);

a.set(0, 10);
// a := [10, 2, 3]
```

#### combine

```javascript
// (Vector, Vector) => (Vector)
Vector.combine = function(a, b)

// (this, Vector) => (Vector)
Vector.prototype.combine = function(vector)
```

Combines two vectors.

```javascript
var a = new Vector([1, 2, 3]),
    b = new Vector([4, 5, 6]);

Vector.combine(a, b)
// [1, 2, 3, 4, 5, 6]

a.combine(b);
// a := [1, 2, 3, 4, 5, 6]
```

#### push

```javascript
// (this, Number) => (this)
Vector.prototype.push = function(value)
```

Pushes ```value``` into the vector.

```javascript
var a = new Vector([1, 2, 3]);

a.push(4);
// a := [1, 2, 3, 4]
```

#### map

```javascript
// (this, Function) => (Vector)
Vector.prototype.map = function(callback)
```

Maps a function ```callback(value, index)``` to all elements of the vector.

```javascript
var a = new Vector([1, 2, 3]);

a.map(x => x / 2);
// [0.5, 1, 1.5]
```

#### each

```javascript
// (this, Function) => (this)
Vector.prototype.each = function(callback)
```

Calls ```callback(value, index)``` for each element in the vector.

```javascript
function log(x) {
  console.log(x);
}

var a = new Vector([1, 2, 3]);

a.each(log);
// 1
// 2
// 3
```

#### reduce

```javascript
// (this, Function) => (Number)
Vector.prototype.reduce = function(callback)
```

Vector reduction. Equivalent to [`TypedArray.prototype.reduce`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray/reduce).

```javascript
function sum(a, b) {
  return a + b;
}

var a = new Vector([1, 2, 3, 4]);

a.reduce(sum);
// 10
```

#### toString

```javascript
// (this) => (String)
Vector.prototype.toString = function()
```

Convert vector to string.

```javascript
var a = new Vector([1, 2, 3]);

a.toString();
// '[1, 2, 3]'
```

#### toArray

```javascript
// (this) => (Array)
Vector.prototype.toArray = function()
```

Convert vector to array.

```javascript
var a = new Vector([1, 2, 3]);

a = a.toArray();
// a instanceof Array === true
```