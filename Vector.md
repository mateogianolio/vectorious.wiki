## [&uarr;](#vectorious) Vector

The following vector operations and methods are implemented in ```vector.js```.

* [```add```](#user-content-vector_add)
* [```subtract```](#user-content-vector_subtract)
* [```scale```](#user-content-vector_scale)
* [```normalize```](#user-content-vector_normalize)
* [```dot```](#user-content-vector_dot)
* [```magnitude```](#user-content-vector_magnitude)
* [```angle```](#user-content-vector_angle)
* [```project```](#user-content-vector_project)
* [```zeros```](#user-content-vector_zeros)
* [```ones```](#user-content-vector_ones)
* [```range```](#user-content-vector_range)
* [```equals```](#user-content-vector_equals)
* [```get```](#user-content-vector_get)
* [```min```](#user-content-vector_min)
* [```max```](#user-content-vector_max)
* [```set```](#user-content-vector_set)
* [```combine```](#user-content-vector_combine)
* [```push```](#user-content-vector_push)
* [```map```](#user-content-vector_map)
* [```each```](#user-content-vector_each)
* [```toString```](#user-content-vector_toString)
* [```toArray```](#user-content-vector_toArray)

<p id="vector_add"></p>

```javascript
// (Vector, Vector) => (Vector)
Vector.add = function(a, b)
Vector.prototype.add = function(vector)
```

Add two vectors together.

<p id="vector_subtract"></p>

```javascript
// (Vector, Vector) => (Vector)
Vector.subtract = function(a, b)
Vector.prototype.subtract = function(vector)
```

Subtract two vectors.

<p id="vector_scale"></p>

```javascript
// (Vector, Number) => (Vector)
Vector.prototype.scale = function(scalar)
```

Multiply a vector by a [scalar](http://en.wikipedia.org/wiki/Scalar_multiplication).

<p id="vector_normalize"></p>

```javascript
// (Vector) => (Vector)
Vector.prototype.normalize = function()
```

[Normalize](http://en.wikipedia.org/wiki/Unit_vector) a vector.

<p id="vector_dot"></p>

```javascript
// (Vector, Vector) => (Number)
Vector.dot = function(a, b)
Vector.prototype.dot = function(vector)
```

Get [dot product](http://en.wikipedia.org/wiki/Dot_product) of two vectors.

<p id="vector_magnitude"></p>

```javascript
// (Vector) => (Number)
Vector.prototype.magnitude = function()
```

Get [magnitude (norm)](http://en.wikipedia.org/wiki/Norm_(mathematics)#Euclidean_norm) of vector.

<p id="vector_angle"></p>

```javascript
// (Vector, Vector) => (Angle)
Vector.angle = function(a, b)
Vector.prototype.angle = function(vector)
```

Get the angle (in radians) between two vectors.

<p id="vector_project"></p>

```javascript
// (Vector, Vector) => (Vector)
Vector.project = function(a, b)
Vector.prototype.project = function(vector)
```

[Project](http://en.wikipedia.org/wiki/Vector_projection) a vector onto another vector.

<p id="vector_zeros"></p>

```javascript
// (Number) => (Vector)
Vector.zeros = function(count, [type])
```

Create a vector of ```count``` zeros. ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

<p id="vector_ones"></p>

```javascript
// (Number) => (Vector)
Vector.ones = function(count, [type])
```

Create a vector of ```count``` ones. ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

<p id="vector_range"></p>

```javascript
// (Number, [Number], Number) => (Vector)
Vector.range = function(start, [step], end, [type])
```

Create a vector containing the range from ```start``` to ```end``` in steps of ```step``` (optional). ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

<p id="vector_equals"></p>

```javascript
// (Vector, Vector) => (Boolean)
Vector.equals = function(a, b)
Vector.prototype.equals = function(vector)
```

Compare two vectors.

<p id="vector_get"></p>

```javascript
// (Vector, Number) => (Number)
Vector.prototype.get = function(index)
```

Get value of an element at ```index```.

<p id="vector_min"></p>

```javascript
// (Vector) => (Number)
Vector.prototype.min = function()
```

Get the minimum value of a vector.

<p id="vector_max"></p>

```javascript
// (Vector) => (Number)
Vector.prototype.max = function()
```

Get the maximum value of a vector.

<p id="vector_set"></p>

```javascript
// (Vector, Number, Number) => (Vector)
Vector.prototype.set = function(index, value)
```

Set value of an element at ```index```.

<p id="vector_combine"></p>

```javascript
// (Vector, Vector) => (Vector)
Vector.combine = function(a, b)
Vector.prototype.combine = function(vector)
```

Combines two vectors.

<p id="vector_push"></p>

```javascript
// (Vector, Number) => (Vector)
Vector.prototype.push = function(value)
```

Pushes ```value``` into the vector.

<p id="vector_map"></p>

```javascript
// (Vector, Function) => (Vector)
Vector.prototype.map = function(callback)
```

Maps a function ```callback``` to all elements of the vector.

<p id="vector_each"></p>

```javascript
// (Vector, Function) => (Vector)
Vector.prototype.each = function(callback)
```

Calls ```callback(value, index)``` for each element in the vector.

<p id="vector_toString"></p>

```javascript
// (Vector) => (String)
Vector.prototype.toString = function()
```

Convert vector to string.

<p id="vector_toArray"></p>

```javascript
// (Vector) => (Array)
Vector.prototype.toArray = function()
```

Convert vector to array.