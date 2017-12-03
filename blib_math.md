# math
算術
## 例

```c++
//円周率。
Math::PI;

//非数チェック。
Math::is_nan(f32 a_value);

//a_x/a_yの余剰。
Math::modf(f32 a_x,f32 a_y);

//xのy乗。
Math::powf(f32 a_x,f32 a_y);

//平方根。
Math::sqrtf(f32 a_value);

//絶対値。
Math::absf(f32 a_value);

//自然対数の底のa_value乗。
Math::expf(f32 a_value);

//サイン。
Math::sinf(f32 a_rad);

//コサイン。
Math::cosf(f32 a_rad);

//タンジェント。
Math::tanf(f32 a_rad);

//アークサイン。
Math::asinf(f32 a_value);

//アークコサイン。
Math::acosf(f32 a_value);

//アークタンジェント。
Math::atanf(f32 a_value);

//サイン（テーブル参照）。
Math::sinf_fast(f32 a_rad);

//コサイン（テーブル参照）。
Math::cosf_fast(f32 a_rad);

//タンジェント（テーブル参照）。
Math::tanf_fast(f32 a_rad);
```
