# threadtemplate
スレッドローカル
## 例

```c++
typedef unsigned char           u8;
typedef unsigned short int      u16;
typedef unsigned int            u32;
typedef unsigned long long int  u64;
typedef signed char             s8;
typedef signed short int        s16;
typedef signed int              s32;
typedef signed long long int    s64;

typedef float                   f32;
typedef double                  f64;

typedef wchar_t                 wchar;

typedef uintptr_t               AddressType;
```

```c++
//要素数。
COUNTOF

//未使用変数。
UNUSED

//仮想関数でないことの明示。
nonvirtual

//終端文字。
nullchar

//終端文字。
nullwchar

//ウィンドウズＡＰＩに使用するNULL。
WIN_NULL
```
