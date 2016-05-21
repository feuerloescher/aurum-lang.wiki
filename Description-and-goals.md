### Basic Features
* C++ oriented language
* Easy package management
* Operator overloading
* Simple class and trait system
* Generics system
* Safe code practice (pointer arithmetics only through proxy classes)
* No garbage collection and no manual memory management, but automatic reference counting (only through proxy classes like HeapStorage, which implements reference counting and copy-on-write)
* Strict mode, where warnings are treated as errors
* Compile-time functions and macros (like "constexpr" in C++)
* Functions are first class objects
* Generators with "yield"
* Copy-by-value for class instances (like the move-constructor in C++)
* SSE Modifier
* Implicit class references in methods
* Copy-on-write for big Collections
* Option type that doesn't need to be checked for null
* Only const variables can be passed to other threads
* const modifier cannot be added/removed
* Optional automatic usage of stack memory for small Collections
* Return Value Optimization
* Tail Call Optimization
* Function export
* Optional automatic checks for array bounds 

### Goals
* The language should be immune to memory leaks and segmentation faults, so it can be used in security-dependent applications
* Minimal verbosity (unlike Java)
* Maximal performance without using assembly code, transparent and modifier-based optimization (like the copy-constructor in C++, mutable and restrict attributes, function specific optimization level)
* Fast compilation
* Simple and small grammar, no preprocessor
* Small and powerful standard library
* C/C++ library support (in unsafe mode, with SWIG)
* Fast Generic/Template compilation
* Restricted inline function usage (inline function must not contain other inline function)
* Reference optimization on local objects
* Heavy stack usage, references are pointers to allocated stack slots

### Basic 
* byte, short, int, long (1, 2, 4, 8 Bytes)
* Array[T] (T[] with length)
* String (char[] with utility methods)

### Miscellaneous
* Take the idea of the programming languages Go and Rust and take it further
* Influenced by C, C++, Rust, Go, D, Nim, Scala and Java

### Links
* <http://llvm.lyngvig.org/Articles/Mapping-High-Level-Constructs-to-LLVM-IR>
* <http://www.drdobbs.com/architecture-and-design/so-you-want-to-write-your-own-language/240165488?pgno=2>
* <http://beza1e1.tuxen.de/articles/proglang_mistakes.html>
* <http://beza1e1.tuxen.de/articles/faster_than_C.html>
* <https://en.wikipedia.org/wiki/LALR_parser#Implementation_issues>
* <http://stackoverflow.com/questions/6319086/are-gcc-and-clang-parsers-really-handwritten>


