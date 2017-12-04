# performancecounter
パフォーマンスカウンター
## 例

```c++
u64 t_pcounter_1 = PerformanceCounter::GetPerformanceCounter();
ThreadSleep(1000);
u64 t_pcounter_2 = PerformanceCounter::GetPerformanceCounter();

f32 t_pcounter_micro_sec = (t_pcounter_2 - t_pcounter_1) / PerformanceCounter::GetPerformanceMicroSecCounter();
f32 t_pcounter_sec = (t_pcounter_2 - t_pcounter_1) / PerformanceCounter::GetPerformanceSecCounter();

DEBUGLOG("%f %f\n",t_pcounter_micro_sec,t_pcounter_sec);
```
