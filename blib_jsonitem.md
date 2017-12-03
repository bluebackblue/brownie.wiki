# jsonitem
ＪＳＯＮアイテム
## 例

```c++
sharedptr< JsonItem > t_json(new JsonItem(reinterpret_cast<char*>("{\"name\"\:\"abc\",\"value\"\:123}")));

DEBUGLOG("name = %s\n",t_json->GetItem("name")->GetStringData()->c_str());
DEBUGLOG("value = %d\n",t_json->GetItem("value")->GetInteger());
```
