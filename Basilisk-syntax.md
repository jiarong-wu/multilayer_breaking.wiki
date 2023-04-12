# Field allocation 
## General concepts
One can declare automatic variables with 
```
scalar a[];
```
(notice the brackets following `a[]`).
Or one can explicitly allocate and deallocate memory (similar to malloc) with 
```
scalar a = new scalar;
...
delete ({a});
```
A common use is to declare `a` as a global variable with
```
scalar a;
```
(notice here without the brackets), and then allocate the memory only when it is necessary inside functions such as
```
a = new scalar;
...
delete ({a});
```
Here `a` does not need to be declared again, but still needs to be allocated memory.

## A usage in the layered model
In the following example, we see how the field allocation machinery works in the layered model to define `nl` stacked 1D or 2D fields.
```
face vector hu, hf, ha;
...
event face_field (i++, last) {
  hu = new face vector[nl]; # nl is a global int variable defined earlier
  hf = new face vector[nl];
  ha = new face vector[nl];
  ...
}
event pressure (i++, last) {
  ...
  delete ((scalar *){ha});
}
event update_eta (i++, last)
{
  delete ((scalar *){hu, hf});
  ...
}
```
The memory for each of the three fields `hu`, `ha`, and `hf` are allocated and deallocated throughout the simulation as needed. One thing to remember is that since theses are not automatic variables, they do need to be all deleted before the simulation ends. (The `(scalar *)` thing is a type-casting command to cast the face vector pointers into scalar pointers that the `delete` function takes.)


