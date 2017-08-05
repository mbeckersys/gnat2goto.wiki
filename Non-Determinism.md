Currently, there are three ways to model non-determinism with the Ada frontend:
1. Uninitialized variable
2. Calling a function with prefix "nondet"
3. Calling a null procedure with inout/out parameters

In addition, the pragma `Assume` can be used to rule out some executions.

## Uninitialized Variable
Following the Ada RM, uninitialized variables can carry any value, including out-of-range values.
Therefore, the following check will fail:

```
declare
  A : Natural;
begin
  pragma Assert (A >= 0); -- fails
```
The type `Natural` is a signed integer with a range constraint. However, being uninitialized, it may carry negative values.

## Calling a function with prefix "nondet"
Similar to the C frontend, any function starting with "nondet" will be modeled as a source of non-determinism. The domain of the non-deterministic values is given by the return type of the function.
Note that in Ada, functions must have a body. However, the body is ignored for all functions with prefix "nondet".

Example:
```
procedure main is
   function nondet_nat return Natural is (0);
   n : Natural := nondet_nat;
begin
   pragma Assert (n >= 0); -- verified
end main;
```

## Other nondet Functions
Besides using the prefix `nondet`, a function can also be marked as returning a non-deterministic value as follows:
```
function foo return Natural is (0); 
pragma Annotate (GNAT2goto, Nondet);
```
Or 
```
function foo return Natural is (0) 
  with Annotate => (GNAT2goto, Nondet);
```

## Null Procedures with out Arguments
TODO

The goal is to set the values of arguments in mode `in out` or `out` to non-deterministic values.

## Pragma Assume
At any point, the `assume` pragma can be used to constrain the values that shall be considered by cbmc.

Example:
```
declare
  A : Natural;
begin
  pragma Assume (A >= 0);
  pragma Assert (A >= 0); -- verified
```