# Pointer
 Pointer is the variable, which stores the address of another variable, and it is defined with (*)asterisk sign
```bash
{
int b=0;
int *a=&b;
cout<<a<<endl;
cout<<*a<<endl;
return 0;
}
```
Arrays: It would allow the storage of data elements of the same type in one container and they are defined as,
C++ arrays can be declared as:
``` variableType arrayName [ ] = {variables to be stored in the array}; ``` or as: ``` variableType arrayName[array size] ```

Information about arrays can be found at:
[C++ Arrays](https://www.tutorialspoint.com/cplusplus/cpp_arrays.htm)
We can access the values in an array by identifying the specific index.
``` variableType arrayName[ index number ] ```
```bash
{
int c[]={1,2,3};
int d[5]={10,20,30,40,50};
int e[2][3]={6,5,4,3,2,1};
for(int i=c)
{
cout<<i<<endl;
}
return 0;
}


}
```
# Functions
call by value
call by reference : to return the variable out of the scope of function
call by reference for the array: three formats

