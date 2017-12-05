# threadlocal
スレッドローカル
## 例

```c++
ThreadLocal& t_threadlocal_reference = GetThreadLocal(3);

s16* t_data;

if(t_threadlocal_reference.pointer == nullptr){
    t_threadlocal_reference.pointer = ::malloc(sizeof(s16));
    t_data = reinterpret_cast<s16*>(t_threadlocal_reference.pointer);
    *t_data = 0x0000;
}else{
    t_data = reinterpret_cast<s16*>(t_threadlocal_reference.pointer);
}
```
