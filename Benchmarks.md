## Benchmarks

### [2.0.0](https://github.com/mateogianolio/vectorious/releases/tag/2.0.0)

```
$ node ./benchmarks/vector.js && node ./benchmarks/matrix.js

a = Vector.ones(1024)
b = Vector.ones(1024).scale(2)

Vector.zeros(1024) x 27,400 ops/sec ±0.47% (94 runs sampled)
Vector.ones(1024) x 26,838 ops/sec ±0.45% (98 runs sampled)
Vector.range(0, 1024) x 32,830 ops/sec ±0.74% (95 runs sampled)
Vector.combine(a, b) x 27,724 ops/sec ±0.36% (99 runs sampled)
a.add(b) x 53,644 ops/sec ±0.41% (100 runs sampled)
a.subtract(b) x 53,582 ops/sec ±0.39% (100 runs sampled)
a.scale(Math.random()) x 10,452 ops/sec ±0.53% (99 runs sampled)
a.normalize() x 5,212 ops/sec ±0.54% (99 runs sampled)
a.dot(b) x 361,011 ops/sec ±0.42% (101 runs sampled)
a.magnitude() x 420,937 ops/sec ±0.44% (101 runs sampled)
a.angle(b) x 132,931 ops/sec ±0.34% (97 runs sampled)
a.project(b) x 5,661 ops/sec ±0.35% (95 runs sampled)

a = Matrix.ones(128, 128)
b = Matrix.ones(128, 128).scale(2)

Matrix.identity(128) x 1,454 ops/sec ±1.84% (92 runs sampled)
Matrix.zeros(128, 128) x 1,482 ops/sec ±2.08% (92 runs sampled)
Matrix.ones(128, 128) x 1,581 ops/sec ±1.15% (96 runs sampled)
Matrix.augment(a, b) x 1,561 ops/sec ±1.32% (96 runs sampled)
a.add(b) x 3,238 ops/sec ±1.10% (97 runs sampled)
a.subtract(b) x 3,224 ops/sec ±1.31% (97 runs sampled)
a.scale(Math.random()) x 586 ops/sec ±1.09% (92 runs sampled)
a.multiply(b) x 25.22 ops/sec ±1.65% (46 runs sampled)
a.transpose() x 817 ops/sec ±2.54% (89 runs sampled)
a.gauss() x 174 ops/sec ±4.27% (65 runs sampled)
a.diag() x 18,717 ops/sec ±2.20% (88 runs sampled)
a.trace() x 19,097 ops/sec ±1.28% (96 runs sampled)
```

### [2.1.0](https://github.com/mateogianolio/vectorious/releases/tag/2.1.0)

```
$ node ./benchmarks/vector.js && node ./benchmarks/matrix.js

a = Vector.ones(1024)
b = Vector.ones(1024).scale(2)

Vector.zeros(1024) x 138,658 ops/sec ±4.84% (67 runs sampled)
Vector.ones(1024) x 140,214 ops/sec ±4.75% (66 runs sampled)
Vector.range(0, 1024) x 37,543 ops/sec ±4.80% (81 runs sampled)
Vector.combine(a, b) x 6,120 ops/sec ±2.94% (91 runs sampled)
a.add(b) x 93,725 ops/sec ±7.82% (68 runs sampled)
a.subtract(b) x 95,672 ops/sec ±7.67% (70 runs sampled)
a.scale(Math.random()) x 99,214 ops/sec ±7.74% (72 runs sampled)
a.normalize() x 84,459 ops/sec ±7.32% (72 runs sampled)
a.dot(b) x 501,345 ops/sec ±0.43% (98 runs sampled)
a.magnitude() x 623,274 ops/sec ±0.56% (94 runs sampled)
a.angle(b) x 191,828 ops/sec ±0.52% (92 runs sampled)
a.project(b) x 73,958 ops/sec ±6.82% (79 runs sampled)

a = Matrix.ones(128, 128)
b = Matrix.ones(128, 128).scale(2)

Matrix.identity(128) x 4,042 ops/sec ±5.32% (76 runs sampled)
Matrix.zeros(128, 128) x 4,573 ops/sec ±7.11% (79 runs sampled)
Matrix.ones(128, 128) x 5,480 ops/sec ±2.36% (81 runs sampled)
Matrix.augment(a, b) x 292 ops/sec ±5.06% (78 runs sampled)
a.add(b) x 3,688 ops/sec ±9.16% (68 runs sampled)
a.subtract(b) x 4,299 ops/sec ±4.08% (75 runs sampled)
a.scale(Math.random()) x 4,529 ops/sec ±3.01% (75 runs sampled)
a.multiply(b) x 28.85 ops/sec ±0.80% (52 runs sampled)
a.transpose() x 2,255 ops/sec ±5.07% (78 runs sampled)
a.gauss() x 374 ops/sec ±3.55% (86 runs sampled)
a.diag() x 893 ops/sec ±2.11% (93 runs sampled)
a.trace() x 907 ops/sec ±1.63% (95 runs sampled)
```

