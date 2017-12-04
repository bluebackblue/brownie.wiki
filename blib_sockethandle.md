# sockethandle
ソケットハンドル
## 例

```c++
//インクルード。

#if defined(PLATFORM_VCWIN)

    #include <stdio.h>
    #include <winsock2.h>

    #undef SetPort

#endif
```

```c++
//初期化。

#if defined(PLATFORM_VCWIN)

    WSADATA t_wsadata;
    WSAStartup(MAKEWORD(2,0),&t_wsadata);

#endif
```

```c++
//通信。

sharedptr< SocketHandle > t_socket(new SocketHandle());
bool t_ret_open = t_socket->OpenTcp();
bool t_ret_connect = t_socket->ConnectTcp("github.com",80);
	
u8 t_buffer[1024] ={0};
t_socket->Send(t_buffer,sizeof(t_buffer)-1,0);
t_socket->Recv(t_buffer,sizeof(t_buffer)-1,0,false);
DEBUGLOG("%s",&t_buffer[0]);
```

