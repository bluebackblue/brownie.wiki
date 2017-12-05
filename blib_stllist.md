# stllist
ＳＴＬリスト
## 例

```c++
STLList<s8>::Type t_list;

t_list.push_back(1);
t_list.push_back(100);

STLList<s8>::iterator t_it_end = t_list.end();
for(STLList<s8>::iterator t_it = t_list.begin();t_it != t_it_end;++t_it){
    if((*t_it) == 100){
        DEBUGLOG("%d\n",(*t_it));
    }
}
```
