
## What's Eigen?

Eigen is a C++ template library for linear algebra: matrices, vectors, numerical solvers, and related algorithms.

## Facts

* Pure C++ template library
  - **header only**
  - no binary to compile/install
  - no configuration step
  - no dependency (optional only)

```c++
#include <Eigen/Eigen>
using namespace Eigen;
int main() {
  Matrix4f A = Matrix4f::Random();
  std::cout << A << std::endl;
}
```
   ```bash
    g++ -O2 example.cpp -o example
   ```

* Packaged by all Linux distributions, MacOS, Windows
* Opensource: MPL2

## Multi-platforms

* Supported compilers: GCC (≥4.2), MSVC (≥2008), Intel ICC, Clang/LLVM
* Supported systems: 
  - x86/x86_64, ARM, PowerPC
  - Linux, Windows, OSX, IOS
* Supported SIMD vectorization engines:
  - SSE{2,3,4}
  - NEON (ARM)
  - Altivec (PowerPC)

## Large feature set

“unified API” - “all-in-one”

* Core
  - **Matrix and Array manipulation** (~MatLab, 1D & 2D)
* **Basic linear algebra (~BLAS)**
  - incl. triangular & self-adjoint matrix
* LU, Cholesky, QR, SVD, Eigenvalues
  - **Matrix decompositions and linear solvers (~Lapack)**
* Geometry (transformations, ...)
* **Sparse**
  - Manipulation
  - Solvers (LLT, LU, QR & CG, BiCGSTAB, GMRES)
* other modules (**autodiff**, non-linear opt., FFT, etc.)

## fully generic code

* Optimized for both small and large objects
  - Small objects
    - ```Matrix<float,4,4>```
    - malloc-free
    - meta unrolling
  - Large objects
    - means dynamic sizes
    - ```Matrix<float,Dynamic,1>```
    - cache friendly kernels
    - multi-threading (OpenMP)
  - *Vectorization (SIMD)*
  - *Unified API → write generic code*
  - *Mixed fixed/dynamic dimensions*

* Can use custom types everywhere

```c++
typedef Matrix<mpreal,Dynamic,Dynamic> MatrixMP; MatrixMP A, B, X;
// init A and B
// solve for A.X=B using LU decomposition
X = A.lu().solve(B);
```

## **Communication with the world**

* standard matrix representations

 - To Eigen

```c++
float* raw_data = malloc(...);
Map<MatrixXd> M(raw_data, rows, cols);
// use M as a MatrixXd
M = M.inverse();
```

 - From Eigen

```c++
MatrixXd M;
float* raw_data = M.data();
int stride = M.outerStride();
raw_data[i+j*stride]
```

 - **same for sparse matrices**

## Eigen & BLAS

* Call Eigen's algorithms through a BLAS/Lapack API
 - Alternative to *ATLAS, OpenBlas, Intel MKL*
 - External backends
   - Fallback to existing BLAS/Lapack/etc. (done by Intel)
  - Unified interface to many sparse solvers.
 
``` 
`Eigen's API`   `Existing Other libs/apps`
      |                  |
      |            `BLAS/Lapack API`
      |               /
   Eigen's algorithms
```

## Technical aspects

### Expression templates

Example: 

```c++
m3 = m1 + m2 + m3;
```

* Standard C++ way, result:

  ```c++
  class Matrix {
  float m_data[M*N];
  float& operator()(int i, int j) { return m_data[i+j*M]; }
  };
  Matrix operator+(const Matrix& A, const Matrix& B) {
  Matrix res;
    for(int j=0; j<N; ++j)
      for(int i=0; i<M; ++i)
        res(i,j) = A(i,j) + B(i,j);
  return res;
  }
  ```

  ```c++
  tmp1 = m1 + m2;
  tmp2 = tmp1 + m3;
  m3   = tmp2;
  ```

  - 3 loops
  - 2 temporaries
  - 8*M*N memory accesses

* Expression templates

  - “+” returns an expression:

  ```c++
  Sum<Matrix,Matrix>
  operator+(const Matrix& A, const Matrix& B) {
          return Sum<Matrix,Matrix>(A,B);
  }
  template<typename type_of_A, typename type_of_B>
  class Sum {
          const type_of_A &A;
          const type_of_B &B;
  };
  ```

  - build a expression tree

   <img src = "https://github.com/PaddlePaddle/Paddle/wiki/refactor_discuess/expression.png" width=300>

   **m3 = ** m1 + m2 + m3

  ```c++
  Assign<Matrix, Sum< Sum<Matrix,Matrix>, Matrix > >
  ```

* Immediate question: How to evaluate this?

  - Evaluation of expressions: top-down creation of an evaluator
  – assignment evaluator (dest <- source):

  ```c++
  template<Dest, Source>
  class Evaluator< Assign<Dest,Source> > {
  Evaluator<Dest> evalDst(dest);
  Evaluator<Source> evalSrc(source);
  void run() {
    for(int i=0; i<evalDst.size(); ++i)
      evalDst.coeff(i) = evalSrc.coeff(i);
    }
  };
  ```
 
 Conclusion: m3 = m1 + m2 + m3; 

   <img src = "https://github.com/PaddlePaddle/Paddle/wiki/refactor_discuess/eva_expression.png" width=600>

  - 1 loop
  - no temporaries
  - 2 memory accesses
  - reduce temporaries, memory accesses, cache misses

