The following matrix operations and methods are implemented in `matrix.js`.

#### Test-header

* [`add`](#user-content-matrix_add)
* [`subtract`](#user-content-matrix_subtract)
* [`scale`](#user-content-matrix_scale)
* [`multiply`](#user-content-matrix_multiply)
* [`transpose`](#user-content-matrix_transpose)
* [`inverse`](#user-content-matrix_inverse)
* [`gauss`](#user-content-matrix_gauss)
* [`pivotize`](#user-content-matrix_pivotize)
* [`lu`](#user-content-matrix_lu)
* [`diag`](#user-content-matrix_diag)
* [`augment`](#user-content-matrix_augment)
* [`trace`](#user-content-matrix_trace)
* [`determinant`](#user-content-matrix_determinant)
* [`identity`](#user-content-matrix_identity)
* [`magic`](#user-content-matrix_magic)
* [`zeros`](#user-content-matrix_zeros)
* [`ones`](#user-content-matrix_ones)
* [`random`](#user-content-matrix_random)
* [`equals`](#user-content-matrix_equals)
* [`get`](#user-content-matrix_get)
* [`set`](#user-content-matrix_set)
* [`swap`](#user-content-matrix_swap)
* [`map`](#user-content-matrix_map)
* [`each`](#user-content-matrix_each)
* [`toString`](#user-content-matrix_toString)
* [`toArray`](#user-content-matrix_toArray)
* [`toVector`](#user-content-matrix_toVector)

<p id="matrix_add"></p>

```javascript
// (Matrix, Matrix) => (Matrix)
Matrix.add = function(a, b)
Matrix.prototype.add = function(matrix)
```

[Add](http://en.wikipedia.org/wiki/Matrix_addition) two matrices together.

<p id="matrix_subtract"></p>

```javascript
// (Matrix, Matrix) => (Matrix)
Matrix.subtract = function(a, b)
Matrix.prototype.subtract = function(matrix)
```

Subtract two matrices.

<p id="matrix_scale"></p>

```javascript
// (Matrix, Number) => (Matrix)
Matrix.prototype.scale = function(scalar)
```

Multiply all elements in matrix with a [scalar](http://en.wikipedia.org/wiki/Matrix_multiplication#Scalar_multiplication).

<p id="matrix_multiply"></p>

```javascript
// (Matrix, Matrix) => (Matrix)
Matrix.multiply = function(a, b)
Matrix.prototype.multiply = function(matrix)
```

[Multiply](http://en.wikipedia.org/wiki/Matrix_multiplication#Matrix_product_.28two_matrices.29) two matrices together.

<p id="matrix_transpose"></p>

```javascript
// (Matrix) => (Matrix)
Matrix.prototype.transpose = function()
```

[Transpose](http://en.wikipedia.org/wiki/Transpose) a matrix.

<p id="matrix_gauss"></p>

```javascript
// (Matrix, Boolean) => (Matrix)
Matrix.prototype.gauss = function()
```

Convert a matrix to [reduced row echelon (RREF)](http://en.wikipedia.org/wiki/Row_echelon_form#Reduced_row_echelon_form) form using [Gauss-Jordan eliminiation](http://en.wikipedia.org/wiki/Gaussian_elimination).

<p id="matrix_pivotize"></p>

```javascript
// (Matrix) => ([Matrix, Number])
Matrix.prototype.pivotize = function()
```

Get the pivot permutation matrix ```P``` and corresponding determinant ```sign``` in the form of the array ```[P, sign]``` (used in [LU factorization](http://en.wikipedia.org/wiki/LU_decomposition)).

<p id="matrix_lu"></p>

```javascript
// (Matrix) => ([Matrix, Matrix, [Matrix, Number]])
Matrix.prototype.lu = function()
```

Get the [LU factorization](http://en.wikipedia.org/wiki/LU_decomposition) of a matrix in the form of the array  ```[L, U, P]```, where ```P``` is the return value of [```pivotize()```](#user-content-matrix_pivotize).

<p id="matrix_inverse"></p>

```javascript
// (Matrix) => (Matrix)
Matrix.prototype.inverse = function()
```

Get the [inverse](http://en.wikipedia.org/wiki/Invertible_matrix) of any invertible square matrix using [Gauss-Jordan elimination](http://en.wikipedia.org/wiki/Gaussian_elimination#Finding_the_inverse_of_a_matrix).

<p id="matrix_diag"></p>

```javascript
// (Matrix) => (Vector)
Matrix.prototype.diag = function()
```

Get [matrix diagonal](http://en.wikipedia.org/wiki/Main_diagonal) as a ```Vector```.

<p id="matrix_augment"></p>

```javascript
// (Matrix, Matrix) => (Matrix)
Matrix.augment = function(a, b)
Matrix.prototype.augment = function(matrix)
```

Create an [augmented matrix](http://en.wikipedia.org/wiki/Augmented_matrix).

<p id="matrix_trace"></p>

```javascript
// (Matrix) => (Number)
Matrix.prototype.trace = function()
```

Get [matrix trace](http://en.wikipedia.org/wiki/Trace_(linear_algebra)) (the sum of the diagonal).

<p id="matrix_determinant"></p>

```javascript
// (Matrix) => (Number)
Matrix.prototype.determinant = function()
```

Get [matrix determinant](http://en.wikipedia.org/wiki/Determinant) (*note:* inefficient for large matrices).

<p id="matrix_identity"></p>

```javascript
// (Number) => (Matrix)
Matrix.identity = function(size, [type])
```

Create a ```size x size``` [identity matrix](http://en.wikipedia.org/wiki/Identity_matrix). ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

<p id="matrix_magic"></p>

```javascript
// (Number) => (Matrix)
Matrix.magic = function(size, [type])
```

Create a ```size x size``` [magic square matrix](http://en.wikipedia.org/wiki/Magic_square). ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

<p id="matrix_zeros"></p>

```javascript
// (Number, Number) => (Matrix)
Matrix.zeros = function(i, j, [type])
```

Create an ```i x j``` matrix of zeros. ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

<p id="matrix_ones"></p>

```javascript
// (Number, Number) => (Matrix)
Matrix.ones = function(i, j, [type])
```

Create an ```i x j``` matrix of ones. ```type``` is optional and specifies the type of ```TypedArray``` used in computations.

<p id="matrix_random"></p>

```javascript
// (Number, Number) => (Matrix)
Matrix.random = function(i, j, [type])
```

Create an `i x j` matrix containing random values between `0` and `1`. `type` is optional and specifies the type of `TypedArray` used in computations.

<p id="matrix_equals"></p>

```javascript
// (Matrix, Matrix) => (Boolean)
Matrix.equals = function(a, b)
Matrix.prototype.equals = function(matrix)
```

Compare two matrices.

<p id="matrix_get"></p>

```javascript
// (Matrix, Number, Number) => (Number)
Matrix.prototype.get = function(i, j)
```

Get element at row ```i```, column ```j```.

<p id="matrix_set"></p>

```javascript
// (Matrix, Number, Number, Number) => (Matrix)
Matrix.prototype.set = function(i, j, value)
```

Set the value of an element at row ```i```, column ```j```.

<p id="matrix_swap"></p>

```javascript
// (Matrix, Number, Number) => (Matrix)
Matrix.prototype.swap = function(i, j)
```

Swaps the position of rows ```i``` and ```j```.

<p id="matrix_map"></p>

```javascript
// (Matrix, Function) => (Matrix)
Matrix.prototype.map = function(callback)
```

Maps a function ```callback``` to all elements of the matrix.

<p id="matrix_each"></p>

```javascript
// (Matrix, Function) => (Matrix)
Matrix.prototype.each = function(callback)
```

Calls ```callback(row, index)``` for each row in the matrix.

<p id="matrix_toString"></p>

```javascript
// (Matrix) => (String)
Matrix.prototype.toString = function()
```

Convert matrix to string.

<p id="matrix_toArray"></p>

```javascript
// (Matrix) => (Array)
Matrix.prototype.toArray = function()
```

Convert matrix to array.

<p id="matrix_toVector"></p>

```javascript
// (Matrix) => (Array)
Matrix.prototype.toVector = function()
```

Convert matrix to `Vector`.