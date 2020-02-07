This page sums up the verification effort applied to the list module of Contiki-NG using the [Frama-C](https://frama-c.com/) platform. A detailed version of what is explained in this page can be found in these three conference papers:

- NFM 2018: Blanchard, Kosmatov, Loulergue. "[Ghosts for Lists: A Critical Module of Contiki Verified in Frama-C](https://allan-blanchard.fr/publis/bkl_nfm_2018.pdf)"
- TAP 2018: Loulergue, Blanchard, Kosmatov. "[Ghosts for Lists: from Axiomatic to Executable Specifications](https://hal.inria.fr/hal-01811922/document)"
- SAC 2019: Blanchard, Kosmatov, Loulergue. "[Logic against Ghosts: Comparison of Two Proof Approaches for a List Module](https://allan-blanchard.fr/publis/bkl_sac_2019.pdf)"
- NFM 2019: Blanchard, Loulergue, Kosmatov. "[Towards Full Proof Automation in Frama-C using Auto-Active Verification](https://allan-blanchard.fr/publis/blk_nfm_2019.pdf)"

(All these PDFs are final authors versions)

# The VESSEDIA project

The expansion of devices connected to the Internet raises many security risks. One promising way to tackle this challenge is to use formal methods, which is one of the goals of the EU H2020 VESSEDIA project. While the project fund the enhancing of the existing formal methods tools, it also proposes to demonstrate their usability on real-world use-cases. One of them in the Contiki Operating system.

Website: [https://vessedia.eu/](https://vessedia.eu/)

# Brief description of the list module and the difficulties to prove such a module

The linked list module of Contiki is one of the most used modules in the core of the OS, being called more than 250 times in 32 modules. The verification of this module is thus a key step for proving many other modules of the OS. Its API is quite rich and relies on type erasure and macros in order to enable some kind of polymorphism. The list cannot be cyclic, thus it maintains item uniqueness. Then, since the list module does not allocate the new cells itself, each operation that adds an element to the list must first ensure that it is not in the list, by removing it. That makes algorithms slightly more complex than "classic" list implementations.

Proving the correctness of linked data structures using automated tools is still a hard task, mainly due to the fact that the source code only shows a partial view of the complete data structure. For example, for a list, most of the time, the only thing we know about it is that some pointer refers to an element of the list, and we cannot directly deduce that some elements precede or follow it. In such a case, showing that "all the other elements" of the list are spatially separated of this element (which is necessary to show that each element is unique in the list, for example) becomes quite complex, as "all the other elements" is hard to define.

# How to check the proofs

We provide three archives, available through these links:

- [Ghost arrays](https://allan-blanchard.fr/code/contiki-list-verified-arrays.zip)
- [ACSL lists](https://allan-blanchard.fr/code/contiki-list-verified-acsl-list.zip)
- [ACSL lists + AutoActive](https://allan-blanchard.fr/code/auto-active-nfm-2019.zip)

The versions of the tools on which each verification has been done is indicated in the README of each archive. Most of this should work on newer versions, but some adjustments might be needed to get a complete proof.

We suggest to install Frama-C, Why3, Alt-Ergo and Coq through [OPAM](https://opam.ocaml.org/). Command:

```
opam install frama-c why3 alt-ergo coq
```

CVC4 is available on [the website of the tool](http://cvc4.cs.stanford.edu/web/).

The instructions to run the proofs are provided in the README file in each archive. Note that the verification can take a lot of time, and that it can be necessary to put a higher timeout for automatic solvers depending on how fast is your hardware. This variable can be configured in the `verification_script.sh` by modifying `TIMEOUT` (value expressed in seconds).

It is also possible to directly explore the source code and run the proof from the GUI with the command:

```
frama-c-gui list.c
```

# Formalization using ghost arrays

> Note 1: in the remaining of the Wiki, we present the idea of the verification. However, it requires some basic 
> knowledge about ACSL, the specification language used in Frama-C. We refer to 
> - [ACSL tutorial](https://frama-c.com/download/acsl-tutorial.pdf) to learn the basics,
> - [ACSL documentation](https://frama-c.com/download/frama-c-acsl-implementation.pdf) for the details of the language
>
> If you are interested in getting a deeper knowledge of how to use Frama-C and its WP plugin, we refer to:
> - [WP tutorial](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-en.pdf)
>
> Note 2: some aspects of the verification have been simplified. We refer to the article and the source code
> to see the actual one.

As reasoning about arrays is something which is most of the time easy with Frama-C, a first idea is to record the shape of the list in an array. Basically, to ensure that when we want to refer to the nth element of the list, we just have to look in the array at the index n-1. Of course, that also implies that when the program modifies the list, we have to accordingly modify the array that models it.

For example, `cArr` is the companion array of the list that start at root:

```c
struct list* root ;
list_t l = &root ;

struct list* cArr [ SIZE ] ;
```

(Of course, the content of the array needs to be the right one, and we will explain later how it is ensured).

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

Note that, while we want to add `cArr` in the code, we only want to add it for verification (and we do not want the compiler to see this code). In Frama-C, it is done through a feature of ACSL (which is the specification language brought by Frama-C): ghost code. Ghost code is added in annotations, which guarantees that the compiler cannot see it:

```c
int i ; //the compiler sees this variable
//@ ghost int g ; //but not this one
```

While ghost function parameters are currently not supported by Frama-C, they will be in the future. In this wiki, we use the right syntax, in the study we just added parameters to the function without specifying them as ghosts. Basically, for each function of the list module, we add some ghost parameters that will allow us to model the list:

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

The equivalence `linked_n` is the most important property we have to maintain during the verification. Now, we present an example of specification for the `list_pop` function, instrumented with the required ghost code. Note that this specification is slightly simplified compared to the real one.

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

Then we can find the ensures clause. One of them is always applicable, the `\result` of the function must be the value previously pointed by the list handler (so, either `NULL` or the first element of the list). Then, we differentiate two cases: the list is empty, or not. If the list is empty, we just maintain the equivalence and assure that we do not modify the memory (`assigns \nothing`), all other properties trivially follow. If the list is not empty, we first state that the list handler now points to the old second element of the list, that all the element of the array have been shifted to the left (in order to maintain the equivalence), that the equivalence now holds for a size on `n-1` (we have removed an element), that the elements of the list are still separated from each other, and that the element that was in the beginning is not the list any more. Note that the function now assigns the list handler and the memory cells of the array.

This assignment in the array is done through the ghost function call to `array_pop` that ensures that all the elements of the array are shifted to the beginning. This function of course also has its own specification. That is how the array is kept up to date with respect to the list. Each function that updates the list also contains some ghost code that ensures that the companion array always corresponds to its list.

Finally, we detail a step of verification. In the previous code, you can note the presence of an assertion:

```cpp
//@ assert unchanged{Rest,Here}(array, index, index + n - 1);
```

This assertion is introduced to guide the automatic proof. Indeed, before this assertion, we have an instruction that assigns the memory, so it is common in this case that some properties cannot be directly verified any more. Here, the properties that we have learned after the call to the function `array_pop` (from its post-condition) could be invalidated by the write to the memory. This is for example the case of the equivalence between the array and the list starting from the second element (since we have removed the first one from the array).

Verifying that it is still the case would require to reason by induction, which is hard for automatic provers. Here, we define a lemma that states that provided that we know the equivalence at a program point `L1`, and that the content of the array did not change from `L1` to `L2`, we now that the equivalence still holds at `L2`:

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

We also verified some client functions to evaluate the usability of the specification provided of the list API. The next examples illustrate what it would look like with the support of ghost parameters. We hide the definition of the different separation properties in a user defined predicate.

```cpp
/*@
  requires \valid(list) && \valid( array + (0 .. MAX_SIZE - 1) );
  requires separated_list(list, array, 0, 0);

  requires \valid(l1) && \separated(l1, list);
  requires \separated(l1, array + (0 .. MAX_SIZE-1));
  requires \valid(l2) && \separated(l2, list);
  requires \separated(l2, array + (0 .. MAX_SIZE-1));
  requires \valid(l3) && \separated(l3, list);
  requires \separated(l3, array + (0 .. MAX_SIZE-1));
  
  requires \separated(l1, l2, l3);

  ensures separated_list(list, array, 0, 2);
  ensures cells_separation(array, 0, 2);
  ensures linked_n(*list, array, 0, 2, NULL);
  ensures array[0] == l1;
  ensures array[1] == l3;
*/
void push_add_add_remove(list_t list, struct list *l1, struct list* l2, struct list *l3)
               /*@ ghost(struct list** array) */
{
  list_init(list) /*@ ghost(array) */;

  //@ ghost int pos_l1 = array_find(l1, array, 0, 0);
  //@ assert pos_l1 == 0 ;

  list_push(list, l1) /*@ ghost(array, 0, 0, pos_l1) */;

  //@ ghost int pos_l2 = array_find(l2, array, 0, 1);
  //@ assert pos_l2 == 1 ;

  list_add(list, l2) /*@ ghost(array, 0, 1, pos_l2) */;

  //@ ghost int pos_l3 = array_find(l3, array, 0, 2);
  //@ assert pos_l3 == 2 ;

  list_add(list, l3) /*@ ghost(array, 0, 2, pos_l3) */;

  //@ ghost pos_l2 = array_find(l2, array, 0, 3);
  //@ assert pos_l2 == 1 ;

  list_remove(list, l2) /*@ ghost(array, 0, 3, pos_l2) */;
}
```

Note that here, we use the function `array_find` that finds the position of an element in the list (represented by the array). Knowing (at least abstractly) this value is necessary to determine how the list is changed when we remove or add an element (since adding an element first tries to remove it).

## Results of the verification

### Proofs

In this work, the `list_insert` function has not been verified, however it allowed to identify a bug (as we detail later). In total, for about 176 lines of C code in the module (excluding macros), we wrote 46 lines for ghost functions, and about 1400 lines of annotations, including about 500 lines for contracts and 240 lines for logic definitions and lemmas. For this annotated version of the module, the verification using Frama-C/WP generates
798 goals.  This number includes 108 goals for the verification of absence of runtime errors that are often responsible for security vulnerabilities and have also been carefully checked by Frama-C/WP. It also includes 24 auxiliary lemmas (that is, in total only about 3.3\% of properties). The 24 lemmas are proved using Coq v.8.6.1. Out of the 774 remaining goals, almost all are automatically discharged by SMT solvers, except for 4 goals that are proved interactively. In this work, we used Frama-C v.16 Sulfur and the solvers Alt-Ergo v.1.30 (with direct translation from WP and via Why3), as well as Z3 v.4.5 and CVC3 v.2.4.1 (via Why3).

Note that we also adapted these proofs to Frama-C v.18 Argon, in this new version, we only need Coq 8.7.2, Alt-Ergo v.2.20, and CVC4 1.6.

### Bug in `list_insert`

We found a (now fixed) bug in the `list_insert` function. Basically, it was due to inconsistency in the behavior of the function. While inserting at the beginning of the list calls the `list_push` function (thus removing the element before inserting it), the behavior "insert after specified cell" does not removes the element before insertion. 

The details can be found through this link: [Issue 254](https://github.com/contiki-ng/contiki-ng/issues/254).

### Modification to the source code

We slightly modified some functions for the purpose of verification. The source code verified for the functions:

- `list_remove`
- `list_add`

is the following:

```c
void
list_remove( list_t list, void *item)
{
  if( *list == ((void*) 0) ){
    return ;
  }
  if( *list == item ){
    *list = (*list)->next ;
    return ;
  }

  struct list *r = *list ;
  while(r->next != item && r->next != ((void*) 0)){
    r = r -> next ;
  }
  if( r->next == item ){
    r->next = r->next->next ;
  }
}

void
list_add( list_t list, void *item)
{
  struct list *l;
  list_remove(list, item);

  ((struct list *)item)->next = NULL;

  if(*list == NULL) {
    *list = item ;
  } else {
    l = list_tail(list);
    l->next = item ;
  }
}
```

A first analysis of the generated assembly code indicates that for the `list_remove` function, the code is longer for x86 but shorter for ARM. The `list_add` function is longer and requires one more jump. We did not make performance benchmarks on these functions.

## Executable specification

While it is possible to formally verify client code thanks to this specification, it can be hard to achieve for non-experts, or simply not necessary for a particular use-case. Therefore, it is interesting to have the possibility to verify that the API is used correctly at runtime.

The E-ACSL plugin of Frama-C allows to transform annotation written in the executable subset of ACSL into C code. For example an assertion:

```c
//@ assert b-1 != 0 ;
int v = 100/(b-1);
```

could be transformed into:

```c
__e_acsl_assert(b-1 != 0, "assert b-1 != 0") ;
int v = 100/(b-1);
```

However, since this instruction could also contain possible runtime-errors, E-ACSL goes further by adding the corresponding checks. Here, for example we would have:


```c
__e_acsl_assert(b > INT_MIN, "assert RTE: b > INT_MIN");
__e_acsl_assert(b-1 != 0, "assert b-1 != 0") ;
int v = 100/(b-1);
```

Of course, E-ACSL supports more advanced constructions (see details [here](https://frama-c.com/eacsl.html)). But not all the construction we use in the specification of the list module. So we slightly modified it and proposed an idea of extension to the E-ACSL plugin to enable the possibility to validate the use of the list API at runtime.

In substance, we build recursive logic functions that are (proved) equivalent to the inductive and axiomatic definitions (which are not supported by E-ACSL) used in the formalization of the lists. While E-ACSL supports the generation of the C code of logic functions, it still does not support their call (that will appear in the future). The proof of concept we made requires the user to manually add these calls in the instrumented source code.

# Formalization using ACSL logic lists

The verification we performed with ghost arrays allowed us to verify the module. However, one can prefer a more
abstract specification. This is the purpose of logic lists in ACSL, that provides basically the same features as
list data-types in functional languages. The ACSL list type is of the form `\list < type >` , it is parameterized 
by `type` , the type of a list element. It has two usual constructors: `\Nil` (also written `[| |]` ), the empty list,
and `\Cons(type, \list < type > )` , that builds a new list `\Cons(e, l)` from a given list `l` and an element `e` 
added at the beginning. Instead of `\Cons(item,\Nil)` , a singleton list can be written `[|item|]` . It also provides 
some other features, for example concatenation (denoted by `l1 ^ l2` ), length, nth element, etc. In our case, we
use logic lists of type `\list < struct list* >` , that will contain the addresses of elements of the linked list.

So basically, for the examples we presented in the previous section, the representation would be:

```
   Logic view: [| &l1 , &l2 , &l3, &l4 |] ^ (logic view starting at l4->next)

root -----> l1 -----> l2 -----> l3 -----> l4 -----> ...
```

If we remove l2 from the list, the new list is:

```
   Logic view: [| &l1 , &l3, &l4 |] ^ (logic view starting at l4->next)

root -----> l1 -----> l3 -----> l4 -----> ...
```

Of course, this view can be built through a logic function. In this case study, we rely on two different axiomatic
definitions to relate the C list and the logic list.

```
/*@ // Helpers:
  predicate in_list{L}(struct list* e, \list<struct list*> l) =
    \exists integer n; 0 <= n < \length(l) && \nth(l, n) == e;

  predicate separated_from_list{L}(struct list* e, \list<struct list*> l) =
    \forall integer n; 0 <= n < \length(l) ==> \separated(\nth(l, n), e);
*/

/*@
  inductive linked_ll{L}(struct list *bl, struct list *el, \list<struct list*> ll) {
  case linked_ll_nil{L}:
    \forall struct list *el; linked_ll{L}(el, el, \Nil);
  case linked_ll_cons{L}:
    \forall struct list *bl, *el, \list<struct list*> tail;
      \separated(bl, el) ==> \valid(bl) ==>
      linked_ll{L}(bl->next, el, tail) ==> separated_from_list(bl, tail) ==>
        linked_ll{L}(bl, el, \Cons(bl, tail));
  }

  axiomatic to_logic_list {
    logic \list<struct list*> to_ll{L}(struct list* bl, struct list* el) 
      reads { e->next | struct list* e; \valid(e) && in_list(e, to_ll(bl, el)) };
    
    axiom to_ll_nil{L}: 
      \forall struct list *el; to_ll{L}(el, el) == \Nil;
      
    axiom to_ll_cons{L}: 
      \forall struct list *bl, *el; 
      \separated(bl, el) ==> \valid(bl) ==> 
      \let tail = to_ll{L}(bl->next, el);
      separated_from_list(bl, tail) ==>
        to_ll{L}(bl, el) == (\Cons(bl, tail));
  }
*/
```

This version basically states the same kind of relation that what we stated in the ghost array version. Except that 
this time, the inductive predicate is there to state that a relation exists between the C list and the logic list, 
while the axiomatic block provides (and defines) a function that builds the logic list that represents a given C 
linked list. We first define two predicates: `in_list` that expresses that some element is in a logic list, 
`separated_from_list` that states that an element is separated (in memory) from all the element of a logic list.

Let us describe the logic function `to_ll` (`to_logic_list`), the inductive predicate `linked_ll` is essentially defined in a similar way. The function recieve two parameters: the beginning and the (excluded) end of a list segment. We define that the value returned by this function depends on the values of the `next` field of the `\valid` elements of the list segment through the `reads` clause. This is used by WP to determine when the computed value of a list must be invalidated. The expression that follows `reads` must be read: "the set of elements `e->next` such that the element `e` is valid and is in the list". Then, we have two axioms. Either the list is empty (the first element and the last element of the list are the same), and the list is empty. Or, they are separated in memory, and the first element is
`\valid`, and in this case, we build the tail of the list (by recursively calling `to_ll` on the element that follows
`bl`, we check that `bl` is not in this list (else, that would mean that the list is circular which is not allowed), and if it the case, we conclude that the segment is obtained by adding `bl` before `tail`.

Again, to ease the verification, we define some lemmas that are verified with the Coq proof assistant. It ensures that SMT solvers do not have to reason by induction. We will not detail it, it can be found in the corresponding conference paper.

## Example of specification

Let us illustrate again with the simplified contract of `list_pop`:

```c
/*@ 
  requires ValidHandler: \valid(list);
  requires Linked:       linked_ll(*list, NULL, to_logic_list(*list, NULL));
  
  ensures Linked:        linked_ll(*list, NULL, to_logic_list(*list, NULL));
  ensures RemovedHead:   ptr_separated_from_list(\old(*list), to_logic_list(*list, NULL));
  
  ensures \result == \old(*list) ;
  
  behavior empty:
    assumes *list  == NULL ;
    ensures \result == NULL ;
    assigns \nothing ;
    
  behavior not_empty:
    assumes *list != NULL ;
    ensures *list == \old((*list)->next) ;
    ensures to_logic_list{Pre}(\at(*list, Pre), NULL) == ([| \at(*list, Pre) |] ^ to_logic_list(*list, NULL));
    assigns *list ;
            
  complete behaviors;
  disjoint behaviors;
*/
void* list_pop(list_t list)
{
  struct list * l = *list ;
  if(*list != NULL){
    //@ ghost struct list* next = (*list)->next ;    
    *list = (*list)->next ;
    //@ assert unchanged{Pre, Here}(to_logic_list{Pre}(next, NULL));
  }
  return l ;
}
```

We will not detail everything again, let us just point out the main differences with the array specification. First, the invariant that states that the list must remain linked to its representation is simpler since we build the new list thanks to the logic function. Moreover, it does not requires us to consider the size of the list. We do not have
to state the separation again since it is already specified in the logic definitions as they are necessary to ensure
that they are well defined. Finally, let us consider the behavior that ensures we have removed the head. It is more
conveniently expressed: the old list is equal to the head of the old list, followed by the new list.

An important aspect that we have hidden for the sake of simplicity in the presentation of both the formalization is the fact that the version with array requires us to express a lot of separation properties. Most of them are not needed with the logic version.

## Example of verified client code

Let us again illustrate a specified user code:

```cpp
/*@
  requires \valid(list);
  requires \separated(l1, l2, l3, list);
  requires \valid(l1) && \valid(l2) && \valid(l3) ;

  ensures to_logic_list(*list, NULL) == [| l1 , l3 |] ;
  ensures linked_ll(*list, NULL, to_logic_list(*list, NULL)) ;
  
  assigns *list, l1->next, l2->next, l3->next ;
*/
void push_add_remove_add(list_t list, struct list *l1, struct list* l2, struct list *l3)
{
  list_init(list);
  list_push(list, l1);
  list_add(list, l2);
  //@  assert to_logic_list(*list, NULL) == [| l1, l2 |] ;
  list_remove(list, l2);
  //@  assert to_logic_list(*list, NULL) == [| l1 |] ;
  list_add(list, l3);
}
```

We can notice that the value of the list after the function is more conveniently expressed. However, we also noticed that for some particular examples, depending on the order in which we call the function, the verification can be harder. It could be interesting to understand exactly why.

## Results of the verification

### Proofs

In this work, all functions have been verified. We also found an optimization to the fix that has been proposed for `list_insert` (as we detail later). In total, for about 176 lines of C code in the module (excluding macros), we wrote about 1700 lines of annotations (1000 without `list_insert`), including about 510 lines for contracts (290 without `list_insert`) and 270 lines for logic definitions and lemmas (250 without `list_insert`). The `list_insert` function was the function that was the most difficult to verify. For this annotated version of the module, the verification using Frama-C/WP generates 757 goals.  This number includes 68 goals for the verification of absence of runtime errors that are often responsible for security vulnerabilities and have also been carefully checked by Frama-C/WP. It also includes 33 auxiliary lemmas (that is, in total only about 4.4\% of properties). The 33 lemmas are proved using Coq v.8.7.2. All other goals are verified automatically except for two goals in the `list_insert` function that we verified with Coq. In this work, we used Frama-C v.18 Argon and the solvers Alt-Ergo v.2.20 and CVC4 v.1.6 (via Why3).
Note that we also adapted the proof of using the array formalization for these versions of the tools.

We noticed that this formalization allows a better proof automation in the sense that we need less guiding annotations and each property is proved faster than with the array formalization. Mostly because the context of the proof is smaller, since we need less separation properties.

### Optimization in `list_insert`

Specifying the function `list_insert`, we noticed that one particular case that should have been painless to verify was in fact quite hard: the case when we insert an element at the same position it previously was. An indeed, in this case we remove the element and insert it again at the same place (which is not really efficient), that means that we have two mutations at the same memory location which makes the verification harder.

We modified and proved the `list_insert` function. The corresponding code is the following:

```c
void list_insert(list_t pLst, struct list *prev, struct list *new){
  if(prev == NULL) {
    list_push(pLst, new);
  } else {
    if(prev->next != new){
      list_remove(pLst, new);
      new->next = prev->next;
      prev->next = new;
    }
  }
}
```

# With a more systematic use of auto-active verification

As interactive proof is a time consuming task, we want to get rid of it. A way to do that is to use what
is called “auto-active proof”. In fact, auto-active proof is already the method that is classically used
to prove programs with Frama-C and WP, as it consists in providing additional annotations (and note
only function contracts) to guide the verifier. However, most of the time, only assertions and loop
invariant are used in the case of Frama-C and WP. But, one can go further with auto-active proof by
using more ghost code in order to provide for example induction schemes to prove inductive
properties. A classic example used in other tools is to create what we call “lemma functions” that are
basically ghost functions that act as lemmas that we can call at the right place to ease the proof
process.

By using this method, we were able to perform the entire proof performed with the ghost arrays
without writing any Coq proof, thus maximizing the automation of the proof process. We also
succeeded in doing it for the Contiki MEMB module, previously verified in: 
[Frédéric Mangano, Simon Duquennoy and Nikolai Kosmatov. "A Memory Allocation Module of Contiki Formally Verified with Frama-C. A Case Study."](https://nikolai-kosmatov.eu/publications/mangano_dk_crisis_2016.pdf).

In this new version of the verification, Frama-C/WP generates 1631 goals. Which is more than the
double of the original verification. However, a hundred percent of these goals are discharged
automatically, and the time needed to replay these proofs is shorter than the original verification
as they are simpler for SMT solvers.

# Let us sum up

We entirely verified the linked-list module of Contiki and proved its correctness. We experimented three
different methods. The logic list version is currently the version that required the most reasonable proof
effort, and the one that allowed to prove the `list_insert` function, mostly because it generates less proof
obligations, and because these obligations are simpler (manipulating logic symbols that are easier to use
by SMT solvers). However, it requires to be familiar with both Frama-C and the Coq proof assistant. On the
opposite, while the original version of the proof with arrays was hard to achieve, the version with the
most intensive use of auto-active verification allows to get a proof without any knowledge of Coq, with a
high level of automation.