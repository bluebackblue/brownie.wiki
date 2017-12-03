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
