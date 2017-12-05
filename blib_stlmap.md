# stlmap
ＳＴＬマップ
## 例

```c++
STLBtMap<STLString,s8>::Type t_map;

t_map.insert(STLBtMap<STLString,s8>::value_type("a",0));
t_map.insert(STLBtMap<STLString,s8>::value_type("b",10));
t_map.insert(STLBtMap<STLString,s8>::value_type("c",100));

STLBtMap<STLString,s8>::iterator t_it_end = t_map.end();
for(STLBtMap<STLString,s8>::iterator t_it = t_map.begin();t_it != t_it_end;++t_it){
    DEBUGLOG("%s %d\n",t_it->first.c_str(),t_it->second);
}
```
