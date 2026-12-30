# recv(), recvfrom()

接收 socket 的数据

## 函数原型

```c
#include <sys/types.h>
#include <sys/socket.h>

ssize_t recv(int s, void *buf, size_t len, int flags);
ssize_t recvfrom(int s, void *buf, size_t len, int flags,
                 struct sockaddr *from, socklen_t *fromlen);
```

## 说明

一旦你设置好 socket 以及建立了连接，你就可以开始读取远程送来的数据（TCP SOCK\_STREAM socket 使用 recv() 、UDP SOCK\_DGRAM socket 使用 recvfrom()）。

这两个函数都会用到 socket descriptor、指向 buf 缓冲区的指针、缓冲区的大小（单位是 byte）、以及要控制函数运作方式的 flags set。

此外，recvfrom() 会需要一个 struct sockaddr\*，这可以让你知道数据来自何处，并将 struct sockaddr 的长度填入 fromlen（你必须将 fromlen 初始化为 from 或 struct sockaddr 的大小）。

所以你可以传递那些奇妙的 flags 呢？这里列出一部分，但是你系统所支持的功能你应该要自行查看你的 man 使用手册。你可以用 OR 位运算来同时使用这些 flags，如果你只是想要使用一般香草口味的 recv()，那只要将 flags 设置为 0 就可以了。

* MSG\_OOB    接收 Out of Band（频外）数据，这个要接收的数据是有设置 MSG\_OOB flag 的 send() 所送来的。身为接收端，会有 SIGURG 信号来告诉你有紧急数据（urgent data）需要处理。所以你可以在这个信号的处理常式（handler）中搭配 MSG\_OOB flag 来调用 recv()。
* MSG\_PEEK    如果你想要假装调用 recv()（装个样子），你可以搭配这个 flag 来调用 flag，这个可以让你知道缓冲区中有哪些数据存在，这个 flag 可以让 recv() 先预览缓冲区中的数据而没有真正的接收进来，下次没有用 MSG\_PEEK 的 recv() 才会真的将这些数据收进来。
* MSG\_WAITALL    你可以用这个 flag 告诉 recv()，数据长度没有达到你在 len 参数指定的长度以前别想返回，虽然在特殊的情况下还是事与愿违，比如遇到信号中断了 recv() call、发生了一些错误、或者远程关闭连接之类的情况。这就别跟它计较了。

当你调用 recv() 时，它会 block，直到读到了一些数据，如果你希望它不会 block，那么可以将 socket 设置为 non-blocking、或者是在调用 recv() 或 recvfrom() 以前，使用 select() 或 poll() 检查 socket 上是否有数据。

## 返回值

返回实际接收的数据数（可能会比你在 len 参数中指定的还要少）、错误时返回 -1（并设置相对应的 errno）。

若远程关闭了连接，则 recv() 会返回 0，这是一般用来判断远程是否关闭连接的方式。

## 示例

```c
// stream sockets 与 recv()

struct addrinfo hints, *res;
int sockfd;
char buf[512];
int byte_count;

// 取得 host 信息，建立 socket，并建立连接
memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;  // 使用 IPv4 或 IPv6，两者皆可
hints.ai_socktype = SOCK_STREAM;
getaddrinfo("www.example.com", "3490", &hints, &res);
sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
connect(sockfd, res->ai_addr, res->ai_addrlen);

// 好的！现在我们已经连接，我们可以开始接收数据！
byte_count = recv(sockfd, buf, sizeof buf, 0);
printf("recv()'d %d bytes of data in buf\n", byte_count);
// datagram sockets 与 recvfrom()

struct addrinfo hints, *res;
int sockfd;
int byte_count;
socklen_t fromlen;
struct sockaddr_storage addr;
char buf[512];
char ipstr[INET6_ADDRSTRLEN];

// 取得 host 信息、建立 socket、将 socket bind 到 port 4950
memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;  // 使用 IPv4 或 IPv6，两者皆可
hints.ai_socktype = SOCK_DGRAM;
hints.ai_flags = AI_PASSIVE;
getaddrinfo(NULL, "4950", &hints, &res);
sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
bind(sockfd, res->ai_addr, res->ai_addrlen);

// 不需要使用 accept()，直接使用 recvfrom()：

fromlen = sizeof addr;
byte_count = recvfrom(sockfd, buf, sizeof buf, 0, &addr, &fromlen);

printf("recv()'d %d bytes of data in buf\n", byte_count);
printf("from IP address %s\n",
    inet_ntop(addr.ss_family,
        addr.ss_family == AF_INET?
            ((struct sockadd_in *)&addr)->sin_addr:
            ((struct sockadd_in6 *)&addr)->sin6_addr,
        ipstr, sizeof ipstr);
```

## 参考

send(), sendto(), select(), poll(), Blocking
