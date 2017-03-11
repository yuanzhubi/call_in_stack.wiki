Coroutines programming is now widely used now in network programming. It reduces the complexity of non-blocking I/O multiplexing. Stackful coroutines enable you writing non-blocking network server like blocking network server. See [libgo](https://github.com/yyzybb537/libgo),[libco](https://github.com/Tencent/libco)

协程编程现在已经在网络编程中广泛使用。它减少了非阻塞io多路复用的难度。有栈协程能让你用有阻塞服务器网络服务器的语法去写一个无阻塞网络服务器。可以去看看[libgo](https://github.com/yyzybb537/libgo),[libco](https://github.com/Tencent/libco)。

But the stack of a stackful coroutine must pre-allocated before its running. For safety, it is usually a large number of memory(usually 64KB-128KB? To print/cout a long double number costs above 6KB stack in glibc of x64 platform). It lows downs the maximum number of coroutines.

但是我们必须为一个有栈协程在他执行之前分配好堆栈。为了安全，这个堆栈得是一大块内存（一般64KB到128KB？要知道在x64 glibc里，print或者cout一个long double浮点数会消耗超过6KB栈）。这降低了可创建的协程的最大数量、

Sometimes, the most expensive stack cost only happens in some rare case, for example, error dealings. So we must always waste memory to prepare for some unusual case. Another case is the quick sort algorithm(or other recursive function). The size of stack it costs is a variable(The worst case of quick sort of a n-length array is O(n)), but we may not know the variable before coroutine running，so we have to prepare stack for its maximum value.

有时候，消耗堆栈的一般都是一些稀有场景，例如，错误处理。所以我们不得不总是为了预备处理一些不太容易发生的情况而浪费内存。还有一种情况是快速排序算法(或者其它递归函数)。它需要消耗的堆栈数量是一个变量（对一个n长数组执行快排最坏的时候消耗O(n)栈内存），但是我们可能在协程执行前无法知道这个变量的值, 所以我们不得不按它可能出现的最大值去准备堆栈。

call_in_stack is aimed at above problems. It enables you calling a function in a new stack and cost only O(1) stack of the caller. The new stack can be any writable memory, either global array or local array in stack of main function or result of new/malloc with variable size. **It enables for delaying the stack allocation for accuracy allocation.**

call_in_stack 就是用来解决上述问题的，他允许你用一个新的堆栈来调用一个函数，只需消耗调用者O(1)的堆栈。这个新堆栈可以是任何一块可写的内存，可能是一个全局数组或main函数堆栈下的局部数组，也可能是new或malloc的分配的运行时变长空间。**它通过允许延迟堆栈分配来实现精准的堆栈分配。**

Examples:

char buf[12*1024];

void let_us_call_in_stack(){

 int x = 5;

` call_in_stack(buf, &printf, "%d%d%p%f%d%s\n", 1, x, buf, 3.0, x++, "Hello world!");`

 **//printf will run using buf as stack.**


 char* new_buf = new char[12*1024];

` call_in_stack(new_buf, 12*1024, &printf, "%d%d%p%f%d%s\n", 1, x, buf, 3.0, ++x, "Hello world!");`

 delete []new_buf;

** //printf will run using new_buf as stack. **


` call_in_stack(12*1024, &printf, "%d%d%p%f%d%s\n", 1, x, buf, 3.0, ++x, "Hello world!");`

** //printf will run using auto allocated 12*1024 KB memory as stack. **


_ //call_in_stack may calls a function A that also call_in_stack function B while both call_in_stack calling use same global array as stack. This is dangerous!_

` call_in_stack_safe(buf, &printf, "%d%d%p%f%d%s\n", 1, x, buf, 3.0, ++x, "Hello world!");`

** //If let_us_call_in_stack does not run using buf as stack, printf will run using buf as stack, or else  printf will run in the stack of let_us_call_in_stack.**

 **//call_in_stack_safe will check whether the caller and the callee function use the same stack, which is useful in nested using same stack.**

}

Tips:
call_in_stack now only supports x86 & x64 in linux with GCC compiler(CLANG or INTEL compiler may be also supported, but I do not test it for lacking utility. Warmly welcome for your help!).

We define: 
the signed or unsigned integer type char, wchar_t, short, int, long, long long; 
float number type float, double, long double; 
pointer or C++ reference of any type; 
const or volatile modified type of all above type;
are "basic type"

