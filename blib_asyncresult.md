# asyncresult
スレッド間での値の共有
## 例

```c++
//宣言
AsyncResult< bool > s_value;
```

```c++
//スレッドＡ。

//作成。
s_value.Create(false);

//スレッドＢ起動。
//(略)。

//待ち。
while(!s_value.Get()){}
```

```c++
//スレッドＢ。

//設定。
s_value.Set(true);
```
