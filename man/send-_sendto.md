# 9.21. send(), sendto()

通过 socket 送出数据

## 函数原型

```c
#include <sys/types.h>
#include <sys/socket.h>

ssize_t send(int s, const void *buf, size_t len, int flags);
ssize_t sendto(int s, const void *buf, size_t len,
               int flags, const struct sockaddr *to,
               socklen_t tolen);
```

## 说明

这些函数会将数据送到 socket。一般来说，`send()` 用于 TCP `SOCK_STREAM` 已连接的 sockets，而 `sendto()` 用于 UDP `SOCK_DGRAM` 未连接的 datagram sockets。使用未连接的 sockets 时，每次送出数据包都必须指定它的目的地，这就是为什么 `sendto()` 的最后几个参数定义了数据包要去哪里。

对于 `send()` 与 `sendto()`，参数 `s` 是 socket，`buf` 是指向你想要送出的数据的指针，`len` 是你想要送出的字节数，而 `flags` 让你可以指定更多关于数据要如何送出的信息。如果你想要它是“一般的”数据，就将 `flags` 设置为零。这里是一些常用的标志，不过更多细节请查看你本地的 `send()` man 手册：

| 宏               | 说明                                                                                                                                       |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `MSG_OOB`       | 作为“带外”（out of band）数据送出。TCP 支持这个功能，它可以告诉接收系统，这个数据的优先级比一般数据高。接收者会收到 `SIGURG` 信号，然后就可以接收这个数据，而不用先接收队列中所有其余的一般数据。 |
| `MSG_DONTROUTE` | 不要通过路由器送出这个数据，只将它留在本地。                                                                                                                   |
| `MSG_DONTWAIT`  | 如果 `send()` 因为外送流量堵塞而会阻塞，就让它返回 `EAGAIN`。这就像是“只为这次 send 启用非阻塞”。更多细节请见[阻塞](../advanced_tech/blockingff08_zu_sai_ff09.md)一节。                                              |
| `MSG_NOSIGNAL`  | 如果你 `send()` 到一台已经不再 `recv()` 的远程主机，你通常会收到 `SIGPIPE` 信号。加上这个标志可以避免触发该信号。                                                               |

## 返回值

返回实际送出的字节数，错误时返回 `-1`（并设置相应的 `errno`）。要注意的是，实际送出的字节数可能会少于你要求它送出的数量！可以解决这件事的辅助函数，请见[处理不完整的 `send()`](../advanced_tech/bu_wan_zheng_chuan_song_de_hou_xu_chu_li.md) 一节。

此外，如果 socket 已被任一方关闭，调用 `send()` 的进程会收到 `SIGPIPE` 信号。（除非 `send()` 是用 `MSG_NOSIGNAL` 标志调用的。）

译注：如果是你自己先用 `close()` 关闭了这个 socket 描述符，再调用 `send()` 会得到 `EBADF` 错误，而不是 `SIGPIPE`；用 `shutdown()` 关闭送出方向之后再调用 `send()`，才会收到 `SIGPIPE`。

## 示例

```c
int spatula_count = 3490;
char *secret_message = "The Cheese is in The Toaster";

int stream_socket, dgram_socket;
struct sockaddr_in dest;
int temp;

// 首先是 TCP stream sockets：

// 假设 sockets 已经创建并连接
//stream_socket = socket(...
//connect(stream_socket, ...

// 转换为网络字节序
temp = htonl(spatula_count);
// 以一般方式送出数据：
send(stream_socket, &temp, sizeof temp, 0);

// 以带外方式送出秘密消息：
send(stream_socket, secret_message, strlen(secret_message)+1,
        MSG_OOB);

// 现在是 UDP datagram sockets：
//getaddrinfo(...
//dest = ... // 假设 "dest" 存放了目的地址
//dgram_socket = socket(...

// 以一般方式送出秘密消息：
sendto(dgram_socket, secret_message, strlen(secret_message)+1, 0,
       (struct sockaddr*)&dest, sizeof dest);
```

## 参考

[`recv()`](recv-_recvfrom.md)、[`recvfrom()`](recv-_recvfrom.md)
