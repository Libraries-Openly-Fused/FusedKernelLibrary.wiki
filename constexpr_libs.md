In this page we will document how certain things should be implemented in this sub-library, and which kind of code should go into this library.

# Type of contents that should go into this library
1. Any std (C++17) function that is not available as a constexpr function or can not be used in device code and can be needed in many Operations implementation.
2. constexpr vector type operators
3. Other functions not available as constexpr (and/or device), that can be needed with certain frequency in Operations and other parts of the FKL.

# General guidelines:
* Functions must have the shape of name::f() to ensure inlining. name will be substituted with the function name, and f will be f.
* They must be `static constexpr __host__ __device__ __forciline__` member funtions of an struct.
* The struct must not have any template parameter that can be deduced by the types of the parameters passed to f().
* In general, this functions must be relatively simple generalistic utility functions. It should not be necessary for the struct to be template.  
* In all cases, the functions must be compatible with vector types, in the following way:
  * Nomenclature:
    * VT -> VectorType.
    * ST -> ScalarType.
    * VTn, STn -> where n is a number from 1 to N -> numerated vector and scalar types.
    * VTs, STs -> plurals representing template parameter packs.
    * v -> vector value.
    * s -> scalar value.
    * vn, sn -> where n is a number from 1 to N -> numerated vector and scalar variables.
    * vecs, scals -> plurals representing function parameter packs.
  * f(const ST& s):
    * ST is any type that equals true when 'std::is_fundamental_v<ST>'.
    * f(s) should behave as expected for a single scalar value.
  * f(const ST1& s1, const ST2& s2):
    * Both ST1 and ST2 should equal true when using std::is_fundamental_v<>.
    * f(s1, s2) must operate as usual.
  * f(const STs&... scals):
    * f(scals...) must perform reduction of the paramenters.
    * All types must be fundamental `(std::is_fundamental_v<STs> && ...) == true`.
    * `sizeof...(STs)` must be greater than 2 and there must be a func override that is binary, and returns a single value.
    * The variadic func(scals...) will call the binary f(s1, s2) for each pair of parameters in scalarValues.
    * If `scals... = (s1, s2, s3, s4)` then `f(s1, s2, s3, s4) { return f(f(f(s1,s2), s3), s4); }`.
  * f(const VT& v):
    * If the original func is binary `f(s1, s2)` or variadic `f(scals...)`, it will be applied to each one of the elements of v and return an scalar of the type that func should return. Either 'fk::VBase<VT> or a fixed specific type.
    * `f(v) { return f(f(f(v.x, v.y), v.z), v.w); }`.
    * Otherwise, it will apply the operation to each one of the elements of v individually and return a vector type of the same number of channels as VT. 
    * `f(v) { return { f(v.x), f(v.y), f(v.z), f(v.w) } }`.
  * f(const VT1& v1, const VT2& v2):
    * Types VT1 and VT2 should have at least the same number of channels.
    * In this case, f(v1, v2) should work the same way as f(s1, s2), but for each channel of v1 and v2 individually.
    * `f(v1, v2) { return { f(v1.x, v2.x), f(v1.y, v2.y), f(v1.z, v2.z), f(v1.w, v2.w) }; }`.
  * f(const VTs&... vecs):
    * In this case, all types in `VTs...` must have the same number of channels.
    * `f(vecs...)` must treat all values in `(vecs.x)...` as `f(scals...)` and store the result in `output.x`. Then, repeat for each channel.
    * `f(vecs...) { return { f(vecs.x...), f(vecs.y...), f(vecs.z...), f(vecs.w...) }; }`.
  * f(const VT& v, const ST& s) and f(const ST& s, const VT& v):
    * In both cases, we have to apply f() to each of the channels of v with s.
    * `f(v, s) { return {f(v.x, s), f(v.y, s), f(v.z, s), f(v.w, s)}; }`.
    * `f(s, v) { return {f(s, v.x), f(s, v.y), f(s, v.z), f(s, v.w)}; }`.
* Summary for unary functions:
  * f(s): the original function.
  * `f(v) { return { f(v.x), f(v.y), f(v.z), f(v.w) } }`.
* Summary for binary functions:
  * f(s1, s2): the original function.
  * If `scals... = (s1, s2, s3, s4)` then `f(s1, s2, s3, s4) { return f(f(f(s1,s2), s3), s4); }`.
  * `f(v) { return f(f(f(v.x, v.y), v.z), v.w); }`.
  * `f(v1, v2) { return { f(v1.x, v2.x), f(v1.y, v2.y), f(v1.z, v2.z), f(v1.w, v2.w) }; }`.
  * `f(vecs...) { return { f(vecs.x...), f(vecs.y...), f(vecs.z...), f(vecs.w...) }; }`.
  * `f(v, s) { return {f(v.x, s), f(v.y, s), f(v.z, s), f(v.w, s)}; }`.
  * `f(s, v) { return {f(s, v.x), f(s, v.y), f(s, v.z), f(s, v.w)}; }`.
# Specific libs
## constexpr_vector (under construction)
In this file we find:
1. The implementation of abstract functions that apply any operation to a single vector type, or to pairs of VectorxVector, VectorxScalar, ScalarxVector, ScalarxScalar elements.
2. The implementation of vector type basic operators.