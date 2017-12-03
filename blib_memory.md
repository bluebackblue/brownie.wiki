# memory
メモリー
## 例

```c++
u8 t_data_a[16];
u8 t_data_b[16];

Memory::memset(t_data_a,0,sizeof(t_data_a));
Memory::memcpy(t_data_b,sizeof(t_data_b),t_data_a,sizeof(t_data_a));
s32 t_ret = Memory::memcmp(t_data_a,t_data_b,sizeof(t_data_a));
```

```c++
u8* t_pointer = &t_data_a[0];

t_pointer[0] = 1;
t_pointer[4] = 2;
t_pointer[8] = 3;
t_pointer[12] = 4;

s32 t_value_1 = Memory::Copy< s32 >(t_pointer);
s32 t_value_2 = Memory::Copy< s32 >(t_pointer);
s32 t_value_3 = Memory::Copy< s32 >(t_pointer);
s32 t_value_4 = Memory::Copy< s32 >(t_pointer);
```