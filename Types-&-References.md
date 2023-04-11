# Types & References
- the compiler supports some type formats to make the code more readable
- the types are:
> Address  
> Number (Literal)  
> Variable  
> Lable  
> Register  

- The types are declared and/ or used as follows:
> Address  
```c++
// Usage as Argument (Hex)
*0x0
// Range (Hex)
*0x0 - *0xFF

// Usage as Argument (Dec)
*0
// Range (Dec)
*0 - *255
```
> Number
```c++
// Usage as Argument (Hex)
0x0
// Range (Hex)
0x0 - 0xFF

// Usage as Argument (Dec)
0
// Range (Dec)
0 - 255
```
**Range limitations dont apply for compiler side numbers like line numbers**
> Variable
```c++
// Declatation (See Wiki on Memorylayout)
// This is only a example declatation all posible ones are explainees in Wiki on Memorylayout
#memorylayout static incremental
Iteration
SomeNumber
#endmemorylayout

// Usage as Argument
*Iteration
*SomeNumber
```
> Lable
```c++
// Declatation (Unique name required)
MyLable:

// Usage as Argument
~MyLable
```
**Lablees can not contain with any special compiler char `# ~ : & *`, also lables should not start with a number but can**
> Register
```c++
// Usage as Argument
&r0

// Range
&r0 - &r8 // (the max value will change)
```