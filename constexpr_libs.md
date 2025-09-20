In this page we will document how certain things should be implemented in this sub-library, and which kind of code should go into this library.

# Type of contents that should go into this library
1. Any std (C++17) function that is not available as a constexpr function or can not be used in device code and can be needed in many Operations implementation.
2. constexpr vector type operators
3. Other functions not available as constexpr (and/or device), that can be needed with certain frequency in Operations and other parts of the FKL.

# General guidelines:
* Functions must have the shape of FunctionName::f() to ensure inlining.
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
  * func(const ST& s):
    * ST is any type that equals true when 'std::is_fundamental_v<ST>'.
    * func(s) should behave as expected for a single scalar value.
  * func(const ST1& s1, const ST2& s2):
    * Both ST1 and ST2 should equal true when using std::is_fundamental_v<>.
    * func(s1, s2) must operate as usual.
  * func(const STs&... scals):
    * func(scals...) must perform reduction of the paramenters.
    * All types must be fundamental `(std::is_fundamental_v<STs> && ...) == true`.
    * `sizeof...(STs)` must be greater than 2 and there must be a func override that is binary, and returns a single value.
    * The variadic func(scals...) will call the binary func(s1, s2) for each pair of parameters in scalarValues.
    * If `scals... = (s1, s2, s3, s4)` then `func(s1, s2, s3, s4) { return func(func(func(s1,s2), s3), s4); }`.
  * func(const VT& v):
    * If the original func is binary `func(s1, s2)` or variadic `func(scals...)`, it will be applied to each one of the elements of v and return an scalar of the type that func should return. Either 'fk::VBase<VT> or a fixed specific type.
    * `func(v) { return func(func(func(v.x, v.y), v.z), v.w); }`.
    * Otherwise, it will apply the operation to each one of the elements of v individually and return a vector type of the same number of channels as VT. 
    * `func(v) { return { func(v.x), func(v.y), func(v.z), func(v.w) } }`.
  * func(const VT1& v1, const VT2& v2):
    * Types VT1 and VT2 should have at least the same number of channels.
    * In this case, func(v1, v2) should work the same way as func(s1, s2), but for each channel of v1 and v2 individually.
    * `func(v1, v2) { return { func(v1.x, v2.x), func(v1.y, v2.y), func(v1.z, v2.z), func(v1.w, v2.w) }; }`.
  * func(const VTs&... vecs):
    * In this case, all types in `VTs...` must have the same number of channels.
    * `func(vecs...)` must treat all values in `(vecs.x)...` as `func(scals...)` and store the result in `output.x`. Then, repeat for each channel.
    * `func(vecs...) { return { func(vecs.x...), func(vecs.y...), func(vecs.z...), func(vecs.w...) }; }`.
  * func(const VT& v, const ST& s) and func(const ST& s, const VT& v):
    * In both cases, we have to apply func() to each of the channels of v with s.
    * `func(v, s) { return {func(v.x, s), func(v.y, s), func(v.z, s), func(v.w, s)}; }`.
    * `func(s, v) { return {func(s, v.x), func(s, v.y), func(s, v.z), func(s, v.w)}; }`.
* Summary for func(s):
  * `func(v) { return { func(v.x), func(v.y), func(v.z), func(v.w) } }`.
* Summary for func(s1, s2):
  * If `scals... = (s1, s2, s3, s4)` then `func(s1, s2, s3, s4) { return func(func(func(s1,s2), s3), s4); }`.
  * `func(v) { return func(func(func(v.x, v.y), v.z), v.w); }`.
  * `func(v1, v2) { return { func(v1.x, v2.x), func(v1.y, v2.y), func(v1.z, v2.z), func(v1.w, v2.w) }; }`.
  * `func(vecs...) { return { func(vecs.x...), func(vecs.y...), func(vecs.z...), func(vecs.w...) }; }`.
  * `func(v, s) { return {func(v.x, s), func(v.y, s), func(v.z, s), func(v.w, s)}; }`.
  * `func(s, v) { return {func(s, v.x), func(s, v.y), func(s, v.z), func(s, v.w)}; }`.
# Specific libs
## constexpr_vector (under construction)
In this file we find:
1. The implementation of abstract functions that apply any operation to a single vector type, or to pairs of VectorxVector, VectorxScalar, ScalarxVector, ScalarxScalar elements.
2. The implementation of vector type basic operators.