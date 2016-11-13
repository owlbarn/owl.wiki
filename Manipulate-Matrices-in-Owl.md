Owl supports four kinds of matrices as blow, all the elements in a matrix are `float` (real/complex) numbers.

* `Dense.Real` : Dense matrices of real numbers. [[api doc]](http://www.cl.cam.ac.uk/~lw525/owl/Owl_dense_real.html)
* `Dense.Complex` : Dense matrices of complex numbers. [[api doc]](http://www.cl.cam.ac.uk/~lw525/owl/Owl_dense_complex.html)
* `Sparse.Real` : Sparse matrices of real numbers. [[api doc]](http://www.cl.cam.ac.uk/~lw525/owl/Owl_sparse_real.html)
* `Sparse.Complex` : Sparse matrices of real numbers. [[api doc]](http://www.cl.cam.ac.uk/~lw525/owl/Owl_sparse_complex.html)

There are many common functions shared by these four modules, therefore I will use `Dense.Real` in the following examples. These examples should be able to applied to other modules without too much changes, but note some modules do have its own specific functions such as `Dense.Complex.re`.

The following examples can be run directly in `utop`. I assume that you already loaded `owl` library and opened `Owl` module in `utop` by executing the following commands.

```ocaml
#require "owl";;
open Owl;;
```

## Create Matrices

There are multiple functions to help you in creating an initial matrix to start with.

```ocaml
Dense.Real.empty 5 5;;        (* create a 5 x 5 matrix with initialising elements *)
Dense.Real.zeros 5 5;;        (* create a 5 x 5 matrix of all zeros *)
Dense.Real.ones 5 5;;         (* create a 5 x 5 matrix of all ones *)
Dense.Real.eye 5;;            (* create a 5 x 5 identify matrix *)
Dense.Real.uniform 5 5;       (* create a 5 x 5 random matrix of uniform distribution *)
Dense.Real.uniform_int 5 5;;  (* create a 5 x 5 random integer matrix *)
Dense.Real.sequential 5 5;;   (* create a 5 x 5 matrix of sequential integers *)
Dense.Real.semidef 5;;        (* create a 5 x 5 random semi-definite matrix *)
Dense.Real.gaussian 5 5;;     (* create a 5 x 5 random Gaussian matrix *)
```
