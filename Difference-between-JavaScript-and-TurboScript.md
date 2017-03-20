# Introduction
This page intended to understand what are the differences between JavaScript and TurboScript. Most of the JavaScript language features are available in TurboScript. For high performance programming TurboScript added more advanced features which are listed below.

## Pointer
A pointer is a variable which holds the memory address of another variable. We can have a pointer to any variable type.

### Syntax
`*AnyType`
```
let ptr:*uint8;
```
### Example
```typescript
//set memory region to zero
//let top = top_of_memory;
//let offset = start_address
let ptr = offset;
while (ptr < top) {
    *(ptr as *uint32) = 0;
    ptr = ptr + 4;
}
```
## Operator overloading
Customizes the JavaScript operators for operands of user-defined types. Overloaded operators are functions with special function names:

### Syntax
```c++
operator op
```
`op` - any of the following 38 operators:`+` `-` `*` `/` `%` `ˆ` `&` `|` `~` `!` `=` `<` `>` `+=` `-=` `*=` `/=` `%=` `ˆ=` `&=` `|=` `<<` `>>` `>>=` `<<=` `==` `!=` `<=` `>=` `&&` `||` `++` `--` `,` `->*` `->` `( )` `[ ]`

## Generic Parameters


