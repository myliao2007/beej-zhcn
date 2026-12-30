# 5.2. socket()——取得文件描述符！

我想我不能再拖下去了，我必须讲一下 `socket()` 系统调用。它的函数原型如下：

```c
#include <sys/types.h>
#include <sys/socket.h>

int socket(int domain, int type, int protocol);
```

可是这些参数是什么？它们可以让你指定想要的 socket 类型（IPv4 或 IPv6，stream 或 datagram，以及 TCP 或 UDP）。

以前的人会将这些值写死，而你当然也可以这样做。（`domain` 是 `PF_INET` 或 `PF_INET6`，`type` 是 `SOCK_STREAM` 或 `SOCK_DGRAM`，而 `protocol` 可以设置为 `0`，表示根据给定的 `type` 选择适当的协议。或者你可以调用 `getprotobyname()` 来查询你想要的协议，“tcp”或“udp”。）

（这个 `PF_INET` 是你在初始化 `struct sockaddr_in` 的 `sin_family` 字段时可以使用的 `AF_INET` 的近亲。事实上，它们的关系近到连值都一样，而许多程序员在调用 `socket()` 时，会以 `AF_INET` 取代 `PF_INET` 作为第一个参数。现在，去拿点牛奶跟饼干吧，因为说故事的时间到了。在很久很久以前，人们曾经认为，一个地址族（address family，也就是“`AF_INET`”中的“AF”）或许可以支持好几种协议，而这些协议由它们的协议族（protocol family，也就是“`PF_INET`”中的“PF”）来表示。这件事并没有发生。从此他们都过着幸福快乐的日子，结束。所以最正确的做法，就是在 `struct sockaddr_in` 中使用 `AF_INET`，而在调用 `socket()` 时使用 `PF_INET`。）

总之，这样就够了。你真正想做的，是使用调用 `getaddrinfo()` 得到的结果，直接将里面的值提供给 `socket()`，像这样：

```c
int s;
struct addrinfo hints, *res;

// 进行查询
// [假设我们已经填好了 "hints" 结构体]
getaddrinfo("www.example.com", "http", &hints, &res);

// 再次提醒，你应该对 getaddrinfo() 做错误检查，并且遍历
// "res" 链表找出可用的节点，而不是直接
// 假设第一个就能用（这里有许多示例都是这样做的）。
// 真正的示例请参考客户端/服务器章节。

s = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
```

`socket()` 只会返回一个之后的系统调用可以使用的 *socket 描述符*（socket descriptor）给你，错误时则返回 `-1`，并将全局变量 `errno` 设置为该错误的值（细节请见 [`errno`](../man/errno.md) 的 man 手册，里面还有一个关于在多线程程序中使用 `errno` 的小提示）。

好好好，可是这个 socket 有什么用呢？答案是，它本身真的没什么用，你需要继续读下去，进行更多的系统调用，它才会有意义。
