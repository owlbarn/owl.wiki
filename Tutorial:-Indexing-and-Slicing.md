Indexing and slicing is arguably one of the most important functions in any numerical library. The flexible design can significantly reduce the code and enable us to write concise algorithms. In this tutorial, I will present how to use `slice` function in Owl.

Before we start, let's clarify some things.

- Slicing refers to the operation that takes part of the data (e.g., ndarrays or matrices) according to the well-defined **slice definition**.

- Slice definition is a `int list list` which clarifies what indices will be accessed and in what order for each dimension of the passed in variable.

- Slice can be applied to all the dense data structures such as Ndarray, Matrix, and Vector. In this tutorial, I will only use Matrix to present examples.


## Basic Rules

The core slicing operation is `slice` which you can find in all Dense modules. Essentially, Owl offers a slicing function very similar to that in Numpy. So if you already know how to slice n-dimensional arrays in Numpy, you should find this tutorial very easy.

The basic grammar is `Mat.slice s x` where `x` is the data (a matrix in this case) to be sliced, and `s` is the slice definition.
