# path
パス
## 例

```c++
//パスの整形。
STLWString t_path_1 = Path::Dir(L"aaa\\bbb");
DEBUGLOG(L"%s\n",t_path_1.c_str());
	
//名前付きパスの整形。
STLWString t_path_2 = Path::Name(L"ccc\\ddd");
DEBUGLOG(L"%s\n",t_path_2.c_str());
	
//パスと名前付きパスの合成。
STLWString t_path_3 = Path::DirAndName(L"aaa\\bbb",L"ccc\\ddd");
DEBUGLOG(L"%s\n",t_path_3.c_str());
	
//パスの合成。
STLWString t_path_4= Path::DirAndDir(L"aaa\\bbb",L"ccc\\ddd");
DEBUGLOG(L"%s\n",t_path_4.c_str());
```
