# stlallocator
ＳＴＬアロケータ
## 例

```c++
/** STLList
*/
template <typename T,typename STLALLOCATOR=STLAllocator<T>> class STLList
{
public:
    typedef std::list<T,STLALLOCATOR>                            Type;
    typedef typename std::list<T,STLALLOCATOR>::iterator         iterator;
    typedef typename std::list<T,STLALLOCATOR>::const_iterator   const_iterator;
};
```