### [2.2.0](https://github.com/mateogianolio/vectorious/releases/tag/2.2.0)

```
$ npm run benchmark

> vectorious@2.2.0 benchmark /path/to/vectorious
> node ./benchmarks/vector.js && node ./benchmarks/matrix.js

a = Vector.ones(1024)
b = Vector.ones(1024).scale(2)

Vector.zeros(1024) x 135,355 ops/sec ±5.22% (68 runs sampled)
Vector.ones(1024) x 146,065 ops/sec ±5.23% (72 runs sampled)
Vector.range(0, 1024) x 41,358 ops/sec ±3.29% (90 runs sampled)
Vector.combine(a, b) x 6,369 ops/sec ±2.79% (90 runs sampled)
a.add(b) x 95,535 ops/sec ±7.24% (69 runs sampled)
a.subtract(b) x 96,199 ops/sec ±7.31% (72 runs sampled)
a.scale(Math.random()) x 100,021 ops/sec ±7.21% (68 runs sampled)
a.normalize() x 85,098 ops/sec ±7.00% (73 runs sampled)
a.dot(b) x 505,057 ops/sec ±0.38% (99 runs sampled)
a.magnitude() x 627,442 ops/sec ±0.42% (94 runs sampled)
a.angle(b) x 193,797 ops/sec ±0.36% (93 runs sampled)
a.project(b) x 73,280 ops/sec ±6.85% (73 runs sampled)

a = Matrix.ones(128, 128)
b = Matrix.ones(128, 128).scale(2)

Matrix.identity(128) x 4,806 ops/sec ±2.37% (86 runs sampled)
Matrix.magic(128) x 1,161 ops/sec ±5.96% (61 runs sampled)
Matrix.zeros(128, 128) x 5,406 ops/sec ±2.15% (77 runs sampled)
Matrix.ones(128, 128) x 5,495 ops/sec ±2.54% (67 runs sampled)
Matrix.augment(a, b) x 288 ops/sec ±7.03% (75 runs sampled)
a.add(b) x 4,512 ops/sec ±3.26% (78 runs sampled)
a.subtract(b) x 4,539 ops/sec ±3.09% (79 runs sampled)
a.scale(Math.random()) x 4,681 ops/sec ±3.29% (78 runs sampled)
a.multiply(b) x 30.17 ops/sec ±1.01% (54 runs sampled)
a.transpose() x 2,455 ops/sec ±3.29% (83 runs sampled)
a.gauss() x 396 ops/sec ±2.72% (89 runs sampled)
a.diag() x 945 ops/sec ±1.66% (89 runs sampled)
a.trace() x 940 ops/sec ±1.74% (94 runs sampled)
```

### [3.0.0](https://github.com/mateogianolio/vectorious/releases/tag/3.0.0)

