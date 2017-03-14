## malloc
Allocate memory block. Allocates a block of size bytes of memory, returning a pointer to the beginning of the block.
```typescript
function malloc(size: int32): *uint8
```
## free
The `free()` function frees the memory space pointed to by ptr, which must have been returned by a previous call to `malloc()`
```typescript
function free(ptr:*uint8):void
```