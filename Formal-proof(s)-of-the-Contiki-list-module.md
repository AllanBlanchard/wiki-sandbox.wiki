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

We rely on these ghost parameters to express the specification of the list module. This is done, again, using ACSL that allows us to give to each function a list of precondition that must be verified before we call the function and a list of postcondition that the function guarantees after its execution. As the specification of the list module relies on the notion of "equivalence" between the list and the array that models it, we need to expression this "equivalence". This is done thanks to an inductive predicate:

```cpp
/*@
  inductive linked_n{L}(struct list *root, 
                        struct list ** array, integer index, integer n, struct list *bound)
  {
    case linked_n_bound{L}:
      \forall struct list ** array, *bound, integer index ;
	0 <= index <= MAX_SIZE ==>
	  linked_n(bound, array, index, 0, bound);
        
    case linked_n_cons{L}:
      \forall struct list *root, ** array, *bound, integer index, n ;
        0 < n ==> 0 <= index ==> 
        0 <= index + n <= MAX_SIZE ==>
	\valid(root) ==> root == array[index] ==>
	linked_n(root->next, array, index + 1, n - 1, bound) ==>
	  linked_n(root, array, index, n, bound);
  }
*/
```

This predicate states that a list segment of length `n` starting from `root` and ending at `bound` is equivalent to its companion `array` starting from a given `index`. We distinguish two cases, either this segment is empty (the list starts and ends with the same element) and has a size of 0 (case `linked_n_bound`), or it contains at least one element, and in this case, we first have to check some properties about the indexes (basically that they do not go out of the array) and, more important, that the `root` is a valid memory location, that this value can be found at the position `index` in the array, and that the remaining part of the segment is also linked to the array starting at the next index, in this case, the list is linked to its companion array.

## Example of specification

The equivalence `linked_n` is the most important property we have to maintain during the verification. Now, we present an example of specification for the `list_pop` function, instrumented with the required ghost code.

```cpp
/*@
  requires \valid(list);
  requires ValidArray : \valid( array + (0 .. MAX_SIZE - 1) );
  requires Linked : linked_n (*list, array, 0, n, NULL);

  requires Separation:
    \forall integer y, z; 0 <= y < n && 0 <= z < n && y != z ==> 
        \separated(* (array+y), *(array+z));

  ensures \result == \at(*list, Pre);

  behavior empty :
    assumes n == 0;

    ensures linked_n (*list, array, 0, 0, NULL);
    assigns \nothing;

  behavior more:
    assumes n >= 1;

    ensures *list == \at((*list)->next, Pre);
    ensures array_left_shifted{Pre, Post} (array, 0, n - 1);
    ensures linked_n (*list, array, 0, n - 1, NULL);    
    ensures Separation:
      \forall integer y, z ; 0 <= y < n - 1 && 0 <= z < n - 1 && y != z ==> 
          \separated(* (array+y), *(array+z));

    ensures NoMoreHere:
      \forall integer x ; 0 <= x < n-1 ==> \separated(array[x], \result);

    assigns *list, array[0 .. n-2];
        
  complete behaviors;
  disjoint behaviors;
*/
struct list * list_pop (list_t list) /*@ ghost(struct list ** array, int n) */ {
  struct list *l = *list;
  if(*list != NULL) {
    //@ ghost array_pop(array, 0, n, *list, NULL);
    //@ ghost Rest: ;
    *list = ((struct list *)*list)->next;
    //@ assert unchanged{Rest,Here}(array, index, index + n - 1);
  }
  return l;
}
```

Let us give some details about the specification. 

The different `requires` clauses lists the preconditions of the function. The list handler must be a valid memory location. Then, we require the array to be valid for a given maximum size. Here, we set the `MAX_SIZE` value to `INT_MAX`, which is not a problem since the array does not really exists in the program, it is only there for verification (however, we will give more details about this in the section about "Executable specification"). Then, we find our equivalence predicate that must be true before calling the function. Finally, we state that each cell of the list must be separated from all the others.

Then we can find the ensures clause. One of them is always applicable, the `\result` of the function must be the value previously pointed by the list handler (so, either `NULL` or the first element of the list). Then we differentiate two cases: the list is empty, or not. If the list is empty, we just maintain the equivalence and assure that we do not modify the memory (`assigns \nothing`), all other properties trivially follow. If the list is not empty, we first state that the list handler now points to the old second element of the list, that all the element of the array have been shifted to the left (in order to maintain the equivalence), that the equivalence now holds for a size on `n-1` (we have removed an element), that the elements of the list are still separated from each other, and that the element that was in the beginning is not the list any more. Note that the function now assigns the list handler and the memory cells of the array.

This assignment in the array is done through the ghost function call to `array_pop` that ensures that all the elements of the array are shifted to the beginning. This function of course also has its own specification.

Finally, we detail a step of verification. In the previous code, you can note the presence of an assertion:

```cpp
//@ assert unchanged{Rest,Here}(array, index, index + n - 1);
```

This assertion is introduced to guide the automatic proof. Indeed, before this assertion, we have an instruction that assigns the memory, so it is common in this case that some properties cannot be directly verified any more. Here, the properties that we have learned after the call to the function `array_pop` (from its post-condition) could be invalidated by the write to the memory. This is for example the case of the equivalence between the array and the list starting from the second element (since we have removed the first one from the array).

Verifying that it is still the case would require to reason by induction, which is hard for automatic provers. Here, we state a lemma that show that provided that we know the equivalence at a program point `L1`, and that the content of the array did not change from `L1` to `L2`, we now that the equivalence still holds at `L2`:

```cpp
/*@
  lemma stay_linked{L1, L2}:
    \forall struct list *root, **array, *bound, integer i, n ;
      linked_n{L1} (root, array, i, n, bound) ==>
      unchanged{L1, L2}(array, i, i+n) ==>
        linked_n{L2} (root, array, i, n, bound);
*/
```

This lemma is proved using the [Coq Proof Assistant](https://coq.inria.fr/), and can then be used by the automatic solvers provided that we gave them enough information. For example, in `list_pop`, they learn the equivalence from the post-condition of `array_pop`, we add the knowledge of `unchanged` and they can deduce the equivalence at the end of the `if` block.

## Example of verified client code

## Results of the verification

## Executable specification

# Formalization using ACSL logic lists

## Example of specification

## Example of verified client code

## Results of the verification