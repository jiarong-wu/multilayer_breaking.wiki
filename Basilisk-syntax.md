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

# Events and their inheritance
Multiple events can share the same name. This is used to implement the inheritance of existing events and allows one to modify and extend the functionality of existing solvers. When two (or more) events have the same name, the order of execution of this group is modified. The following rules are applied:

* all events in the group are executed “together”,
* the first event in the group (in order of appearance in the source files), sets the point where the group is executed,
* within a group, the order of execution is the inverse of the order of appearance in the source files.

For events with different names, they execute in the order of the first time of their appearance, but there also exists the `last` keyword that ensures that the events with `last` are at the end of the execution queue.

A trace of the order of execution of events can be obtained using the compilation option:
`qcc -events ...`
