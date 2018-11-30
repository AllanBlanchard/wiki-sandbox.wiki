This page sums up the verification effort applied to the list module of Contiki-NG using the [Frama-C](https://frama-c.com/) platform. A detailed version of what is explained in this page can be found in these three conference papers:

- NFM 2018: Blanchard, Kosmatov, Loulergue. "Ghosts for Lists: A Critical Module of Contiki Verified in Frama-C"
- TAP 2018: Loulergue, Blanchard, Kosmatov. "Ghosts for Lists: from Axiomatic to Executable Specifications"
- SAC 2019: Blanchard, Kosmatoc, Loulergue. "Logic against Ghosts: Comparison of Two Proof Approaches for a List Module"

# Brief description of the list module and the difficulties to prove such a module

The linked list module of Contiki is one of the most used modules in the core of the OS, being called more than 250 times in 32 modules. The verification of this module is thus a key step for proving many other modules of the OS. Its API is quite rich and relies on type erasure and macros in order to enable some kind of polymorphism. The list cannot be cyclic, thus it maintains item uniqueness. Then, since the list module does not allocate the new cells itself, each operation that adds an element to the list must first ensure that it is not in the list, by removing it. That makes algorithms slightly more complex than "classic" list implementations.

Proving the correctness of linked data structures using automated tools is still a hard task, mainly due to the fact that the source code only shows a partial view of the complete data structure. For example, for a list, most of the time, the only thing we know about it is that some pointer refers to an element of the list, and we cannot directly deduce that some elements precede or follow it. In such a case, showing that "all the other elements" of the list are spatially separated of this element (which is necessary to show that each element is unique in the list, for example) becomes quite complex, as "all the other elements" is hard to define.

# Formalization using ghost arrays

Disclaimer: some aspects of the verification have been simplified. The actual verification is available through this link: ADD.

As reasoning about arrays is something which is most of the time easy with Frama-C, a first idea is to record the shape of the list in an array. Basically, to ensure that when we want to refer to the nth element of the list, we just have to look in the array at the index n-1. Of course, that also implies that when the program modifies the list, we have to accordingly modify the array that models it.

For example, `cArr` is the companion array of the list that start at root:

```
          +--------+--------+--------+--------+----- - - -
    cArr  |  &l1   |  &l2   |  &l3   |  &l4   |
          +--------+--------+--------+--------+----- - - -

root -----> l1 -----> l2 -----> l3 -----> l4 -----> ...
```

If we remove l2 from the list, the array `cArr` must be updated as follows:

```
          +--------+--------+--------+--------+----- - - -
    cArr  |  &l1   |  &l3   |  &l4   |        |
          +--------+--------+--------+--------+----- - - -

root -----> l1 -----> l3 -----> l4 -----> ...
```

Note that, while we want to add `cArr` in the code, we only want to add it for verification (and we do not want the compiler to see this code). In Frama-C, it is done through a feature of ACSL (which is the specification language brought by Frama-C): ghost code. Ghost code is added in annotations, which guarantess that the compiler cannot see it:

```c
int i ; //the compiler sees this variable
//@ ghost int g ; //but not this one
```

While ghost function parameters are currently not supported by Frama-C, they will be in the future. So basically, for each function of the list module, we add some ghost parameters that will allow us to model the list:

```cpp
void* list_pop(list_t list) /*@ ghost (struct list** array, int n) */ ;
```

Then, we have to write a specification of what we expect of each function of the list module. This specification is also written in ACSL that allows us to give to each function a list of precondition that must be verified before we call the function and a list of postcondition that the function guarantees after its execution. 

## Example of specification

## Example of verified client code

## Results of the verification

## Executable specification

# Formalization using ACSL logic lists

## Example of specification

## Example of verified client code

## Results of the verification