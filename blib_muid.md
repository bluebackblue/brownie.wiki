# muid
プロセス空間内でユニークなＩＤ
## 例

```c++
Muid t_muid_a(true);
Muid t_muid_b = t_muid_a;
Muid::UniqueNameType t_untype_a = t_muid_a.GetName();
Muid::UniqueNameType t_untype_b = t_muid_b.GetName();

DEBUGLOG("0x%x 0x%x\n",t_untype_a,t_untype_b);

t_muid_b.Delete();
t_muid_b.Create();
t_untype_b = t_muid_b.GetName();

DEBUGLOG("0x%x 0x%x\n",t_untype_a,t_untype_b);
```
