## survey of CUDA Unified-Memory

### definition
Unified Memory creates a pool of managed memory that is shared between the CPU and GPU, bridging the CPU-GPU divide. Managed memory is accessible to both the CPU and GPU using a single pointer. The key is that the system automatically migrates data allocated in Unified Memory between host and device so that it looks like CPU memory to code running on the CPU, and like GPU memory to code running on the GPU.

### programming model
### CPU code
```cpp
void sortfile(FILE *fp, int N) {
	char *data;
	data = (char *)malloc(N);
	fread(data, 1, N, fp);
	qsort(data, N, 1, compare);
	use_data(data);
	free(data);
}
```

### GPU code with Unified Memory
```cpp
void sortfile(FILE *fp, int N) {
	char *data;
	cudaMallocManaged(&data, N);
	fread(data, 1, N, fp);
	qsort<<<...>>>(data,N,1,compare);
	cudaDeviceSynchronize();
	use_data(data);
	cudaFree(data);
}
```

### good usage
Deep Copies


### performance
#### speed

#### memory

UVM is implemented through page-fault between CPU and GPU. It makes GPU program easier to be adopted, but not necessarily as fast as possible. Without more investigation, we are not sure this is suitable for high-performance machine learning. Note that the typical bandwidth across PCIE is often about two orders of magnitude slower than accessing the GPU dram itself.


If the model is indeed too large and cannot fit into GPU memory, it may make sense to load parts of the model in parallel, instead of relying on the page faults in the kernels to page in the data.


CUDA transparently migrates dirty pages, which can be slow. Therefore, this allocator is intended for convenience in functional tests only.


### ToDo
need to choose a kind of memory allocator

## Refs
- https://devblogs.nvidia.com/parallelforall/unified-memory-in-cuda-6/
- https://devblogs.nvidia.com/parallelforall/unified-memory-cuda-beginners/
- https://github.com/tensorflow/tensorflow/issues/3678
- https://github.com/tensorflow/tensorflow/commit/cd4f5840
- https://github.com/tensorflow/tensorflow/blob/master/tensorflow/core/common_runtime/gpu/gpu_managed_allocator.h#L23
- https://hpc.sjtu.edu.cn/ppmm15_uma_slides.pdf
- https://www.olcf.ornl.gov/wp-content/uploads/2017/01/SummitDev_Unified-Memory.pdf
