# listen()

告诉 socket 要监听（listen）请求的连接

## 函数原型

```c
#include <sys/socket.h>

int listen(int s, int backlog);
```

## 说明

你可以用你的 socket descriptor（利用 socket() system call 建立的），并将它提供给 listen() 用来听取请求的连接。各位，这就是 server 与 clients 的差异。

参数 backlog 代表在 kernel 开始拒绝新连接以前，你可以有多少的连接在等待。所以当新的连接进入时，你应该尽快的用 accept() 来处理，让 backlog 不会满出来。试著将它设置成 10 之类，然后在高负载时，若你的 clients 开始出现“拒绝连接”时要试著将值提高。

在调用 listen() 以前，你的 server 应该要先调用 bind()，将 socket 绑定到一个 port number，这个 port number 跟 server 的 IP address 是用来让 clients 连接的。

## 返回值

成功时返回零，或者错误时返回 -1（并设置对应的 errno）。

## 示例

```c
struct addrinfo hints, *res;
int sockfd;

// 首先，使用 getaddrinfo() 载入地址结构：

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;  // 使用 IPv4 或 IPv6，两者皆可
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_PASSIVE;     // 帮我填上我的 IP

getaddrinfo(NULL, "3490", &hints, &res);

// 建立 socket：

sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);

// 将它绑定到我们于 getaddrinfo() 中传递的 port：

bind(sockfd, res->ai_addr, res->ai_addrlen);

listen(sockfd, 10); // 将 s 设置为 server（监听的）的 socket

// 接著这里会有个循环用来调用 accept() 接受连接
```

## 参考

accept(), bind(), socket()
