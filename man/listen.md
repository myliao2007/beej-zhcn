# 9.15. listen()

让 socket 监听进来的连接

## 函数原型

```c
#include <sys/socket.h>

int listen(int s, int backlog);
```

## 说明

你可以拿你的 socket 描述符（用 `socket()` 系统调用创建的），让它监听进来的连接。各位，这就是服务器与客户端的差别。

`backlog` 参数的意义可能会因你所用的系统而有所不同，不过大致上，它就是在内核开始拒绝新的连接之前，你可以有多少个等待中的连接。所以当新的连接进来时，你应该要快点 `accept()` 它们，这样 backlog 才不会满。试着将它设置为 10 左右，如果你的客户端在高负载下开始得到“Connection refused”（连接被拒绝），就将它调高一点。

在调用 `listen()` 之前，你的服务器应该先调用 `bind()`，将自己附加到特定的端口号。那个（在服务器的 IP 地址上的）端口号，就是客户端要连接的端口。

## 返回值

成功时返回零，错误时返回 `-1`（并设置相应的 `errno`）。

## 示例

```c
struct addrinfo hints, *res;
int sockfd;

// 首先，用 getaddrinfo() 填好地址结构体：

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;  // 使用 IPv4 或 IPv6 都可以
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_PASSIVE;     // 帮我填好我的 IP

getaddrinfo(NULL, "3490", &hints, &res);

// 创建一个 socket：

sockfd = socket(res->ai_family, res->ai_socktype,
    res->ai_protocol);

// 将它绑定到我们传给 getaddrinfo() 的端口：

bind(sockfd, res->ai_addr, res->ai_addrlen);

listen(sockfd, 10); // 将 sockfd 设置为服务器的 socket

// 然后在下面某处放一个 accept() 循环
```

## 参考

[`accept()`](accept.md)、[`bind()`](bind.md)、[`socket()`](socket.md)
