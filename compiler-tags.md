# types of compiler tags
* [sf]=source file without extension
* [obj]=respective object tag
* [lang]=respective language tag
# compiler command format
[sf] [obj] [lang]
# language tags
|    tag    |language|output file|compiler used|
|-----------|--------|-----------|-------------|
|-java      |  java  | [sf].java | compileJava |
|-fort      |fortran | [sf].f90  | compileFort |
|-cpp       |  c++   | [sf].cpp  | compileCpp  |
|-cpp_header|  c++   | [sf].h    | compileCpp  |
# object tags
|tag|             effect               |
|---|----------------------------------|
|-1 |enables preprocessor object files |
|-0 |disables preprocessor object files|