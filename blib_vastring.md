# vastring
可変引数文字列操作
## 例

```c++
u8 t_buffer[16];

STLString t_string = "abc";
t_string += VASTRING(t_buffer,sizeof(t_buffer),"%d",100);
DEBUGLOG(u8"%s\n",t_string.c_str());

STLWString t_string_w = L"xyz";
t_string_w += VASTRING(t_buffer,sizeof(t_buffer),L"%d",100);
DEBUGLOG(L"%s\n",t_string_w.c_str());
```
