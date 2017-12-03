# asyncresult
スレッド間での値の共有
## 例

```c++
//宣言
AsyncResult< bool > value;
```

```c++
//スレッドＡ。

//作成。
value.Create(false);

//スレッドＢ起動。
//(略)。

//待ち。
while(!value.Get()){}
```

```c++
//スレッドＢ。

//設定。
value.Set(true);
```
