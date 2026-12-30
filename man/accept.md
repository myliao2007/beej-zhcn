# 9.1. accept()

接受在监听的 socket 上进来的连接

## 函数原型

```c
#include <sys/types.h>
#include <sys/socket.h>

int accept(int s, struct sockaddr *addr, socklen_t *addrlen);
```

## 说明

当你费了一番功夫取得 `SOCK_STREAM` socket，并用 `listen()` 将它设置好以接受进来的连接之后，接着你就可以调用 `accept()`，真正取得一个新的 socket 描述符，用于后续与新连接的客户端通信。

你用来监听的旧 socket 仍然还在，当有更多连接进来时，会继续用于后续的 `accept()` 调用。

| 参数        | 说明                                                                                                                          |
| --------- | --------------------------------------------------------------------------------------------------------------------------- |
| `s`       | 正在 `listen()` 的 socket 描述符。                                                                                                 |
| `addr`    | 这里会填入连接到你的那个站点的地址。                                                                                                          |
| `addrlen` | 这里会填入 `addr` 参数中返回的结构体的 `sizeof()`。如果你假设取得的是 `struct sockaddr_in`，就可以放心地忽略它；而你知道一定是，因为那就是你传入 `addr` 的类型。 |

`accept()` 通常会阻塞，而你可以使用 `select()` 事先查看监听的 socket 描述符，看它是否“就绪可读”。如果是，就表示有新的连接正等着被 `accept()`！耶！或者，你可以使用 `fcntl()` 在监听的 socket 上设置 `O_NONBLOCK` 标志，这样它就永远不会阻塞，而是选择返回 `-1`，并将 `errno` 设置为 `EWOULDBLOCK`。

`accept()` 返回的 socket 描述符是如假包换的 socket 描述符，已经打开并连接到远程主机。当你用完之后，必须 `close()` 它。

## 返回值

`accept()` 会返回新连接的 socket 描述符，错误时则返回 `-1`，并适当地设置 `errno`。

## 示例

```c
struct sockaddr_storage their_addr;
socklen_t addr_size;
struct addrinfo hints, *res;
int sockfd, new_fd;

// 首先，用 getaddrinfo() 填好地址结构体：

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;  // 使用 IPv4 或 IPv6 都可以
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_PASSIVE;     // 帮我填好我的 IP

getaddrinfo(NULL, MYPORT, &hints, &res);

// 创建 socket，绑定它，然后在上面监听：

sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
bind(sockfd, res->ai_addr, res->ai_addrlen);
listen(sockfd, BACKLOG);

// 现在接受一个进来的连接：

addr_size = sizeof their_addr;
new_fd = accept(sockfd, (struct sockaddr *)&their_addr, &addr_size);

// 可以用 socket 描述符 new_fd 通信了！
```

## 参考

[`socket()`](socket.md)、[`getaddrinfo()`](getaddrinfo-_freeaddrinfo-_gaistrerror.md)、[`listen()`](listen.md)、[`struct sockaddr_in`](struct_sockaddr_and_pals.md)
