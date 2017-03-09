## TODO

* Let work ctors/dtors (or initializers specified by attributes).
* Let work C++ exceptions.
* Make floating-point comparisons by FCMP (generating result in registers) properly generate results on orderedness.
* Code cost model.
* Code reciprocals.

## Defects

* 4-SIMD instructions are not coded at all.
* Masked stores (STFR, STDFR) are not generated.
* Element swap of SIMD FMA is not utilized.
* Integer SIMD instructions are not generated.
* Modifications should conflict with the original code of SPARC V9.