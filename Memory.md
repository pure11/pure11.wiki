### Automatic memory management for PureScript values

PureScript types that map to C/C++ primitive types — booleans, integers, floating point numbers, etc. — are created on the stack. For non-primitive PureScript values, two automatic memory management mechanisms are available:

* Reference counting via the C++11 standard library's [`std::shared_ptr`](http://en.cppreference.com/w/cpp/memory/shared_ptr) (the default)
* [The Boehm-Demers-Weiser Garbage Collector](http://hboehm.info/gc/) (requires installation of the appropriate library for the compiler target [[see installation instructions](https://github.com/andyarvanitis/pure11#getting-started)])

You can make this choice when you compile your program ([instructions](https://github.com/andyarvanitis/pure11#getting-started)). It doesn't affect PureScript source or generated intermediate (C++11) code; it only affects the resulting binaries and "mode" of the runtime. In general, using reference counting instead of the garbage collector can cause your code to run more slowly. However, you might want to use it if the BDW GC is not available on your system or if you understand the tradeoffs and your needs require or favor it.

### Automatic memory management and the FFI

The Pure11 FFI provides ways to pass data between code generated from PureScript and non-generated C/C++ code from existing libs, custom native code, etc. You can also easily specify whether its memory lifetime will be managed automatically or manually. The methods for doing this are the same for GC and reference counting, so you shouldn't need to change any code if switching between the two.

#### Managed data

Pure11 provides an opaque, managed "smart" pointer templated type: `managed<T>` (from namespace `PureScript`). You can construct new instances using function `make_managed<T>(...)` or `make_managed_and_finalized<T>(...)`. You can pass these to and from PureScript functions and data types.

For example:
```C++  
class MyData {
  public:
  std::string name;
  MyData(std::string s) : name(s) {}
  ...
};

using namespace PureScript;

auto foo = make_managed<MyData>("my name");

any result = somePureScriptFunction(foo);
...
```    


When using `make_managed<T>`, destructors are not called (or at least, are not guaranteed to be called) during release. If you would like the class destructor to be called as a finalizer, use `make_managed_and_finalized<T>` instead.

Values can be extracted from the PureScript `any` type using the provided cast function:

```C++  
any foo(const any& a) {
  auto& foo = cast<MyData>(a);
  std::cout << foo.name << std::endl;
  ...
}
```

#### Unmanaged data

Data which needs to be passed to PureScript functions, but not its ownership, is also supported. Pass it in and extract it as a `void` pointer:
```C++  
auto foo = new MyData("name of manually managed thing");

any result = somePureScriptFunction((void*)foo);
...
auto bar = (MyData*)(cast<void*>(result));

std::cout << bar->name << std::endl;
...

delete bar;
```    
