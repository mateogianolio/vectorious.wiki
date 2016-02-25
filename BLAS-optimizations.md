In Vectorious, BLAS optimizations are performed under-the-hood,
silently introduced through function overloading.

This means that if no local version of BLAS is found (which leads to the **nBLAS** build failing), the library will 
 automatically fall back to the javascript implementation.

### Default optimizations

* **Addition** with [`?axpy`](https://software.intel.com/node/e25d8e10-0440-4827-bc58-bc71128ea6ee#E25D8E10-0440-4827-BC58-BC71128EA6EE)
* **Scaling** with [`?scal`](https://software.intel.com/node/7269dcfe-7235-4690-a69e-d08712d8fc44#7269DCFE-7235-4690-A69E-D08712D8FC44)
* **Vector dot product** with [`?dot`](https://software.intel.com/node/d4e53c70-d8fa-4095-a800-4203cafe64fe#D4E53C70-D8FA-4095-A800-4203CAFE64FE)
* **Vector magnitude** with [`?nrm2`](https://software.intel.com/node/ea1df8e7-fc12-4a82-a804-b62956334c40#EA1DF8E7-FC12-4A82-A804-B62956334C40)
* **Vector maximum** with [`i?amax`](https://software.intel.com/node/c43c2490-109a-4a3b-8c5c-e8b67224bc03#C43C2490-109A-4A3B-8C5C-E8B67224BC03)
* **Matrix multiplication** with [`?gemm`](https://software.intel.com/node/90eaa001-d4c8-4211-9ea0-b62f5ade9cf0#90EAA001-D4C8-4211-9EA0-B62F5ADE9CF0)

### BLAS API

In addition to above optimizations, Vectorious exposes the nBLAS API
as `vectorious.BLAS`.

This means you can use **all** BLAS routines in your workflow:

```javascript
var vectorious = require('./vectorious');

var a = new vectorious.Matrix([[1, 2, 3]]),
    b = new vectorious.Matrix([[1], [2], [3]]),
    size = a.shape[0] * a.shape[1];

vectorious.BLAS.dasum(size, a.data, 1);
// 6

vectorious.BLAS.ddot(size, a.data, 1, b.data, 1);
// 14
```

[**Visit nBLAS README.md** for a list of all implemented BLAS routines](https://github.com/mateogianolio/nblas)