# directoryhandle
ディレクトリハンドル
## 例

```c++
DirectoryHandle t_directoryhandle;

t_directoryhandle.Open(L"./");
s32 ii_max = t_directoryhandle.GetSize();

for(s32 ii=0;ii<ii_max;ii++){
    DirectoryHandle::DirectoryItem& t_item = t_directoryhandle.GetItem(ii);
    if(t_item.is_directory == true){
        //ディレクトリ。
        DEBUGLOG(L"%s\n",t_item.name.c_str());
    }else{
        //ファイル。
        DEBUGLOG(L"%s\n",t_item.name.c_str());
    }
}
```