```
$ npm run benchmark

> vectorious@3.0.0 benchmark /Users/mg/Projects/javascript/vectorious
> node ./benchmarks/vector.js && node ./benchmarks/matrix.js

a = Vector.ones(1024)
b = Vector.ones(1024).scale(2)

Vector.zeros(1024) x 175,737 ops/sec ±3.88% (74 runs sampled)
Vector.ones(1024) x 176,791 ops/sec ±3.55% (75 runs sampled)
Vector.range(0, 1024) x 51,848 ops/sec ±2.50% (85 runs sampled)
Vector.combine(a, b) x 12,330 ops/sec ±2.19% (89 runs sampled)
a.add(b) x 102,070 ops/sec ±8.98% (70 runs sampled)
a.subtract(b) x 101,471 ops/sec ±9.76% (67 runs sampled)
a.scale(Math.random()) x 98,315 ops/sec ±18.46% (62 runs sampled)
a.normalize() x 90,807 ops/sec ±11.18% (68 runs sampled)
a.dot(b) x 675,131 ops/sec ±0.64% (95 runs sampled)
a.magnitude() x 780,969 ops/sec ±4.75% (72 runs sampled)
a.angle(b) x 262,190 ops/sec ±2.46% (90 runs sampled)
a.project(b) x 82,436 ops/sec ±9.08% (70 runs sampled)

data = randomArray(128, 128)
a = Matrix(data)
b = Matrix(data).scale(2)

Matrix.identity(128) x 9,410 ops/sec ±6.46% (77 runs sampled)
Matrix.magic(128) x 2,113 ops/sec ±6.80% (81 runs sampled)
Matrix.zeros(128, 128) x 9,431 ops/sec ±6.51% (80 runs sampled)
Matrix.ones(128, 128) x 9,533 ops/sec ±6.19% (83 runs sampled)
Matrix.augment(a, b) x 3,324 ops/sec ±6.00% (80 runs sampled)
a.add(b) x 9,160 ops/sec ±6.62% (79 runs sampled)
a.subtract(b) x 9,350 ops/sec ±6.23% (85 runs sampled)
a.scale(Math.random()) x 9,605 ops/sec ±6.50% (80 runs sampled)
a.multiply(b) x 207 ops/sec ±1.00% (88 runs sampled)
a.transpose() x 7,366 ops/sec ±4.43% (83 runs sampled)
a.gauss() x 103 ops/sec ±2.37% (54 runs sampled)
a.diag() x 513,075 ops/sec ±7.01% (60 runs sampled)
a.trace() x 412,940 ops/sec ±7.39% (68 runs sampled)
```

### [4.0.0](https://github.com/mateogianolio/vectorious/releases/tag/4.0.0)

```
$ npm run benchmark

> vectorious@4.0.0 benchmark /Users/mg/Projects/javascript/vectorious
> node ./benchmarks/vector.js && node ./benchmarks/matrix.js

a, b = Vector.random(1024)
copy in-place
Vector.zeros(1024) x 167,204 ops/sec ±1.76% (77 runs sampled)
Vector.ones(1024) x 167,094 ops/sec ±1.80% (74 runs sampled)
Vector.range(0, 1024) x 56,221 ops/sec ±1.73% (90 runs sampled)
Vector.combine(a, b) x 59,431 ops/sec ±7.71% (62 runs sampled)
Vector.add(a, b) x 187,194 ops/sec ±6.37% (63 runs sampled)
Vector.subtract(a, b) x 182,755 ops/sec ±6.69% (55 runs sampled)
Vector.scale(a, Math.random()) x 191,597 ops/sec ±6.38% (51 runs sampled)
Vector.project(a, b) x 168,798 ops/sec ±6.91% (65 runs sampled)
a.add(b) x 4,242,086 ops/sec ±0.76% (94 runs sampled)
a.subtract(b) x 4,336,762 ops/sec ±0.65% (93 runs sampled)
a.scale(Math.random()) x 5,348,757 ops/sec ±0.64% (94 runs sampled)
a.normalize() x 3,811,024 ops/sec ±1.06% (94 runs sampled)
a.dot(b) x 4,561,144 ops/sec ±1.48% (93 runs sampled)
a.magnitude() x 10,633,642 ops/sec ±1.13% (96 runs sampled)
a.angle(b) x 921,736 ops/sec ±0.73% (95 runs sampled)
a.project(b) x 1,822,113 ops/sec ±0.78% (96 runs sampled)

a, b = Matrix.random(128, 128)
copy in-place
Matrix.identity(128) x 9,430 ops/sec ±6.82% (79 runs sampled)
Matrix.magic(128) x 2,178 ops/sec ±5.51% (81 runs sampled)
Matrix.zeros(128, 128) x 9,453 ops/sec ±5.81% (79 runs sampled)
Matrix.ones(128, 128) x 9,698 ops/sec ±5.79% (83 runs sampled)
Matrix.augment(a, b) x 3,394 ops/sec ±4.69% (83 runs sampled)
Matrix.add(a, b) x 10,471 ops/sec ±5.14% (80 runs sampled)
Matrix.subtract(a, b) x 10,579 ops/sec ±5.14% (81 runs sampled)
Matrix.scale(Math.random()) x 10,650 ops/sec ±5.99% (80 runs sampled)
Matrix.transpose(a) x 9,122 ops/sec ±4.74% (59 runs sampled)
a.add(b) x 154,977 ops/sec ±0.94% (95 runs sampled)
a.subtract(b) x 161,002 ops/sec ±0.47% (100 runs sampled)
a.scale(Math.random()) x 215,694 ops/sec ±0.56% (98 runs sampled)
a.multiply(b) x 5,756 ops/sec ±5.68% (88 runs sampled)
a.transpose() x 45,589 ops/sec ±0.68% (97 runs sampled)
a.gauss() x 6,776 ops/sec ±4.45% (87 runs sampled)
a.lu() x 19.06 ops/sec ±0.88% (52 runs sampled)
a.determinant() x 18.81 ops/sec ±1.25% (45 runs sampled)
a.diag() x 566,662 ops/sec ±1.77% (69 runs sampled)
a.trace() x 445,064 ops/sec ±3.71% (70 runs sampled)
a.swap(i, j) x 108,871 ops/sec ±4.25% (92 runs sampled)
```

