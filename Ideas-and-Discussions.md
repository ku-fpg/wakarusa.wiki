Example:

````
acc := 0;
while(i != 0) {
 acc := acc + i;
 i := i - 1;
}
````

In SSA format

````
BB0:
  acc0 := 0;
  GOTO BB1 (acc0,i);

BB1 (acc0,i):
  b0 := i != 0
  (b0) GOTO BB2 (acc0,i);
  (~b0) GOTO BB3(acc0);

BB2 (acc0,i0):
  acc1 := acc0 + i0;
  i1 := i0 - 1;
  GOTO BB1 (acc1,i1)  

BB3 (acc0):
  ...
````

