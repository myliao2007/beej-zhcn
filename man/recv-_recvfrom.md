# 9.18. recv(), recvfrom()

在 socket 上接收数据

## 函数原型

```c
#include <sys/types.h>
#include <sys/socket.h>

ssize_t recv(int s, void *buf, size_t len, int flags);
ssize_t recvfrom(int s, void *buf, size_t len, int flags,
                 struct sockaddr *from, socklen_t *fromlen);
```

## 说明

一旦你有了一个已经设置好并连接的 socket，你就可以使用 `recv()`（用于 TCP `SOCK_STREAM` sockets）与 `recvfrom()`（用于 UDP `SOCK_DGRAM` sockets），读取从远程那边进来的数据。

这两个函数都接受 socket 描述符 `s`、一个指向缓冲区 `buf` 的指针、缓冲区以字节为单位的大小 `len`，以及一组控制函数如何运作的 `flags`。

此外，`recvfrom()` 还接受一个 `struct sockaddr*` 类型的 `from`，它会告诉你数据来自哪里，并且会将 `struct sockaddr` 的大小填入 `fromlen`。（你也必须将 `fromlen` 初始化为 `from` 或 `struct sockaddr` 的大小。）

那么，你可以将哪些奇妙的标志传入这个函数呢？这里是其中一些，不过你应该查看你本地的 man 手册，以取得更多信息，以及你的系统实际上支持哪些。你可以将它们进行按位或，或者如果你想要一般的普通 `recv()`，就将 `flags` 设置为 `0`。

| 宏             | 说明                                                                                                                                                       |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `MSG_OOB`     | 接收带外数据（Out of Band data）。如果对方在 `send()` 时用 `MSG_OOB` 标志送数据给你，这就是取得它的方法。作为接收端，你会收到 `SIGURG` 信号，告诉你有紧急数据。在该信号的处理函数中，你可以用这个 `MSG_OOB` 标志调用 `recv()`。         |
| `MSG_PEEK`    | 如果你想要“假装”调用 `recv()`，你可以用这个标志来调用它。这会告诉你，当你“真的”调用 `recv()`（也就是*没有* `MSG_PEEK` 标志）时，缓冲区中有什么在等着你。它就像是下一次 `recv()` 调用的抢先预览。                                   |
| `MSG_WAITALL` | 告诉 `recv()`，在收到你在 `len` 参数中指定的所有数据之前不要返回。不过，在极端情况下它会忽略你的愿望，例如有信号中断了调用、发生了某个错误，或者远程那边关闭了连接等。别生它的气。                                                               |

当你调用 `recv()` 时，它会阻塞，直到有一些数据可以读取为止。如果你不想要阻塞，请将 socket 设置为非阻塞，或者在调用 `recv()` 或 `recvfrom()` 之前，先用 `select()` 或 `poll()` 检查是否有进来的数据。

## 返回值

返回实际接收到的字节数（可能会少于你在 `len` 参数中要求的数量），错误时则返回 `-1`（并设置相应的 `errno`）。

如果远程那边已经关闭了连接，`recv()` 会返回 `0`。这是判断远程那边是否已经关闭连接的正常方法。正常是好事，叛逆的家伙！

## 示例

```c
// stream sockets 与 recv()

struct addrinfo hints, *res;
int sockfd;
char buf[512];
int byte_count;

// 取得主机信息，创建 socket，并连接它
memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;  // 使用 IPv4 或 IPv6 都可以
hints.ai_socktype = SOCK_STREAM;
getaddrinfo("www.example.com", "3490", &hints, &res);
sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
connect(sockfd, res->ai_addr, res->ai_addrlen);

// 好的！既然已经连接了，我们可以接收一些数据！
byte_count = recv(sockfd, buf, sizeof buf, 0);
printf("recv()'d %d bytes of data in buf\n", byte_count);
```

```c
// datagram sockets 与 recvfrom()

struct addrinfo hints, *res;
int sockfd;
int byte_count;
socklen_t fromlen;
struct sockaddr_storage addr;
char buf[512];
char ipstr[INET6_ADDRSTRLEN];

// 取得主机信息，创建 socket，绑定到端口 4950
memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;  // 使用 IPv4 或 IPv6 都可以
hints.ai_socktype = SOCK_DGRAM;
hints.ai_flags = AI_PASSIVE;
getaddrinfo(NULL, "4950", &hints, &res);
sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
bind(sockfd, res->ai_addr, res->ai_addrlen);

// 不需要 accept()，只要 recvfrom()：

fromlen = sizeof addr;
byte_count = recvfrom(sockfd, buf, sizeof buf, 0, &addr, &fromlen);

printf("recv()'d %d bytes of data in buf\n", byte_count);
printf("from IP address %s\n",
    inet_ntop(addr.ss_family,
        addr.ss_family == AF_INET?
            ((struct sockaddr_in *)&addr)->sin_addr:
            ((struct sockaddr_in6 *)&addr)->sin6_addr,
        ipstr, sizeof ipstr);
```

## 参考

[`send()`](send-_sendto.md)、[`sendto()`](send-_sendto.md)、[`select()`](select.md)、[`poll()`](poll.md)、[阻塞（Blocking）](../advanced_tech/blockingff08_zu_sai_ff09.md)