### [4.3.0](https://github.com/mateogianolio/vectorious/releases/tag/4.3.0)

```
$ npm run benchmark

> vectorious@4.3.0 benchmark /Users/mg/Projects/javascript/vectorious
> node ./benchmarks/vector.js && node ./benchmarks/matrix.js

a, b = Vector.random(1024)
Vector.zeros(1024) x 181,442 ops/sec ±7.67% (53 runs sampled)
Vector.ones(1024) x 154,667 ops/sec ±12.96% (50 runs sampled)
Vector.range(0, 1024) x 61,595 ops/sec ±5.61% (69 runs sampled)
Vector.combine(a, b) x 35,747 ops/sec ±17.06% (42 runs sampled)
Vector.add(a, b) x 156,857 ops/sec ±8.60% (52 runs sampled)
Vector.subtract(a, b) x 175,857 ops/sec ±9.05% (56 runs sampled)
Vector.scale(a, Math.random()) x 188,762 ops/sec ±7.78% (59 runs sampled)
Vector.project(a, b) x 172,576 ops/sec ±7.34% (53 runs sampled)
a.add(b) x 4,232,630 ops/sec ±1.01% (88 runs sampled)
a.subtract(b) x 4,327,008 ops/sec ±0.78% (90 runs sampled)
a.scale(Math.random()) x 5,685,433 ops/sec ±0.80% (92 runs sampled)
a.normalize() x 3,385,927 ops/sec ±5.39% (78 runs sampled)
a.dot(b) x 2,617,157 ops/sec ±5.58% (64 runs sampled)
a.magnitude() x 11,150,429 ops/sec ±3.95% (84 runs sampled)
a.angle(b) x 915,853 ops/sec ±0.88% (88 runs sampled)
a.project(b) x 1,071,345 ops/sec ±11.46% (55 runs sampled)

a, b = Matrix.random(128, 128)
Matrix.identity(128) x 9,598 ops/sec ±10.59% (59 runs sampled)
Matrix.magic(128) x 1,947 ops/sec ±9.40% (60 runs sampled)
Matrix.zeros(128, 128) x 8,752 ops/sec ±9.35% (53 runs sampled)
Matrix.ones(128, 128) x 8,545 ops/sec ±7.02% (58 runs sampled)
Matrix.plu(a) x 354 ops/sec ±3.53% (74 runs sampled)
Matrix.augment(a, b) x 2,384 ops/sec ±6.79% (65 runs sampled)
Matrix.add(a, b) x 10,049 ops/sec ±7.15% (73 runs sampled)
Matrix.subtract(a, b) x 10,139 ops/sec ±5.31% (71 runs sampled)
Matrix.scale(Math.random()) x 10,386 ops/sec ±5.74% (71 runs sampled)
a.add(b) x 116,331 ops/sec ±7.54% (70 runs sampled)
a.subtract(b) x 86,876 ops/sec ±15.89% (63 runs sampled)
a.scale(Math.random()) x 209,245 ops/sec ±1.67% (86 runs sampled)
a.multiply(b) x 4,472 ops/sec ±4.65% (72 runs sampled)
a.transpose() x 7,027 ops/sec ±5.73% (71 runs sampled)
a.gauss() x 6,071 ops/sec ±6.64% (69 runs sampled)
a.lu() x 594 ops/sec ±4.06% (79 runs sampled)
a.plu() x 814 ops/sec ±2.58% (83 runs sampled)
a.solve() x 681 ops/sec ±4.29% (74 runs sampled)
a.trace() x 394,579 ops/sec ±4.28% (61 runs sampled)
a.swap(i, j) x 89,819 ops/sec ±5.08% (71 runs sampled)
```