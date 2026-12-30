# send(), sendto()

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

这些函数通过 socket 传送数据，一般而言，send() 用在需连接的 TCP SOCK\_STREAM socket，而 sendto() 用在免连接的 UDP SOCK\_DGRAM socket。对于免连接 sockets，你每次都必须指定数据包的目的，而这就是为什么 sendto() 的最后一个参数需要定义数据包的目的。

在 send() 与 sendto() 中，s 参数是 socket、buf 是指向要传送数据的指针、len 是你想要传送的数据量、而 flags 让你可以指定更多信息，决定要如何传送数据。如果你只是想要送一般的数据，可以将 flags 设置为零。这里有些常用的 flags，细节可以参考你电脑上的 send() man 使用手册。

* MSG\_OOB    以 "out of band" 送出，TCP 支持这项功能，而这个方法可以用来告诉接收端，有高优先权的数据需要接收。接收端会收到 SIGURG 信号，并且可以先从队列中接收这笔数据。
* MSG\_DONTROUTE    不要通过 router 送出这笔数据，只将它留在区域网络内部。
* MSG\_DONTWAIT    若 send() 会因为外部流量堵塞而导致 block，让它直接返回 EAGAIN。这类似“只针对这次的 send() 启用 non-blocking”，细节请参考 7.1 blocking 章节。
* MSG\_NOSIGNAL    若你 send() 的远程主机不再接收数据了，一般你会收到 SIGPIPE 信号，新增这个 flag 可以避免触发这个信号。

## 返回值

返回实际送出的数据数量，错误时返回 -1（并设置相对应的 errno）。注意，实际上送出的数据量有可能会少于你要求传送的数量！请参考 7.3 不完整传送的后续处理 章节。

还有，若对方的 socket 已经关闭，则 process 调用 send() 会产生 SIGPIPE 信号（除非在调用 send() 时有搭配 MSG\_NOSIGNAL flag，才不会收到）。

## 示例

```c
int spatula_count = 3490;
char *secret_message = "The Cheese is in The Toaster";

int stream_socket, dgram_socket;
struct sockaddr_in dest;
int temp;

// 先以 TCP stream sockets：

// 假设已建立 sockets 并连接
// stream_socket = socket(...
// connect(stream_socket, ...

// 转换为 network byte order
temp = htonl(spatula_count);
// 一般方式传送数据：
send(stream_socket, &temp, sizeof temp, 0);

// 频外方式传送秘密消息
send(stream_socket, secret_message, strlen(secret_message)+1, MSG_OOB);

// 现在用 UDP datagram sockets：
//getaddrinfo(...
//dest = ...  // 假设 "dest" 承载目的端的地址
//dgram_socket = socket(...

// 以一般方式传送秘密消息：
sendto(dgram_socket, secret_message, strlen(secret_message)+1, 0, 
       (struct sockaddr*)&dest, sizeof dest);
```

## 参考

recv(), recvfrom()
