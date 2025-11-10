(Under construction)
The FKL API is an API specification that allows C++ massively parallel code to be organized in an very modular way and executed in a very efficient way.

The main goals of the FKL API are:
1. Allow for compile time automatic Fusion, to have the best performance possible on each architecture.
2. Avoid repeating parallel and architecture dependent optimizations and reduce libraries code base footprint.
3. Make it easy for high level code, to be executed in any parallel architecture that supports C++.

# FKL API v1:
This is the first version of the FKL API, which is used in the branch LTS-C++17.

You can check this [paper](https://arxiv.org/abs/2508.07071v2) for an in-depth review of most of the current API, although some elements are missing from that paper and being explained in another yet unreleased follow-up paper.

The FKL API is divided into two main parts:
1. Execution API
2. Builder API

## Execution API
The Execution API is the API that defines how to organiaze the code in order to accomplish the main FKL goals.

It defines a set of hierarchical abstractions, with predefined responsabilities. These concepts go from single thread scope, up to system scheduling scope. Next we list them:

1. Operation: an FKL Operation works at the thread level. Contains the code that a single thread will use to modify data on registers, or read/write from/to DRAM. It should contain at least a C++ compliant version of the implementation, so that by default it can be used on any architecture.
2. Data Parallel Pattern (DPP): an FKL DPP works at the single-chip multiple-thread level, defines the behavior of the threads and defines which threads execute which Operations and in which order. Different parallel architectures will have different implementations of the same DPP.
3. Executor: an FKL Executor handles a DPP and is responsible for defining the number of threads that will participate in the execution, as well as any scheduling between several GPU's or cluster nodes (including the use of other libraries like MPI, NCCL etc...). In this API version, an Executor handles a single DPP at a time.

### Operations
FKL Operations (Ops) are much like compute shaders. They contain the code that will be executed by a single thread. There are several types of Ops and some of them use the thread index to compute data structure indexes from where to read or where to write.

All Ops are structs that have a deleted constructor, therefore they can not be instantiated. All Ops also contain a set of aliases and an static exec() function (except for the IncompleteReadBack Operation).

In order to be able to create an instance of an Operation, we defined the Instantiable Operations (IOps). They get the Op type via template parameter and contain variable members if the Op requires so. The IOp queries the type of those members by checking some of the aliases in Op.  

Ops are classified into the following types:

1. ReadType: reads data in DRAM. The pointer is found iside an inst
2. ReadBackType
3. IncompleteReadBackType
4. UnaryType
5. BinaryType
6. TernaryType
7. MidWriteType
8. WriteType

IOps follow the same classification. They check at compile time that the Op being passed as template parameter is of the same type as the IOp.

In order to make some parts of the code non duplicated, the member variables of each IOp are defined by another struct we called OperationData. The IOps inherit OperationData and pass the Op as a template parameter of OperationData. So the aspect of an IOp declaration is the following:

```C++
template <typename Op>
struct InstantiableOperation : public OperationData<Op> {
   // Implementation
};
```
Additionally, to make things simpler for the final user, we defined a set of special Ops, which allow to perform Horizontal Fusion and to build IOps made of several consecutive Ops, that preserve the shape of the data. These Ops are:

1. BatchRead and BatchWrite: they implement the Horizontal Fusion.
2. FusedOperation: allows to obtain a single IOp, that internally contains several Ops and the data they require. It is based on OperationTuple, an optimized tuple implementation, that reduces the amount of bytes required in the GPU Kernel parameter space.

#### Read Ops

#### ReadBack Ops

#### IncompleteReadBack Ops

#### Unary Ops

#### Binary Ops

#### Ternary Ops

#### MidWrite Ops

#### Write Ops

#### Batch Ops

#### Fused Ops

### Data Parallel Patterns

### Executors

## Builder API
The Builder API, defines a set of factory methods that are required to exist in any FKL Operation and an Operation fusion mechanism that expects that API. Those two components simplify the creation and combination of FKL Operation Instances to the final user.

### Builder API Factories

### Builder API Fuser


