# simpleevent
単純なイベント
## 例

```c++
//宣言。
SimpleEvent s_event(false);
```

```c++
//シグナル。
s_event.Signal();
```

```c++
//待ち。
s_event.Wait();
```
