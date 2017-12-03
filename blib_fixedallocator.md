# fixedallocator
固定長アロケータ
## 例

```c++
FixedAllocator< 1024 , 32 > t_allocator;
void* t_pointer = t_allocator.Alloc();
t_allocator.Free(t_pointer);
```
