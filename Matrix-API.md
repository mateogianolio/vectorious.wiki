A matrix is a two-dimensional representation of a vector stored in a one-dimensional array. For performance reasons the data is stored by default in a `Float64Array`.

You can create a matrix by passing a two-dimensional array to the `Matrix` constructor:

```javascript
var matrix = new vectorious.Matrix([[1, 2], [3, 4]]);

// or, with a typed array:
matrix = new vectorious.Matrix(new Uint8Array([1, 2, 3, 4]), { shape: [2, 2] });
// matrix type is now Uint8Array instead of Float64Array
```

You can also create a matrix with a `Vector`, as long as you supply the desired matrix shape as the second argument:

```javascript
var vector = new vectorious.Vector([1, 2, 3, 4]);

matrix = new vectorious.Matrix(vector, { shape: [2, 2] });
```

The following matrix operations and methods are implemented in `matrix.js`.

### List of operations

* [`add`](#add)
* [`subtract`](#subtract)
* [`scale`](#scale)
* [`multiply`](#multiply)
* [`transpose`](#transpose)
* [`inverse`](#inverse)
* [`gauss`](#gauss)
* [`pivotize`](#pivotize)
* [`lu`](#lu)
* [`plu`](#plu)
* [`diag`](#diag)
* [`augment`](#augment)
* [`trace`](#trace)
* [`determinant`](#determinant)
* [`identity`](#identity)
* [`magic`](#magic)
* [`zeros`](#zeros)
* [`ones`](#ones)
* [`random`](#random)
* [`equals`](#equals)
* [`get`](#get)
* [`set`](#set)
* [`swap`](#swap)
* [`map`](#map)
* [`each`](#each)
* [`toString`](#tostring)
* [`toArray`](#toarray)
* [`toVector`](#tovector)

#### add

```javascript
// (Matrix, Matrix) => (Matrix)
Matrix.add = function(a, b)

// (this, Matrix) => (this)
Matrix.prototype.add = function(matrix)
```

[Add](http://en.wikipedia.org/wiki/Matrix_addition) two matrices together.

#### subtract

```javascript
// (Matrix, Matrix) => (Matrix)
Matrix.subtract = function(a, b)

// (this, Matrix) => (this)
Matrix.prototype.subtract = function(matrix)
```

Subtract two matrices.

#### scale

```javascript
// (Matrix, Number) => (Matrix)
Matrix.scale = function(a, scalar)

// (this, Number) => (this)
Matrix.prototype.scale = function(scalar)
```

Multiply all elements in matrix with a [scalar](http://en.wikipedia.org/wiki/Matrix_multiplication#Scalar_multiplication).

#### multiply

```javascript
// (Matrix, Matrix) => (Matrix)
Matrix.multiply = function(a, b)

// (this, Matrix) => (Matrix)
Matrix.prototype.multiply = function(matrix)
```

[Multiply](http://en.wikipedia.org/wiki/Matrix_multiplication#Matrix_product_.28two_matrices.29) two matrices together.

#### transpose

```javascript
// (Matrix) => (Matrix)
Matrix.transpose = function()

// (this) => (this)
Matrix.prototype.transpose = function()
```

[Transpose](http://en.wikipedia.org/wiki/Transpose) a matrix.

#### gauss

```javascript
// (this) => (Matrix)
Matrix.prototype.gauss = function()
```

Convert a matrix to [reduced row echelon (RREF)](http://en.wikipedia.org/wiki/Row_echelon_form#Reduced_row_echelon_form) form using [Gauss-Jordan eliminiation](http://en.wikipedia.org/wiki/Gaussian_elimination).

#### pivotize

```javascript
// (this) => ([Matrix, Number])
Matrix.prototype.pivotize = function()
```

Get the pivot permutation matrix ```P``` and corresponding determinant ```sign``` in the form of the array ```[P, sign]``` (used in [LU factorization](http://en.wikipedia.org/wiki/LU_decomposition)).

#### lu

```javascript
// (this) => ([Matrix, Matrix, Int32Array])
Matrix.prototype.lu = function()
```

Get the full [LU decomposition](http://en.wikipedia.org/wiki/LU_decomposition) of a matrix in the form of the array  ```[L, U, P]```, where ```P``` an `Int32Array` of the pivoted row indices.

#### plu

```javascript
// (this) => ([Matrix, Int32Array])
Matrix.plu = function(matrix)

// (this) => ([this, Int32Array])
Matrix.prototype.plu = function()
```

Get the [LU factorization](http://en.wikipedia.org/wiki/LU_decomposition) of a matrix in the form of the array  ```[LU, P]```, where ```P``` an `Int32Array` of the pivoted row indices and LU is the current matrix.

#### inverse

```javascript
// (this) => (Matrix)
Matrix.prototype.inverse = function()
```

Get the [inverse](http://en.wikipedia.org/wiki/Invertible_matrix) of any invertible square matrix using [Gauss-Jordan elimination](http://en.wikipedia.org/wiki/Gaussian_elimination#Finding_the_inverse_of_a_matrix).

#### diag

```javascript
// (this) => (Vector)
Matrix.prototype.diag = function()
```

Get [matrix diagonal](http://en.wikipedia.org/wiki/Main_diagonal) as a ```Vector```.

#### augment

```javascript
// (Matrix, Matrix) => (Matrix)
Matrix.augment = function(a, b)

// (this, Matrix) => (this)
Matrix.prototype.augment = function(matrix)
```

Create an [augmented matrix](http://en.wikipedia.org/wiki/Augmented_matrix).

#### trace

```javascript
// (this) => (Number)
Matrix.prototype.trace = function()
```

Get [matrix trace](http://en.wikipedia.org/wiki/Trace_(linear_algebra)) (the sum of the diagonal).

#### determinant

```javascript
// (this) => (Number)
Matrix.prototype.determinant = function()
```

Get [matrix determinant](http://en.wikipedia.org/wiki/Determinant) (*note:* inefficient for large matrices).

#### identity

```javascript
// (Number) => (Matrix)
Matrix.identity = function(size, [type])
```

Create a ```size x size``` [identity matrix](http://en.wikipedia.org/wiki/Identity_matrix). ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

#### magic

```javascript
// (Number) => (Matrix)
Matrix.magic = function(size, [type])
```

Create a ```size x size``` [magic square matrix](http://en.wikipedia.org/wiki/Magic_square). ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

#### zeros

```javascript
// (Number, Number) => (Matrix)
Matrix.zeros = function(i, j, [type])
```

Create an ```i x j``` matrix of zeros. ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

#### ones

```javascript
// (Number, Number) => (Matrix)
Matrix.ones = function(i, j, [type])
```

Create an ```i x j``` matrix of ones. ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

#### random

```javascript
// (Number, Number) => (Matrix)
Matrix.random = function(i, j, [type])
```

Create an `i x j` matrix containing random values between `0` and `1`. `type` is optional and specifies the type of `TypedArray` used in computations.

#### equals

```javascript
// (Matrix, Matrix) => (Boolean)
Matrix.equals = function(a, b)

// (this, Matrix) => (Boolean)
Matrix.prototype.equals = function(matrix)
```

Compare two matrices.

#### get

```javascript
// (this, Number, Number) => (Number)
Matrix.prototype.get = function(i, j)
```

Get element at row ```i```, column ```j```.

#### set

```javascript
// (this, Number, Number, Number) => (this)
Matrix.prototype.set = function(i, j, value)
```

Set the value of an element at row ```i```, column ```j```.

#### swap

```javascript
// (this, Number, Number) => (this)
Matrix.prototype.swap = function(i, j)
```

Swaps the position of rows ```i``` and ```j```.

#### map

```javascript
// (this, Function) => (this)
Matrix.prototype.map = function(callback)
```

Maps a function ```callback``` to all elements of the matrix.

#### each

```javascript
// (this, Function) => (this)
Matrix.prototype.each = function(callback)
```

Calls ```callback(row, index)``` for each row in the matrix.

#### toString

```javascript
// (this) => (String)
Matrix.prototype.toString = function()
```

Convert matrix to string.

#### toArray

```javascript
// (this) => (Array)
Matrix.prototype.toArray = function()
```

Convert matrix to array.

#### toVector

```javascript
// (this) => (Array)
Matrix.prototype.toVector = function()
```

Convert matrix to `Vector`.