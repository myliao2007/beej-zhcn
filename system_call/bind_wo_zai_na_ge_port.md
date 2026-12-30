# 5.3. bind()——我在哪个端口？

一旦你有了一个 socket，你可能需要将这个 socket 与你本地机器上的一个端口进行关联。（如果你打算用 `listen()` 监听特定端口上进来的连接，通常都会这样做。多人网络游戏告诉你“连接到 192.168.5.10 端口 3490”时，就是这么做的。）内核会用端口号来将进来的数据包对应到某个进程的 socket 描述符。如果你只打算进行 `connect()`（因为你是客户端，而不是服务器），这大概就不需要了。不过还是读一下吧，就当好玩。

这是 `bind()` 系统调用的函数原型：

```c
#include <sys/types.h>
#include <sys/socket.h>

int bind(int sockfd, struct sockaddr *my_addr, int addrlen);
```

`sockfd` 是 `socket()` 返回的 socket 文件描述符。`my_addr` 是一个指向 `struct sockaddr` 的指针，里面包含了你的地址信息，也就是端口与 IP 地址。`addrlen` 是该地址以字节为单位的长度。

呼！一次要吸收的东西有点多。我们来看一个示例，它将 socket 绑定（bind）到运行程序的主机上，端口是 3490：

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

sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);

// 将它绑定到我们传给 getaddrinfo() 的端口：

bind(sockfd, res->ai_addr, res->ai_addrlen);
```

使用 `AI_PASSIVE` 标志，就是告诉程序要绑定到它所在主机的 IP。如果你想要绑定到特定的本地 IP 地址，就拿掉 `AI_PASSIVE`，并在 `getaddrinfo()` 的第一个参数放一个 IP 地址。

`bind()` 在错误时也会返回 `-1`，并将 `errno` 设置为该错误的值。

许多旧代码在调用 `bind()` 以前，会手动填写 `struct sockaddr_in`。这显然是 IPv4 专用的，不过其实也没有什么能阻止你在 IPv6 做一样的事情，只是一般来说，使用 `getaddrinfo()` 会比较简单。总之，旧的代码看起来会像这样：

```c
// !!! 这是老方法 !!!

int sockfd;
struct sockaddr_in my_addr;

sockfd = socket(PF_INET, SOCK_STREAM, 0);

my_addr.sin_family = AF_INET;
my_addr.sin_port = htons(MYPORT);     // short，网络字节序
my_addr.sin_addr.s_addr = inet_addr("10.12.110.57");
memset(my_addr.sin_zero, '\0', sizeof my_addr.sin_zero);

bind(sockfd, (struct sockaddr *)&my_addr, sizeof my_addr);
```

在上面的代码中，如果你想要绑定到你本地的 IP 地址（就像上面的 `AI_PASSIVE` 标志），你也可以将 `INADDR_ANY` 赋值给 `s_addr` 字段。`INADDR_ANY` 的 IPv6 版本是全局变量 `in6addr_any`，它要赋值给 `struct sockaddr_in6` 的 `sin6_addr` 字段。（还有一个宏 `IN6ADDR_ANY_INIT`，可以用来初始化变量。）

另一件调用 `bind()` 时要小心的事情是：不要用太小的端口号。1024 以下的端口全部都是*保留的*（除非你是超级用户）！你可以使用任何 1024 以上的端口号，最高到 65535（前提是尚未被其它程序使用）。

你可能会注意到，有时候你试着重新运行服务器，而 `bind()` 却失败了，说是“Address already in use.”（地址已被使用）。这是什么意思呢？嗯，之前连接过的 socket 还有一点残留在内核里，霸占着这个端口。你可以等它自行清除（大约一分钟），或者在你的程序中加上代码，让它可以重复使用这个端口，像这样：

```c
int yes=1;
//char yes='1'; // Solaris 用户请用这一行

// 避开烦人的“Address already in use”错误信息
setsockopt(listener, SOL_SOCKET, SO_REUSEADDR, &yes, sizeof yes);
```

关于 `bind()` 的最后一个小提醒：有时候你不一定要调用它。若你正使用 `connect()` 连接到远程的机器，而且你不在乎本地的端口是多少（就像 `telnet` 一样，你只在乎远程的端口），你可以直接调用 `connect()`，它会检查 socket 是否尚未绑定，并在有需要的时候，将它 `bind()` 到一个尚未使用的本地端口。
