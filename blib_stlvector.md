# stlvector
ＳＴＬベクター
## 例

```c++
STLVector<s8>::Type t_vector;
	
t_vector.push_back(0);
t_vector.push_back(100);

STLVector<s8>::iterator t_it_end = t_vector.end();
for(STLVector<s8>::iterator t_it = t_vector.begin();t_it != t_it_end;++t_it){
    DEBUGLOG("%d\n",(*t_it));
}
```
