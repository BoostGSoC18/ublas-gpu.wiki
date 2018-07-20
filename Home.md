## GSoC 2018 adding opencl blas suport to uBLAS 

Implementation of Boost's 2018 GSoC Project: Boost.Ublas: adding opencl blas suport to uBLAS 
### Overviews
#### Boost​
Boost is a collection of free, peer-reviewed C++ libraries. We emphasize libraries that work well with the C++ Standard Library. Boost libraries are intended to be widely useful, and usable across a broad spectrum of applications. The Boost license encourages both commercial and non-commercial use.
#### Boost.uBLAS
uBLAS is a C++ template class library that provides BLAS level 1, 2, 3 functionality for dense, packed and sparse matrices. The design and implementation unify mathematical notation via operator overloading and efficient code generation via expression templates.
#### GSoC Idea
* [GSoC idea](https://github.com/boostorg/boost/wiki/Boost-Google-Summer-of-Code-2018#project-3--add-multicore-and-gpu-computations-to-ublas)

The project description is simple: add support of multicore parallel and GPU computations to uBlas ! The realization is not straightforward though. Boost.uBlas is CPU only. If the compilers is able to vectorize, uBlas can take benefit of it. Here we want to extend Boost to the support of parallel architecture and GPU computations to enable it to do big data or deep learning computations.

The student will have to first understand how ublas works and how it generates and optimizes code with the expression template mechanism and then start adding options to enable the use of Boost.Compute. Test will be done on multicore systems and graphics card or computers which support Boost.Compute (through OpenCL for example).

We expect to see the basic matrix operations to be implemented like this. The code will have to be thoroughly documented and a tutorial document provided. We prefer quality of the implementation to exhaustivity.

### Proposal
All the details of my proposal of GSoC 2017.
* [Proposal](https://drive.google.com/file/d/1xbmfHf6tEQcNGhkZDpuvkmMZSM47BbcW/view?usp=sharing)
### Implementation
#### Branch
* [Branch](https://github.com/BoostGSoC18/ublas-gpu/tree/opencl)
#### Commit List
All commits I have done can be found from here:
* [Commit List](https://github.com/BoostGSoC18/ublas-gpu/commits/opencl)

### Acknowledgement
I want to thank my mentor Stefan Seefeld that supported me with all the guidance and info needed through designing and implementing the project and also I want to thank google for giving me the opportunity to contribute in such big project and improve my experience throught it
