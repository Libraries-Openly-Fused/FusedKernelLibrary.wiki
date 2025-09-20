In this page we will document how certain things should be implemented in this sub-library, and which kind of code should go into this library.

# Type of contents that should go into this library
1. Any std (C++17) function that is not available as a constexpr function or can not be used in device code and can be needed in many Operations implementation.
2. constexpr vector type operators
3. Other functions not available as constexpr (and/or device), that can be needed with certain frequency in Operations and other parts of the FKL.

TODO 
* In all cases, the functions must be compatible with vector types, in the following way:
  * func(const ScalarType& scalarValue):
    * ScalarType is any type that equals true when 'std::is_fundamental_v<ScalarType>'.
    * func(s) should behave as expected for a single scalar value.
  * func(const ScalarType1& scalarValue1, const ScalarType2& scalarValue2):
    * Both ScalarType1 and ScalarType2 should equal true when using std::is_fundamental_v<>.
    * func(s1, s2) must operate as usual.
  * func(const ScalarTypes&... scalarValues):
    * func(s...) must perform reduction of the paramenters
    * All types must be fundamental `(std::is_fundamental_v<ScalarTypes> && ...) == true`.
    * `sizeof...(ScalarTypes)` must be greater than 2 and there must be a func oberride that is binary, and returns a single value.
    * The variadic func(s...) will call the binary func(val1, val2) for each pair of parameters in scalarValues.
    * Imagine `scalarValues... = (s1, s2, s3, s4)` then `func(s1, s2, s3, s4) { return func(func(func(s1,s2), s3), s4); }`.
  * func(const VectorType& vecVal):
    * If the function is supposed to apply some sort of reduction, it will be applied to each one of the elements of vecVal, and return an scalar of the type that func should return. Either 'fk::VBase<VectorType> or a fixed specific type. `func(func(func(vecVal.x, vecVal.y), vecVal.z), vecVal.w)`
    * Otherwise, it will apply the operation to each one of the elements of vecVal
  * func(const VectorType1& vecVal1, const VectorType2& vecVal2):
    * 
  * func(const VectorTypes&... vecValues):
    * In this case, all types in VectorTypes... must have the same number of channels.
    * func(v...) must treat all values in (vecValues.x)... as it would treat a sequence of scalar parameters and store the result in output.x.
    * Then, repeat for each channel.
  ```C++
  constexpr size_t channels = fk::cn<fk::get_t<0, VectorTypes...>>;
  ((fk::cn<VectorTypes> == channels) && ...) == true;
  ```
  * func(const VectorType& vecVal, const ScalarType& scalarVal):
# Specific libs
## constexpr_vector (under construction)
In this file we find:
1. The implementation of vector type basic operators
2. The implementation of abstract functions that apply any operation to a single vector type, or to pairs of VectorxVector, VectorxScalar, ScalarxVector, ScalarxScalar elements.