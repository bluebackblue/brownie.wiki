# stringtool
文字ツール
## 例

```c++
//CharからWCharへ変換。
STLWString t_string_w;
CharToWchar("abc",t_string_w);
DEBUGLOG(L"%s\n",t_string_w.c_str());

//WcharからCharへ変換。
STLString t_string;
WcharToChar(L"xyz",t_string);
DEBUGLOG("%s\n",t_string.c_str());
```
