# 5.6. accept()——“谢谢你呼叫端口 3490”

准备好，`accept()` 调用有点奇怪！事情会是这样的：很远很远的某个人，会试着用 `connect()` 连接到你的机器上，你正在 `listen()` 的端口。他们的连接会排队等待被 `accept()`。你调用 `accept()`，告诉它要取得等待中的连接。它会返回一个*全新的 socket 文件描述符*给你，专门用于这个连接！没错，你突然用一个的价格得到了*两个 socket 文件描述符*！原本的那个仍然在监听更多新的连接，而新创建的那个终于可以用来 `send()` 与 `recv()` 了。我们成功了！

调用如下：

```c
#include <sys/types.h>
#include <sys/socket.h>

int accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen);
```

`sockfd` 是正在 `listen()` 的 socket 描述符，很简单。`addr` 通常是一个指向本地 `struct sockaddr_storage` 的指针，进来的连接的信息会放在这里（而你可以用它来得知，是哪一台主机从哪一个端口呼叫你的）。`addrlen` 是一个本地的整数变量，在将它的地址传递给 `accept()` 以前，应该将它设置为 `sizeof(struct sockaddr_storage)`。`accept()` 不会存放超过这个数量的字节到 `addr`。若它存放的字节比较少，它会更改 `addrlen` 的值来反映这件事。

你猜怎么着？`accept()` 在错误发生时会返回 `-1` 并设置 `errno`。我打赌你没想到吧。

跟之前一样，一次要吸收的东西有点多，所以这里有一段示例代码供你细读：

```c
#include <string.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>

#define MYPORT "3490"  // 用户将要连接的端口
#define BACKLOG 10     // 队列可以容纳多少个等待中的连接

int main(void)
{
    struct sockaddr_storage their_addr;
    socklen_t addr_size;
    struct addrinfo hints, *res;
    int sockfd, new_fd;

    // !! 别忘了为这些调用加上错误检查 !!

    // 首先，用 getaddrinfo() 填好地址结构体：

    memset(&hints, 0, sizeof hints);
    hints.ai_family = AF_UNSPEC;  // 使用 IPv4 或 IPv6 都可以
    hints.ai_socktype = SOCK_STREAM;
    hints.ai_flags = AI_PASSIVE;     // 帮我填好我的 IP

    getaddrinfo(NULL, MYPORT, &hints, &res);

    // 创建 socket，绑定它，然后在上面监听：

    sockfd = socket(res->ai_family, res->ai_socktype,
                                                 res->ai_protocol);
    bind(sockfd, res->ai_addr, res->ai_addrlen);
    listen(sockfd, BACKLOG);

    // 现在接受一个进来的连接：

    addr_size = sizeof their_addr;
    new_fd = accept(sockfd, (struct sockaddr *)&their_addr,
                                                       &addr_size);

    // 可以用 socket 描述符 new_fd 通信了！
    .
    .
    .
```

同样要注意，我们会用 `new_fd` 这个 socket 描述符来进行所有的 `send()` 与 `recv()` 调用。如果你从头到尾只要一个连接，你可以用 `close()` 关闭正在监听的 `sockfd`，以避免有更多的连接进入同一个端口。
