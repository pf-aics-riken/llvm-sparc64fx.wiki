## TODO

* Let work ctors/dtors (or initializers specified by attributes).
* Let work C++ exceptions.
* Make floating-point comparisons by FCMP (generating result in registers) properly generate results on orderedness.

* Code cost model.
* Code reciprocals.

* 4-SIMD instructions are not coded at all.
* Masked stores (STFR, STDFR) are not generated.
* Element swap of SIMD FMA is not utilized.
* Integer SIMD instructions are not not generated.

* Isolate the modifications from SPARC V9.  It is certainly true that the modifications conflicts with the original code.
