In cxx directory

For C++ Compilation and Benchmarking
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INTERPROCEDURAL_OPTIMIZATION=True -DUSE_CUDA=false
make -j


For Cuda Compilation and Benchmarking
$ cmake  -DCMAKE_BUILD_TYPE=Release -DCMAKE_INTERPROCEDURAL_OPTIMIZATION=True -DUSE_CUDA=true
make -j
