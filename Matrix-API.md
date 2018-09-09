A matrix is a two-dimensional representation of a vector stored in a one-dimensional array. For performance reasons the data is stored by default in a `Float64Array`.

You can create a matrix by passing a two-dimensional array to the `Matrix` constructor:

```javascript
var matrix = new Matrix([[1, 2], [3, 4]]);
```

or with a `TypedArray`:

```javascript
var data = new Uint8Array([1, 2, 3, 4]),
    shape = [2, 2];
    
var matrix = new Matrix(data, { shape: shape });
// matrix type is now Uint8Array
```

You can also create a matrix with a `Vector`, as long as you supply the desired matrix shape:

```javascript
var vector = new Vector([1, 2, 3, 4]),
    shape = [2, 2];

var matrix = new Matrix(vector, { shape: shape });
```

The following matrix operations and methods are implemented in `matrix.js`.

### List of Methods

* [`add`](#add)
* [`subtract`](#subtract)
* [`scale`](#scale)
* [`product`](#product)
* [`binOp`](#binop)
* [`multiply`](#multiply)
* [`transpose`](#transpose)
* [`inverse`](#inverse)
* [`gauss`](#gauss)
* [`pivotize`](#pivotize)
* [`lu`](#lu)
* [`plu`](#plu)
* [`lusolve`](#lusolve)
* [`solve`](#solve)
* [`diag`](#diag)
* [`augment`](#augment)
* [`trace`](#trace)
* [`determinant`](#determinant)
* [`identity`](#identity)
* [`magic`](#magic)
* [`fill`](#fill)
* [`zeros`](#zeros)
* [`ones`](#ones)
* [`random`](#random)
* [`equals`](#equals)
* [`get`](#get)
* [`set`](#set)
* [`swap`](#swap)
* [`map`](#map)
* [`each`](#each)
* [`reduce`](#reduce)
* [`toString`](#tostring)
* [`toArray`](#toarray)

### List of Properties

* [`shape`](#shape)

#### add

```javascript
// (Matrix, Matrix) => (Matrix)
Matrix.add = function(a, b)

// (this, Matrix) => (this)
Matrix.prototype.add = function(matrix)
```

[Add](http://en.wikipedia.org/wiki/Matrix_addition) two matrices together.

```javascript
var a = new Matrix([[1, 2], [3, 4]]),
    b = new Matrix([[5, 6], [7, 8]]);

Matrix.add(a, b);
// [[6, 8], [10, 12]]

a.add(b);
// a := [[6, 8], [10, 12]]
```

#### subtract

```javascript
// (Matrix, Matrix) => (Matrix)
Matrix.subtract = function(a, b)

// (this, Matrix) => (this)
Matrix.prototype.subtract = function(matrix)
```

Subtract two matrices.

```javascript
var a = new Matrix([[1, 2], [3, 4]]),
    b = new Matrix([[5, 6], [7, 8]]);

Matrix.subtract(a, b);
// [[-4, -4], [-4, -4]]

a.subtract(b);
// a := [[-4, -4], [-4, -4]]
```

#### scale

```javascript
// (Matrix, Number) => (Matrix)
Matrix.scale = function(a, scalar)

// (this, Number) => (this)
Matrix.prototype.scale = function(scalar)
```

Multiply all elements in matrix with a [scalar](http://en.wikipedia.org/wiki/Matrix_multiplication#Scalar_multiplication).

#### product

```javascript
// (Matrix, Matrix) => (Matrix)
Matrix.product = function(a, b)

// (this, Matrix) => (this)
Matrix.prototype.product = function(matrix)
```

Gets the [Hadamard product](https://en.wikipedia.org/wiki/Hadamard_product_(matrices)) (element-wise multiplication) of two matrices.

```javascript
var a = new Matrix([[1, 2], [3, 4]]),
    b = new Matrix([[5, 6], [7, 8]]);

Matrix.product(a, b);
// [[5, 12], [21, 32]]

a.product(b);
// a := [[5, 12], [21, 32]]
```

#### binOp

```javascript
// (Matrix, Matrix, Function) => (Matrix)
Matrix.binOp = function(a, b, op)

// (this, Matrix, Function) => (this)
Matrix.prototype.binOp = function(matrix, op)
```

Combines two matrices by applying a binary operation function `op(a, b, index)` on all elements of the same index.

```javascript
var a = new Matrix([[1, 2], [3, 4]]),
    b = new Matrix([[5, 6], [7, 8]]);

Matrix.binOp(a, b, function (x, y) {
  return x - y;
});
// [[-4, -4], [-4, -4]]

a.binOp(b, function (x, y) {
  return x * y;
});
// a := [[5, 12], [21, 32]]
```

#### multiply

```javascript
// (Matrix, Matrix) => (Matrix)
Matrix.multiply = function(a, b)

// (this, Matrix) => (Matrix)
Matrix.prototype.multiply = function(matrix)
```

[Multiply](http://en.wikipedia.org/wiki/Matrix_multiplication#Matrix_product_.28two_matrices.29) two matrices together.

```javascript
var a = new Matrix([[1, 2], [3, 4]]),
    b = new Matrix([[5, 6], [7, 8]]);

Matrix.multiply(a, b);
// [[19, 22], [43, 50]]

a.multiply(b);
// [[19, 22], [43, 50]]
```

#### transpose

```javascript
// (this) => (Matrix)
Matrix.prototype.T = get function ()
Matrix.prototype.transpose = function()
```

[Transpose](http://en.wikipedia.org/wiki/Transpose) a matrix.

```javascript
var a = new Matrix([[1, 2], [3, 4]]);

a.transpose()
// [[1, 3], [2, 4]]

a.T;
// [[1, 3], [2, 4]]
```

#### gauss

```javascript
// (this) => (Matrix)
Matrix.prototype.gauss = function()
```

Convert a matrix to [reduced row echelon (RREF)](http://en.wikipedia.org/wiki/Row_echelon_form#Reduced_row_echelon_form) form using [Gauss-Jordan eliminiation](http://en.wikipedia.org/wiki/Gaussian_elimination).

```javascript
var a = new Matrix([[1, 2], [3, 4]]);

a.gauss();
// [[1, 0], [0, 1]]
```

#### lu

```javascript
// (this) => ([Matrix, Matrix, Int32Array])
Matrix.prototype.lu = function()
```

Get the full [LU decomposition](http://en.wikipedia.org/wiki/LU_decomposition) of a matrix in the form of the array  ```[L, U, P]```, where ```P``` an `Int32Array` of the pivoted row indices.

```javascript
var a = new Matrix([[1, 2], [3, 4]]);

a.lu();
// L: [[1, 0], [0.333., 1]]
// U: [[3, 4], [0, 0.666.]]
// P: [1, 1]
```

#### plu

```javascript
// (this) => ([Matrix, Int32Array])
Matrix.plu = function(matrix)

// (this) => ([this, Int32Array])
Matrix.prototype.plu = function()
```

Get the [LU factorization](http://en.wikipedia.org/wiki/LU_decomposition) of a matrix in the form of the array  ```[LU, P]```, where ```P``` an `Int32Array` of the pivoted row indices and LU is the current matrix.

```javascript
var a = new Matrix([[1, 2], [3, 4]]);

a.plu();
// LU: [[3, 4], [0.333., 0.666.]]
// P: [1, 1]
```

#### lusolve

```javascript
// (this, Matrix, Int32Array) => (Matrix)
Matrix.prototype.lusolve = function(rhs, ipiv)
```

Solves an LU factorized matrix `this` with the supplied right hand side(s) `rhs`.

```javascript
var a = new Matrix([[1, 3, 5], [2, 4, 7], [1, 1, 0]]),
    rhs = new Matrix([[1], [3], [5]]);

var plu = a.plu(),
    lu = plu[0],
    ipiv = plu[1];

lu.lusolve(rhs, ipiv);
// rhs: [[3.25], [1.75], [-1.5]]
```

#### solve

```javascript
// (this, Matrix) => (Matrix)
Matrix.prototype.solve = function(rhs)
```

Solves `AX = B` using LU factorization, where `A` is the current matrix `this` and `B` is a Vector/Matrix containing the right hand side(s) `rhs` of the equation.

```javascript
var a = new Matrix([[1, 3, 5], [2, 4, 7], [1, 1, 0]]),
    rhs = new Matrix([[1], [3], [5]]);

a.solve(rhs);
// [[3.25], [1.75], [-1.5]]
```

#### inverse

```javascript
// (this) => (Matrix)
Matrix.prototype.inverse = function()
```

Get the [inverse](http://en.wikipedia.org/wiki/Invertible_matrix) of any invertible square matrix using [Gauss-Jordan elimination](http://en.wikipedia.org/wiki/Gaussian_elimination#Finding_the_inverse_of_a_matrix).

```javascript
var a = new Matrix([[1, 2], [3, 4]]);

a.inverse();
// [[-2, 1], [1.5, -0.5]]
```

#### diag

```javascript
// (this) => (Vector)
Matrix.prototype.diag = function()
```

Get [matrix diagonal](http://en.wikipedia.org/wiki/Main_diagonal) as a ```Vector```.

```javascript
var a = new Matrix([[1, 2], [3, 4]]);

a.diag();
// [1, 4]
```

#### augment

```javascript
// (Matrix, Matrix) => (Matrix)
Matrix.augment = function(a, b)

// (this, Matrix) => (this)
Matrix.prototype.augment = function(matrix)
```

Create an [augmented matrix](http://en.wikipedia.org/wiki/Augmented_matrix).

```javascript
var a = new Matrix([[1, 2], [3, 4]]),
    b = new Matrix([[0], [0]]);

Matrix.augment(a, b);
// [[1, 2, 0], [3, 4, 0]]

a.augment(b);
// a := [[1, 2, 0], [3, 4, 0]]
```

#### trace

```javascript
// (this) => (Number)
Matrix.prototype.trace = function()
```

Get [matrix trace](http://en.wikipedia.org/wiki/Trace_(linear_algebra)) (the sum of the diagonal).

```javascript
var a = new Matrix([[1, 2], [3, 4]]);

a.trace();
// 5
```

#### determinant

```javascript
// (this) => (Number)
Matrix.prototype.determinant = function()
```

Get [matrix determinant](http://en.wikipedia.org/wiki/Determinant) (*note:* inefficient for large matrices).

```javascript
var a = new Matrix([[1, 2], [3, 4]]);

a.determinant();
// -2
```

#### identity

```javascript
// (Number) => (Matrix)
Matrix.identity = function(size, [type])
```

Create a ```size x size``` [identity matrix](http://en.wikipedia.org/wiki/Identity_matrix). ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

```javascript
Matrix.identity(3);
// [[1, 0, 0], [0, 1, 0], [0, 0, 1]]
```

#### magic

```javascript
// (Number) => (Matrix)
Matrix.magic = function(size, [type])
```

Create a ```size x size``` [magic square matrix](http://en.wikipedia.org/wiki/Magic_square). ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

```javascript
Matrix.magic(3);
// [[8, 1, 6], [3, 5, 7], [4, 9, 2]]
```

#### fill

```javascript
// (Number, Number, Number) => (Matrix)
Matrix.fill = function(i, j, value, [type])
```

Create an ```i x j``` matrix with elements of `value`. ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

```javascript
Matrix.fill(2, 2, 4);
// [[4, 4], [4, 4]]
```

#### zeros

```javascript
// (Number, Number) => (Matrix)
Matrix.zeros = function(i, j, [type])
```

Create an ```i x j``` matrix of zeros. ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

```javascript
Matrix.zeros(2, 2);
// [[0, 0], [0, 0]]
```

#### ones

```javascript
// (Number, Number) => (Matrix)
Matrix.ones = function(i, j, [type])
```

Create an ```i x j``` matrix of ones. ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

```javascript
Matrix.ones(2, 2);
// [[1, 1], [1, 1]]
```

#### random

**WARNING: Read [#113](https://github.com/mateogianolio/vectorious/issues/113) before using this method. It might get deprecated or changed in future versions.**

```javascript
// (Number, Number) => (Matrix)
Matrix.random = function(i, j, [deviation], [mean], [type])
```

Create an `i x j` matrix containing according to a normal distribution of standard
`deviation` and `mean`. `type` is optional and specifies the type of `TypedArray` used in computations.

```javascript
Matrix.random(2, 2);
// e.g. [[0.6343338065780699, 0.04757974110543728], [0.9861055898945779, 0.38244577031582594]]

Matrix.random(2, 2, 4, -4);
// e.g. [[-2.9426519656553864, -3.7901507886126637], [-0.3142812643200159, -3.3312301049008965]]
```

#### equals

```javascript
// (Matrix, Matrix) => (Boolean)
Matrix.equals = function(a, b)

// (this, Matrix) => (Boolean)
Matrix.prototype.equals = function(matrix)
```

Compare two matrices.

```javascript
var a = new Matrix([[1, 2], [3, 4]]),
    b = new Matrix([[1, 2], [3, 4]]);

Matrix.equals(a, b);
a.equals(b);
// true
```

#### get

```javascript
// (this, Number, Number) => (Number)
Matrix.prototype.get = function(i, j)
```

Get element at row ```i```, column ```j```.

```javascript
var a = new Matrix([[1, 2], [3, 4]]);

a.get(0, 0);
// 1

a.get(0, 1);
// 2

a.get(1, 0)
// 3

a.get(1, 1);
// 4
```

#### set

```javascript
// (this, Number, Number, Number) => (this)
Matrix.prototype.set = function(i, j, value)
```

Set the value of an element at row ```i```, column ```j```.

```javascript
var a = new Matrix([[1, 2], [3, 4]]);

a.set(1, 0, 10);
// a := [[1, 2], [10, 4]]
```

#### swap

```javascript
// (this, Number, Number) => (this)
Matrix.prototype.swap = function(i, j)
```

Swaps the position of rows ```i``` and ```j```.

```javascript
var a = new Matrix([[1, 2], [3, 4]]);

a.swap(0, 1);
// a := [[3, 4], [1, 2]]
```

#### map

```javascript
// (this, Function) => (Matrix)
Matrix.prototype.map = function(callback)
```

Maps a function ```callback``` to all elements of the matrix.

```javascript
var a = new Matrix([[1, 2], [3, 4]]);

a.map(x => x / 2);
// [[0.5, 1], [1.5, 2]]
```

#### each

```javascript
// (this, Function) => (this)
Matrix.prototype.each = function(callback)
```

Calls ```callback(value, i, j)``` for each element in the matrix.

```javascript
function log(x, i, j) {
  console.log(x, i, j);
}

var a = new Matrix([[1, 2], [3, 4]]);

a.each(log);
// 1 0 0
// 2 0 1
// 3 1 0
// 4 1 1
```

#### reduce

```javascript
// (this, Function) => (Number)
Matrix.prototype.reduce = function(callback)
```

Matrix reduction. Equivalent to [`TypedArray.prototype.reduce`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray/reduce).

```javascript
function sum(a, b) {
  return a + b;
}

var a = new Matrix([[1, 2], [3, 4]]);

a.reduce(sum);
// 10
```

#### toString

```javascript
// (this) => (String)
Matrix.prototype.toString = function()
```

Convert matrix to string.

```javascript
var a = new Matrix([[1, 2], [3, 4]]);

a.toString();
// '[[1,2], \n[3,4]]'
```

#### toArray

```javascript
// (this) => (Array)
Matrix.prototype.toArray = function()
```

Convert matrix to array.

```javascript
var a = new Matrix([[1, 2], [3, 4]]);

a = a.toArray();
// a instanceof Array === true
```

#### shape

Returns `[# rows, # columns]`.

```javascript
new Matrix([[1, 2, 3], [4, 5, 6]]).shape // [2, 3]
```