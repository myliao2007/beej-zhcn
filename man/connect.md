# 9.3. connect()

将 socket 连接到服务器

## 函数原型

```c
#include <sys/types.h>
#include <sys/socket.h>

int connect(int sockfd, const struct sockaddr *serv_addr,
            socklen_t addrlen);
```

## 说明

当你用 `socket()` 调用创建了一个 socket 描述符之后，你就可以使用名副其实的 `connect()` 系统调用，将该 socket `connect()` 到远程服务器。你需要做的，就是将 socket 描述符，以及你想要进一步认识的服务器的地址传给它。（喔，还有地址的长度，像这样的函数通常都要传入它。）

这项信息通常来自调用 `getaddrinfo()` 的结果，不过如果你想要，也可以自己填写 `struct sockaddr`。

如果你还没有在该 socket 描述符上调用 `bind()`，它会自动绑定到你的 IP 地址与一个随机的本地端口。如果你不是服务器，这通常没有问题，因为你其实不在乎本地的端口是什么；你只在乎远程的端口是什么，好将它放入 `serv_addr` 参数。如果你真的想要让客户端的 socket 位于特定的 IP 地址与端口，你*可以*调用 `bind()`，不过这种情况相当少见。

一旦 socket 完成 `connect()`，你就可以随心所欲地在上面 `send()` 与 `recv()` 数据。

特别说明：如果你将一个 `SOCK_DGRAM` UDP socket `connect()` 到远程主机，除了 `sendto()` 与 `recvfrom()` 之外，你也可以使用 `send()` 与 `recv()`。如果你想要的话。

## 返回值

成功时返回零，错误时返回 `-1`（并设置相应的 `errno`）。

## 示例

```c
// 连接到 www.example.com 端口 80（http）

struct addrinfo hints, *res;
int sockfd;

// 首先，用 getaddrinfo() 填好地址结构体：

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;  // 使用 IPv4 或 IPv6 都可以
hints.ai_socktype = SOCK_STREAM;

// 下一行的 "http" 也可以改成 "80"：
getaddrinfo("www.example.com", "http", &hints, &res);

// 创建一个 socket：

sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);

// 将它连接到我们传给 getaddrinfo() 的地址与端口：

connect(sockfd, res->ai_addr, res->ai_addrlen);
```

## 参考

[`socket()`](socket.md)、[`bind()`](bind.md)
