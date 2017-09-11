# Style Guide Home

### Full Table of Contents 

Page | Section
-----|--------
Home | [Full Table of Contents]() [General Information]() [Definitons]()
[Headers]() | [Self-contained Headers]() [The #define Guard]() [Forward Declarations]() [Inline Functions]() [Name and Order of Includes]()
[Scoping]() | [Namspaces]() [Unnamed Namespaces]() [static Variables]() [Nonmember, Static Member and Global Functions]() [Local Variables]() [Static and Global Variables]() 
[Classes]() | [Doing Word in Consructors]() [Implicit Conversions]() [Copyable and Moveable Types]() [Structs VS. Classes]() [Inheritacne]() [Interfaces]() [Operator Overloading]() [Access Control]() [Declaration Order]()
[Functions]() | [Parameter Ordering]() [Write Short Functions]() [reference Arguments]() [Function Overloading]() [Default Arguments]() [Trailing Return Type Syntax]()
[Other C++ Features]() | [Rvalue References]() [Friends]() [Exceptions]() [Run-Time Type Information (RTTY)]() [Casting]() [Streams]() [Preincrement and Predecrement]() [Use of const]() [Use of constexpr]() [Integer Types]() [64-bit Portablility]() [Preprocessor Macros and Definitions]() [0 and Null Pointers]() [sizeof]() [auto]() [Brace Intializer List]() [Lamda Expressions]() [Template Metaprogramming]() [std::hash]() [C++11/14]() [Nonstandard Extentions]() [Aliases]()
[Naming]() | [General Nameing Rules]() [File Names]() [Type Names]() [Variable Names]() [Constant Names]() [Function Names]() [Namespace Names]() [Enumerator Names]() [Macro Names]()
[Comments]() | [Comments Style]() [File Comments]() [Class Comments]() [Function Comments]() [Variable Comments]() [Implimentation Comments]() [Punctuation, Spelling, Grammar]() [TODO Comments]() [Deprecaion Comments]()
[Formatting]() | [Line Length]() [Non-ASCII Characters]() [Spaces VS. Tabs]() [Function Declartations and Definitions]() [Lambda Expressions]() [Functoon Calls]() [Braced Initialize List Format]() [Conditionals]() [Loops and Switch Statements]() [Pointer and References Expressions]() [Boolean Expressions]() [Return Values]() [Variable and Array Initialization]() [Preprocessor Directives]() [Class Format]() [Constructor Initializer List]() [Namespace Formatting]() [Horizontal Whitespace]() [Virtical Whitespace]()
[Exceptions to the Rules]() | [Naming]()  





## General Information
Welcome to the style guide for ExOS. We are creating this document to standardize our everything. All pull requests will be checked against the guide and any failing to meet the requirements herein will be rejected. While we write this document we will be understanding but we will still request changes to your PR, just make the changes and we will accept it. 

### Getting started
If you're just getting started with ExOS please pay particular attention to the naming, formatting and comments sections. 

## Definitions

### Camel case
This casing style is lower first word then every other word has an upper case first letter. I.E.: `thisIsInCamelCase` 

### Paskell case

This casing style is like Camel case but the first letter of every word (including the first) is capitalized. I.E.: `ThisIsInPaskellCase`