Owl supports four kinds of matrices as blow, all the elements in a matrix are `float` (real/complex) numbers.

* `Dense.Real` : Dense matrices of real numbers. [api doc](http://www.cl.cam.ac.uk/~lw525/owl/Owl_dense_real.html)
* `Dense.Complex` : Dense matrices of complex numbers. [api doc](http://www.cl.cam.ac.uk/~lw525/owl/Owl_dense_complex.html)
* `Sparse.Real` : Sparse matrices of real numbers. [api doc](http://www.cl.cam.ac.uk/~lw525/owl/Owl_sparse_real.html)
* `Sparse.Complex` : Sparse matrices of real numbers. [api doc](http://www.cl.cam.ac.uk/~lw525/owl/Owl_sparse_complex.html)

There are many common functions shared by these four modules, therefore I will use `Dense.Real` in the following examples. These examples should be able to applied to other modules without too much changes, but note some modules do have its own specific functions such as `Dense.Complex.re`.

The following examples can be run directly in `utop`. I assume that you already loaded `owl` library and opened `Owl` module in `utop` by executing the following commands.

```ocaml
#require "owl";;
open Owl;;
```

## Create Matrices
