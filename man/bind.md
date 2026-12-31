# 9.2. bind()

将 socket 关联到一个 IP 地址与端口号

## 函数原型

```c
#include <sys/types.h>
#include <sys/socket.h>

int bind(int sockfd, struct sockaddr *my_addr, socklen_t addrlen);
```

## 说明

当远程机器想要连接到你的服务器程序时，它需要两项信息：IP 地址与端口号。`bind()` 调用就是让你做这件事的。

首先，你调用 `getaddrinfo()`，将目的地址与端口的信息填入 `struct sockaddr`。接着你调用 `socket()` 取得一个 socket 描述符，然后将该 socket 与地址传给 `bind()`，IP 地址与端口就会神奇地（用真正的魔法）绑定到该 socket！

如果你不知道你的 IP 地址，或者你知道机器上只有一个 IP 地址，或者你不在乎使用机器上的哪个 IP 地址，你可以直接在传给 `getaddrinfo()` 的 `hints` 参数中，设置 `AI_PASSIVE` 标志。它会在 `struct sockaddr` 的 IP 地址部分填入一个特殊的值，告诉 `bind()` 应该自动填入这台主机的 IP 地址。

什么什么？是什么特殊的值填入 `struct sockaddr` 的 IP 地址，让它自动填入目前主机的地址呢？我会告诉你，不过请记住，这只适用于你手动填写 `struct sockaddr` 的情况；如果不是，就依照上面所说的，使用 `getaddrinfo()` 的结果。在 IPv4 中，要将 `struct sockaddr_in` 结构体的 `sin_addr.s_addr` 字段设置为 `INADDR_ANY`。在 IPv6 中，要将全局变量 `in6addr_any` 赋值给 `struct sockaddr_in6` 结构体的 `sin6_addr` 字段。或者，如果你正在声明一个新的 `struct in6_addr`，你可以将它初始化为 `IN6ADDR_ANY_INIT`。

最后，`addrlen` 参数应该设置为 `sizeof my_addr`。

译注：这里的 `my_addr` 是指地址结构体本身（例如 `struct sockaddr_in`），不是函数原型中的那个指针。如果使用 `getaddrinfo()`，直接传入结果中的 `ai_addrlen` 就好。

## 返回值

成功时返回零，错误时返回 `-1`（并设置相应的 `errno`）。

## 示例

```c
// 使用 getaddrinfo() 的现代做法

struct addrinfo hints, *res;
int sockfd;

// 首先，用 getaddrinfo() 填好地址结构体：

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;  // 使用 IPv4 或 IPv6 都可以
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_PASSIVE;     // 帮我填好我的 IP

getaddrinfo(NULL, "3490", &hints, &res);

// 创建一个 socket：
// （你其实应该遍历 "res" 链表，并进行错误检查！）

sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);

// 将它绑定到我们传给 getaddrinfo() 的端口：

bind(sockfd, res->ai_addr, res->ai_addrlen);
```

```c
// 手动填写结构体的示例，IPv4

struct sockaddr_in myaddr;
int s;

myaddr.sin_family = AF_INET;
myaddr.sin_port = htons(3490);

// 你可以指定一个 IP 地址：
inet_pton(AF_INET, "63.161.169.137", &(myaddr.sin_addr));

// 或者你可以让它自动选择一个：
myaddr.sin_addr.s_addr = INADDR_ANY;

s = socket(PF_INET, SOCK_STREAM, 0);
bind(s, (struct sockaddr*)&myaddr, sizeof myaddr);
```

## 参考

[`getaddrinfo()`](getaddrinfo-_freeaddrinfo-_gaistrerror.md)、[`socket()`](socket.md)、[`struct sockaddr_in`](struct_sockaddr_and_pals.md)、[`struct in_addr`](struct_sockaddr_and_pals.md)
