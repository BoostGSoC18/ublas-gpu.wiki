# opencl namespace

The opencl name space is a name space that allow boost.ublas to do computations on matrices on the gpu which allows for much greater performance for big data 

to enable using opencl you should use \#define ENABLE_OPENCL before the icnluding of 
#include <boost/numeric/ublas/matrix.hpp> and initialize an opencl_device() (described in detail later)

## classes
* **opencl_device**

it is a specifier that is used to initialize a specific device and get its information once to be used in the rest of the code without redoing that anywhere again and also to allow using more than one device in the code

the constructor takes unsigned int number which is the device number 

 
## Functions

* **ublas::matrix<T, F, A> prod(ublas::matrix<T, F, A>& a, ublas::matrix<T, F, A>& b, opencl_device cl_device)**

it takes two matrices that are originally not on the gpu and moves them to the gpu multiplies them on the cl_device and return the results

* **void prod(ublas::matrix<T, F, A>& a, ublas::matrix<T, F, A>& b, ublas::matrix<T, F, A>& result, opencl_device& cl_device)**

does the same as the previous function but takes a refrence to the result matrix as input

* **void copy_to_gpu(ublas::matrix<T, F, A>& m, compute::vector<T>& v, compute::command_queue& queue)**

this function takes a ublas::matrix and moves it to the device that has the command_queue sent as a parameter and executes the copying on the same command queue

## Tests
in ublas test folder a file called "test_opencl.cpp" is used to test the opencl prod() function against the normal ublas prod() and compare the results

## Benchmarking
bench6 is used to benchmark the opencl::prod() function
