# debugassert
デバッグログ
## 例

```c++
TAGLOG(L"tag",u8"log");
TAGLOG(L"tag",L"log");
DEBUGLOG(u8"%s%s\n",u8"LOG",u8"log");
DEBUGLOG(L"%s%s\n",L"LOG",L"log");
```
