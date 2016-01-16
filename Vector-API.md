A vector is a one-dimensional representation of data, analogous to an array. Under the hood it is by default represented by a `Float64Array`.

A `Vector` can be created with a regular array:

```javascript
var vector = new vectorious.Vector([1, 2, 3, 4]);

// or, with a typed array:
vector = new vectorious.Vector(new Uint8Array([1, 2, 3, 4]));
// vector is now of type Uint8Array
```

The following vector operations and methods are implemented in ```vector.js```.

### List of operations

* [```add```](#add)
* [```subtract```](#subtract)
* [```scale```](#scale)
* [```normalize```](#normalize)
* [```dot```](#dot)
* [```magnitude```](#magnitude)
* [```angle```](#angle)
* [```project```](#project)
* [```zeros```](#zeros)
* [```ones```](#ones)
* [```range```](#range)
* [```equals```](#equals)
* [```get```](#get)
* [```min```](#min)
* [```max```](#max)
* [```set```](#set)
* [```combine```](#combine)
* [```push```](#push)
* [```map```](#map)
* [```each```](#each)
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

#### subtract

```javascript
// (Vector, Vector) => (Vector)
Vector.subtract = function(a, b)

// (this, Vector) => (this)
Vector.prototype.subtract = function(vector)
```

Subtract two vectors.

#### scale

```javascript
// (Vector, Number) => (Vector)
Vector.scale = function(vector, scalar)

// (this, Vector) => (this)
Vector.prototype.scale = function(scalar)
```

Multiply a vector by a [scalar](http://en.wikipedia.org/wiki/Scalar_multiplication).

#### normalize

```javascript
// (Vector) => (Vector)
Vector.normalize = function()

// (this) => (this)
Vector.prototype.normalize = function()
```

[Normalize](http://en.wikipedia.org/wiki/Unit_vector) a vector.

#### dot

```javascript
// (Vector, Vector) => (Number)
Vector.dot = function(a, b)

// (this, Vector) => (Number)
Vector.prototype.dot = function(vector)
```

Get [dot product](http://en.wikipedia.org/wiki/Dot_product) of two vectors.

#### magnitude

```javascript
// (this) => (Number)
Vector.prototype.magnitude = function()
```

Get [magnitude (norm)](http://en.wikipedia.org/wiki/Norm_(mathematics)#Euclidean_norm) of vector.

#### angle

```javascript
// (Vector, Vector) => (Angle)
Vector.angle = function(a, b)

// (this, Vector) => (Angle)
Vector.prototype.angle = function(vector)
```

Get the angle (in radians) between two vectors.

#### project

```javascript
// (Vector, Vector) => (Vector)
Vector.project = function(a, b)

// (this, Vector) => (Vector)
Vector.prototype.project = function(vector)
```

[Project](http://en.wikipedia.org/wiki/Vector_projection) a vector onto another vector.

#### zeros

```javascript
// (Number) => (Vector)
Vector.zeros = function(count, [type])
```

Create a vector of ```count``` zeros. ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

#### ones

```javascript
// (Number) => (Vector)
Vector.ones = function(count, [type])
```

Create a vector of ```count``` ones. ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

#### range

```javascript
// (Number, [Number], Number) => (Vector)
Vector.range = function(start, [step], end, [type])
```

Create a vector containing the range from ```start``` to ```end``` in steps of ```step``` (optional). ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

#### random

```javascript
// (Number) => (Vector)
Vector.random = function(count, [type])
```

Create a vector of `count` elements containing pseudo-random values between `0` and `1`. `type` is optional and specifies the type of `TypedArray` used in computations.

#### equals

```javascript
// (Vector, Vector) => (Boolean)
Vector.equals = function(a, b)

// (this, Vector) => (Boolean)
Vector.prototype.equals = function(vector)
```

Compare two vectors.

#### get

```javascript
// (this, Number) => (Number)
Vector.prototype.get = function(index)
```

Get value of an element at ```index```.

#### min

```javascript
// (this) => (Number)
Vector.prototype.min = function()
```

Get the minimum value of a vector.

#### max

```javascript
// (this) => (Number)
Vector.prototype.max = function()
```

Get the maximum value of a vector.

#### set

```javascript
// (this, Number, Number) => (this)
Vector.prototype.set = function(index, value)
```

Set value of an element at ```index```.

#### combine

```javascript
// (Vector, Vector) => (Vector)
Vector.combine = function(a, b)

// (this, Vector) => (Vector)
Vector.prototype.combine = function(vector)
```

Combines two vectors.

#### push

```javascript
// (this, Number) => (this)
Vector.prototype.push = function(value)
```

Pushes ```value``` into the vector.

#### map

```javascript
// (this, Function) => (this)
Vector.prototype.map = function(callback)
```

Maps a function ```callback``` to all elements of the vector.

#### each

```javascript
// (this, Function) => (this)
Vector.prototype.each = function(callback)
```

Calls ```callback(value, index)``` for each element in the vector.

#### toString

```javascript
// (this) => (String)
Vector.prototype.toString = function()
```

Convert vector to string.

#### toArray

```javascript
// (this) => (Array)
Vector.prototype.toArray = function()
```

Convert vector to array.