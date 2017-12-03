# autolock
オートロック
## 例

```c++
//宣言。
LockObject s_lockobject;
```
```c++
{
    //排他。
    AutoLock t_autolock(s_lockobject);
}
```