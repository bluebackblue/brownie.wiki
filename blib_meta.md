# meta
メタ
## 例

```c++
//削除子。
sharedptr< s8 > t_list(new s8[100],default_delete< s8[] >());
```

```c++
//is_convertible / enable_if
typedef enable_if< is_convertible< u8* , void* >::value >::type Type;
```
