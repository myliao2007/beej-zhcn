# 9.23. socket()

分配一个 socket 描述符

## 函数原型

```c
#include <sys/types.h>
#include <sys/socket.h>

int socket(int domain, int type, int protocol);
```

## 说明

返回一个新的 socket 描述符，你可以用它来做 socket 之类的事情。在编写 socket 程序的庞大过程中，这通常是第一个调用，而你可以将结果用于后续的 `listen()`、`bind()`、`accept()` 或其它各种函数的调用。

在一般的用法中，你会从调用 `getaddrinfo()` 取得这些参数的值，如下面的示例所示。不过如果你真的想要，也可以手动填写它们。

| 参数         | 说明                                                                                                                                                                                                              |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `domain`   | `domain` 描述了你感兴趣的 socket 种类。相信我，它可以是各式各样的东西，不过因为这是一份 socket 教程，所以 IPv4 会是 `PF_INET`，IPv6 会是 `PF_INET6`。                                                                                                          |
| `type`     | 同样地，`type` 参数可以是很多东西，不过你大概会将它设置为 `SOCK_STREAM`，用于可靠的 TCP sockets（`send()`、`recv()`），或者 `SOCK_DGRAM`，用于不可靠但快速的 UDP sockets（`sendto()`、`recvfrom()`）。（另一个有趣的 socket 类型是 `SOCK_RAW`，可以用来手动打造数据包。它相当酷。）      |
| `protocol` | 最后，`protocol` 参数说明了要在特定的 socket 类型上使用哪个协议。就像我已经说过的，例如 `SOCK_STREAM` 使用 TCP。幸运的是，在使用 `SOCK_STREAM` 或 `SOCK_DGRAM` 时，你只要将协议设置为 0，它就会自动使用适当的协议。否则，你可以使用 `getprotobyname()` 来查询适当的协议编号。 |

## 返回值

用于后续调用的新 socket 描述符，错误时则返回 `-1`（并设置相应的 `errno`）。

## 示例

```c
struct addrinfo hints, *res;
int sockfd;

// 首先，用 getaddrinfo() 填好地址结构体：

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;     // AF_INET、AF_INET6 或 AF_UNSPEC
hints.ai_socktype = SOCK_STREAM; // SOCK_STREAM 或 SOCK_DGRAM

getaddrinfo("www.example.com", "3490", &hints, &res);

// 使用从 getaddrinfo() 取得的信息创建 socket：
sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
```

## 参考

[`accept()`](accept.md)、[`bind()`](bind.md)、[`getaddrinfo()`](getaddrinfo-_freeaddrinfo-_gaistrerror.md)、[`listen()`](listen.md)
