# sharedptr
shareptr / weakptr
## 例

```c++
sharedptr< s8 > t_shared_pointer_1(new s8[16],default_delete< s8[] >());
weakptr< s8 > t_weak_pointer = t_shared_pointer_1;
sharedptr< s8 > t_shared_pointer_2 = t_weak_pointer.lock();
```
