# simpleevent
単純なイベント
## 例

```c++
//宣言。
SimpleEvent s_event(false);
```

```c++
//スレッドＡ。

//シグナル。
s_event.Signal();
```

```c++
//スレッドＢ。

//待ち。
s_event.Wait();
```
