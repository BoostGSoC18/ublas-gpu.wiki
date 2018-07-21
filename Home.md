# GSoC 2018 Project (adding opencl blas suport to uBLAS)

### content:
* [Overviews](#overviews)
  * [Boost](#boost)
  * [Boost.uBLAS](#boost_ublas)
  * [GSoC idea](#gsoc_idea)
  * [Proposal](#Proposal)
* [documentation](#documentation)
* [Implementation](#implementation)
  * [Branch](#branch)
  * [Commit list](#commit_list)
  * [The files added during the project](#files_added)
* [Acknowledgement](#acknowledge)


## <a name="overviews"></a>Overviews
### <a name="boost"></a>Boost​
Boost is a collection of free, peer-reviewed C++ libraries. We emphasize libraries that work well with the C++ Standard Library. Boost libraries are intended to be widely useful, and usable across a broad spectrum of applications. The Boost license encourages both commercial and non-commercial use.
### <a name="boost_ublas"></a>Boost.uBLAS
uBLAS is a C++ template class library that provides BLAS level 1, 2, 3 functionality for dense, packed and sparse matrices. The design and implementation unify mathematical notation via operator overloading and efficient code generation via expression templates.
### <a name="gsoc_idea"></a>GSoC Idea
* [GSoC idea](https://github.com/boostorg/boost/wiki/Boost-Google-Summer-of-Code-2018#project-3--add-multicore-and-gpu-computations-to-ublas)

The project description is simple: add support of multicore parallel and GPU computations to uBlas ! The realization is not straightforward though. Boost.uBlas is CPU only. If the compilers is able to vectorize, uBlas can take benefit of it. Here we want to extend Boost to the support of parallel architecture and GPU computations to enable it to do big data or deep learning computations.

The student will have to first understand how ublas works and how it generates and optimizes code with the expression template mechanism and then start adding options to enable the use of Boost.Compute. Test will be done on multicore systems and graphics card or computers which support Boost.Compute (through OpenCL for example).

We expect to see the basic matrix operations to be implemented like this. The code will have to be thoroughly documented and a tutorial document provided. We prefer quality of the implementation to exhaustivity.

## <a name="Proposal"></a>Proposal
Here's a link to the accepted proposal (it has the milestones too)
* [Proposal pdf](https://drive.google.com/file/d/1xbmfHf6tEQcNGhkZDpuvkmMZSM47BbcW/view?usp=sharing)

to sum it up the proposal was to add functions that does the matrix operations on any device that supports opencl and add mechanism for if the user wants to keep matrices on them to do further computations on the device.. but then during the project I finished that and extended the project to include vectors, their operations and matrix-vector operations.

## <a name="documentation"></a>[documentation](https://github.com/BoostGSoC18/ublas-gpu/wiki/openCL-documetation) 

This documentation describes in details: 
* [Why should I use the project additions?](https://github.com/BoostGSoC18/ublas-gpu/wiki/openCL-documetation#why_should_i_use_it)
* [How to use them and how to set up your machine?](https://github.com/BoostGSoC18/ublas-gpu/wiki/openCL-documetation#how_to_use_it)
* [Classes](https://github.com/BoostGSoC18/ublas-gpu/wiki/openCL-documetation#architecture)
* [Supported operations](https://github.com/BoostGSoC18/ublas-gpu/wiki/openCL-documetation#operations)
* [Examples](https://github.com/BoostGSoC18/ublas-gpu/wiki/openCL-documetation#examples)


## <a name="implementation"></a>Implementation

### <a name="branch"></a>Branch
This is the branch I was working on
* [opencl](https://github.com/BoostGSoC18/ublas-gpu/tree/opencl)

### <a name="commit_list"></a>Commit List
All commits I have done can be found from here:
* [Commit List](https://github.com/BoostGSoC18/ublas-gpu/commits/opencl)

### <a name="files_added"></a>The files added during the project
* added [opencl/opencl_core.cpp](https://github.com/BoostGSoC18/ublas-gpu/blob/opencl/include/boost/numeric/ublas/opencl/opencl_core.hpp) : 
which contains the classes and the library setting up api

* added [opencl/operations.cpp](https://github.com/BoostGSoC18/ublas-gpu/blob/opencl/include/boost/numeric/ublas/opencl/operations.hpp) : 
which has the implementation of all the supported operations 

* added all the files that are in [test/opencl/](https://github.com/BoostGSoC18/ublas-gpu/tree/opencl/test/opencl) : 
The files there test all the operations supported with all the data types in these operations..
note : they are tested with each commit online using (travis CI and appveyor)

* added benchmarking for all the uBLAS operations (cpu ones and opencl ones) in folder [benchmarks/](https://github.com/BoostGSoC18/ublas-gpu/tree/opencl/benchmarks) 
(all files presented directly in the folders) and all the files in folder [benchmarks/opencl/](https://github.com/BoostGSoC18/ublas-gpu/tree/opencl/benchmarks/opencl)

note : the new benchmarking files produce files that are plotted into graphs for comparisons using [benchmarks/plot.py](https://github.com/BoostGSoC18/ublas-gpu/blob/opencl/benchmarks/plot.py) (for more infromation refer to the documentation above) 

* edited [test/Jamfile](https://github.com/BoostGSoC18/ublas-gpu/blob/opencl/test/Jamfile) and [benchmarks/Jamfile.v2](https://github.com/BoostGSoC18/ublas-gpu/blob/opencl/benchmarks/Jamfile.v2) to enable running benchmarking and tests automatically with the rest of the library

## <a name="acknowledge"></a>Acknowledgement
I want to thank my mentor Stefan Seefeld that supported me with all the guidance and info needed through designing and implementing the project and also I want to thank google for giving me the opportunity to contribute in such big project and improve my experience throught it
