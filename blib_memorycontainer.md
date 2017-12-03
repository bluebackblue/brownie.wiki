# memorycontainer
メモリーコンテナー
## 例

```c++
/** operator new
*/
void* operator new(size_t a_size)
{
    DEBUGLOG("%d\n",MemoryContainer::GetContainerIndex());
    return ::malloc(a_size);
}

/** operator delete
*/
void operator delete(void* a_pointer)
{
    ::free(a_pointer);
}
```

```c++
MemoryContainer t_memorycontainer(0x03);
sharedptr< s8 > t_pointer(new s8);
```
