From `4.0.0` all prototype methods that operate on vectors/matrices work **in-place** and returns `this` for function-chaining purposes, while all static methods return **a new instance**:

```javascript
var vectorious = require('vectorious');

var a = new vectorious.Vector([1, 2, 3]),
    b = new vectorious.Vector([4, 5, 6]);

a.add(b);
// a now contains [5, 7, 9] ([1, 2, 3] + [4, 5, 6])

Vector.add(a, b);
// returns new Vector instance containing [9, 12, 15] ([5, 7, 9] + [4, 5, 6])
```

Conversions between matrices and vectors (continuing from the above example):

```javascript
var A = new vectorious.Matrix(a);
// returns a new 3 x 1 matrix containing [[5, 7, 9]]

var B = new vectorious.Matrix(a, { shape: [1, 3] });
// returns a new 1 x 3 matrix containing [[5, 7, 9]]

A.toVector();
// returns a new Vector containing [5, 7, 9]
```

### [List of Matrix operations](https://github.com/mateogianolio/vectorious/wiki/Matrix-API)
### [List of Vector operations](https://github.com/mateogianolio/vectorious/wiki/Vector-API)
### [Benchmarks](https://github.com/mateogianolio/vectorious/wiki/Benchmarks)