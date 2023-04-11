_WARNING: CPU Istructionset bound to change, treat the instructions in the example like pseudo code_  
_Compiler instructions will likly not change_

# Basic Macros

- Macros are declared / stated with `#macro`
  > everything that follows `#macro` will be the macro / instruction that is the macro  
  > everything that follows `#macro` is a pattern for calling / using the macro see #Basic Macro Patterns
- Macros need to be closed of with `#endmacro`
- Everything betwen `#macro` and `#endmacro` will be the code that it is replaced with at compiletime

# Basic Macro Patterns
- A pattern consists of literal parts that are the same with every usage of the macro  
  and of dynamic parts (arguments) of diferent types
- Agument Types
  >  label  
  >  variable  
  >  address (literal memory adress)  
  >  number (literal value)  
  >  register  
- Everything that is not prefixed with `%` is a literal part of the pattern
- If a argument is prefixed with `%` it must be 1 of the types listet above
- The arguments can be referenced inside the macro by thair index, look at the example what i mean
```c++
// the literal part is "clear" folowed by the first (%1) argument of type "address"
#macro clear %address
// %1 references the value of the first argument %address
mov %1, 0
#endmacro
```
- this macro would be used like so `clear *0x1` and at compiletime replaced with `mov *0x1, 0`

# Examples
_Instruction will 100% change_
```c++
// imaginary instruction standing for "Jump equal smaler register intermidiat" (<=)
#macro jmpesri %label, %register, %register, %number
load %3, %4
sub %2, %3
jmpz %1
jmpp %1
#endmacro
```
