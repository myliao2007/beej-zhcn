# 5.4. connect()——嘿！你好。

让我们花几分钟的时间，假装你是个 telnet 应用程序。你的用户命令你（就像电影《TRON》里那样）取得一个 socket 文件描述符。你照办了，并调用 `socket()`。接着用户告诉你，连接到“`10.12.110.57`”的端口“`23`”（标准的 telnet 端口）。哟！你现在该做什么呢？

程序，你很幸运，你现在正在读的就是 `connect()` 的章节，也就是如何连接到远程主机。所以努力往下读吧！刻不容缓！

`connect()` 调用如下：

```c
#include <sys/types.h>
#include <sys/socket.h>

int connect(int sockfd, struct sockaddr *serv_addr, int addrlen);
```

`sockfd` 是我们的好邻居 socket 文件描述符，也就是 `socket()` 调用所返回的那个；`serv_addr` 是一个 `struct sockaddr`，包含了目的端口与 IP 地址；而 `addrlen` 是服务器地址结构体以字节为单位的长度。

所有这些信息都可以从 `getaddrinfo()` 调用的结果中取得，它真的很好用。

这样有开始比较清楚了吗？我在这里听不到你的回答，所以我只能希望是这样没错。我们来看一个示例，用 socket 连接到“`www.example.com`”的端口 `3490`：

```c
struct addrinfo hints, *res;
int sockfd;

// 首先，用 getaddrinfo() 填好地址结构体：

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;
hints.ai_socktype = SOCK_STREAM;

getaddrinfo("www.example.com", "3490", &hints, &res);

// 创建一个 socket：

sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);

// 连接！

connect(sockfd, res->ai_addr, res->ai_addrlen);
```

同样地，老派的程序会自己填写 `struct sockaddr_in`，再传给 `connect()`。如果你愿意的话，也可以这样做。请见前面 [`bind()` 一节](bind_wo_zai_na_ge_port.md)中类似的说明。

记得一定要检查 `connect()` 的返回值，它在错误时会返回 `-1`，并设置 `errno` 变量。

还要注意的是，我们没有调用 `bind()`。基本上，我们不在乎本地的端口号；我们只在乎要去哪里（远程的端口）。内核会帮我们选择一个本地端口，而我们连接的站点会自动从我们这里取得这个信息，不用担心。
