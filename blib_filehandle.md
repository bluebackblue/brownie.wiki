# filehandle
ファイルハンドル
## 例

```c++
FileHandle t_filehandle;
t_filehandle.WriteOpen(L"output.txt");
const char t_data[] = "abcd";
t_filehandle.Write(reinterpret_cast< const u8* >(&t_data[0]),sizeof(t_data)-1,0);
t_filehandle.Close();
```
