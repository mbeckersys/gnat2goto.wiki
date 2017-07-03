When a subprogram is invoked, we assume that the arguments are in range of the types of the formal parameters. If the caller is known, gnat2goto will insert according checks in the caller, and 
propagate the values of the arguments to the callee's parameters.

Example:
```
procedure main is
   G : Integer;
   procedure foo (N : Natural) is  
   begin
      pragma Assert (N >= 0); -- verified
      G := N / 2;
   end foo;
begin
   foo (12);
end main;
```

However, if the call context is not given (e.g., `foo` is chosen as entry function) then we need to 
provide appropriate ranges for the parameters, since otherwise cbmc would model `N` as uninitialized variable, which can also carry out-of-range values (see [[Non-Determinism]]).

Therefore, gnat2goto inserts `assume` statements for all formal parameters, according to their ranges.
The goto program will look like this:
```
main__foo /* main__foo */
        // 8 file main.adb line 3 column 19
        ASSUME main__foo__n >= 0 && main__foo__n <= 2147483647
        // 9 
        ASSERT main__foo__n >= 0
        // 10 file main.adb line 6 column 9
        main__g = main__foo__n / 2;
        // 11 no location
        END_FUNCTION
```
If `foo` is used as entry function (e.g., cbmc --function foo main.json_symtab), the function will only be analyzed for inputs that lie within the ranges of the parameters.