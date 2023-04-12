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
// the literal part is "clear" folowed by the first (%1) argument of type "register"
#macro clear %register
// %1 references the value of the first argument %address
load %1, 0
#endmacro
```
- this macro would be used like so `clear &r1` and at compiletime replaced with `load &r1, 0`

# Comments & Macros
- Lines with a `//` as comment will completly be ignored and will not be copyed to the output file
- If you want to also keep the comment as the macro is resolved use `#comment` and the comment will be copyed to the output file
- See # Compiler Basics Wiki page for output file

# Examples
```c++
#macro XOR %register, %register, %register, %register
CPY %0, %2
CPY %1, %3
NOT %2
NOT %3
AND %0, %3
AND %2, %1
OR %0, %2
#endmacro
```
