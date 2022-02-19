## About
Spec# is a programming system [created by](https://www.microsoft.com/en-us/research/project/spec/) Microsoft Research for developing correct .NET programs. Spec# was originally conceived as an extension to the C# language with constructs like non-null types and method contracts for creating specifications for object-oriented .NET software and came with a complete toolset featuring a compiler, an IDE extension to Visual Studio 2005/2008, and a static program verifier codenamed Boogie.

![img](https://dm2301files.storage.live.com/y4mSssJpQruPl6sHXwlLd9OSV4QKKKdoXti054ox7aC08d0WCxG1dgotOIy7E4GTG7-TCCjYyAeEKjcKDfF2872Z-VcCiwvwC6QE44ZphOqXu0HtEKQYDwAwubx0_N05nSlVEB2Ti90oV0lkgKhDJsLoUWT0RmEpyDdvucsGTYGtzXh9vG1BSyFJFzubdTFB2yb?width=853&height=680&cropmode=none)

Boogie was later spun off to its own [independent project](https://www.microsoft.com/en-us/research/project/boogie-an-intermediate-verification-language/) and is now [widely used](https://github.com/boogie-org/boogie) as a general-purpose intermediate verification language.

## Spec# in Silver
Spec# originally targeted the C# 2.0 language specification and .NET 2.0. Silver uses an [updated fork](https://github.com/allisterb/specsharp-ms) of Spec# which targets the .NET Framework 4.x so it can run without issue on modern systems and removes the outdated Visual Studio extension in favor of an updated command-line compiler and [project system](https://github.com/allisterb/Silver/tree/master/src/Silver.Compiler) that can handle modern .csproj project files. 

The Spec# system consists of:

* The Spec# programming language. Spec# is an extension of the object-oriented language C#. It extends the type system to include non-null types and checked exceptions. It provides method contracts in the form of pre- and postconditions as well as object invariants.

* The Spec# compiler. Integrated into the Microsoft Visual Studio development environment for the .NET platform, the compiler statically enforces non-null types, emits run-time checks for method contracts and invariants, and records the contracts as metadata for consumption by downstream tools.

* The Spec# static program verifier. This component (codenamed Boogie) generates logical verification conditions from a Spec# program. Internally, it uses an automatic theorem prover that analyzes the verification conditions to prove the correctness of the program or find errors in it.



One of the basic ways to implement a specification is via a method contract. A contract specifies an agreement between a method (the callee) and the code that calls it (the caller) about what both sides can expect the state of a program to be in before the method is called and after. Statically typed languages already contain the notion of a method contract in a method's signature which defines the layout of the data the program will pass to the method (by putting this data on the machine stack before the method call for instance)

