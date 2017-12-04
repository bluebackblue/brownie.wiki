# random
乱数
## 例

```c++
//非決定論的乱数。
u32 t_seed = GetRandFromDevice();

NBlib::RandomTemplate< > t_rand;
t_rand.SetSeed(static_cast<u32>(t_seed));
u32 t_rand_value = t_rand.Get();
```
