#C# library wrapped by C++/CLI Bridge used in Native C <br>
The goal of this tutorial is to learn how to access and use a managed C# .Net library from the unmanaged native C world. <br>

#Prerequisites
1. Learn the difference between [stack](http://stackoverflow.com/questions/79923/what-and-where-are-the-stack-and-heap) vs. [native/unmanaged heap](http://stackoverflow.com/questions/6621716/managed-and-unmanaged-heap) vs. [managed heap] (https://msdn.microsoft.com/en-us/library/ee787088(v=vs.110).aspx). All three are used in a C++/CLI library.
    - Memory allocated on the stack can be determined at compile time and does not have to be 'managed' by anyone.
    - Memory allocated on the native/unmanaged heap needs to be managed by the coder (hence unmanaged). It has to be allocated and deleted. It is good practice to avoid this type of memory allocation in C++/CLI.
    - Memory allocated on the managed heap is managed by the garbage collector. This is the primary memory managment for the .Net framework.
2. Learn what a [handle](https://msdn.microsoft.com/en-us/library/yk97tc08.aspx) in C++/CLI is.
3. What the [#define Directive](https://msdn.microsoft.com/en-us/library/teas0593.aspx) is. <br>

#Steps
1. [Create a simple C# library](wiki/CSharpToNativeC_CreateSharp)
