# Performance Analysis Survey

This page will list summaries of existing techniques for performance analysis and optimization.  The purpose of this survey is to make an informed decision on how to design Paddle's performance benchmarking tools.

## Profiling tools

### Intel VTune

https://software.intel.com/en-us/intel-vtune-amplifier-xe

### NVidia Visual Profiler

https://developer.nvidia.com/nvidia-visual-profiler

## Survey of self-tuning or easily auto-tunable frameworks

### ATLAS BLAS - Automatically Tuned Linear Algebra Software

http://math-atlas.sourceforge.net/

### FFTW - Fastest Fourier Transform in the West

http://www.fftw.org/

FFTW's approach for speeding up computation is three-fold (as mentioned in their [FAQ](http://www.fftw.org/faq/section4.html#howworks))
* At runtime, based on compiler and machine characteristics, this library creates a “plan” for FFT computation among different techniques.
* They use code generation to optimize small routines
* They optimize computation based on a machine’s memory hierarchy.

A large amount of engineering effort has gone into this package.  It is unlikely that Paddle contributors have the bandwidth to take a similar approach, since we want to make computation on a variety of CPU/GPU models faster, and we also have more operation types.  Ideally, we can rely on a library to make the decisions at runtime on which implementations to use.

### CUB - CUDA Unbound

https://github.com/NVlabs/cub

## Low-level IR -> Machine code

### Halide

### NNVM

### TVM

### XLA
