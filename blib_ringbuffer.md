# ringbuffer
リングバッファ
## 例

```c++
s8 t_data;

RingBuffer< s8 , 16 , true > t_buffer;

t_data = 3;
t_buffer.CopyToBuffer(&t_data,1);
t_data = 4;
t_buffer.CopyToBuffer(&t_data,1);
t_data = 5;
t_buffer.CopyToBuffer(&t_data,1);

t_buffer.CopyFromBuffer(&t_data,1);
DEBUGLOG("%d\n",t_data);
t_buffer.CopyFromBuffer(&t_data,1);
DEBUGLOG("%d\n",t_data);
t_buffer.CopyFromBuffer(&t_data,1);
DEBUGLOG("%d\n",t_data);
```
