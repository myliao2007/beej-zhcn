# 5.1. getaddrinfo()——准备开始！

这是个有很多选项、任劳任怨的函数，不过用法其实相当简单。它帮你设置之后需要的 `struct`。

讲点历史：以前你会使用名为 `gethostbyname()` 的函数来做 DNS 查询，然后手动将查到的信息写入 `struct sockaddr_in`，再用在你的调用中。

感谢老天，现在已经不需要这样做了。（如果你想要写出能同时用于 IPv4 与 IPv6 的代码，也不应该这样做！）在现代，你有 `getaddrinfo()` 函数，可以帮你做各种好事，包含 DNS 与服务名（service name）的查询，而且还会帮你填好所需的 `struct`！

让我们来看看！

```c
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>

int getaddrinfo(const char *node,   // 例如 "www.example.com" 或 IP
                const char *service,  // 例如 "http" 或端口号
                const struct addrinfo *hints,
                struct addrinfo **res);
```

你给这个函数三个输入参数，它会给你一个指向结果链表的指针 `res`。

`node` 参数是要连接的主机名，或者一个 IP 地址。

下一个参数是 `service`，它可以是端口号，像是“80”，或者特定服务的名称（可以在 [IANA 端口列表](https://www.iana.org/assignments/port-numbers)或你 Unix 机器上的 `/etc/services` 文件中找到），像是“http”、“ftp”、“telnet”或“smtp”之类的。

最后，`hints` 参数指向一个你已经填好相关信息的 `struct addrinfo`。

这里是一个调用示例，假设你是一台服务器，想要在主机的 IP 地址、端口 3490 上监听（listen）。要注意的是，这里实际上没有做任何监听或网络设置；它只是设置我们之后要用的结构体而已：

```c
int status;
struct addrinfo hints;
struct addrinfo *servinfo;  // 将指向结果

memset(&hints, 0, sizeof hints); // 确保结构体是空的
hints.ai_family = AF_UNSPEC;     // 不管是 IPv4 还是 IPv6
hints.ai_socktype = SOCK_STREAM; // TCP stream socket
hints.ai_flags = AI_PASSIVE;     // 帮我填好我的 IP

if ((status = getaddrinfo(NULL, "3490", &hints, &servinfo)) != 0) {
    fprintf(stderr, "gai error: %s\n", gai_strerror(status));
    exit(1);
}

// servinfo 现在指向一个链表，
// 里面有一个或多个 struct addrinfo

// …… 做完所有的事，直到不再需要 servinfo ……

freeaddrinfo(servinfo); // 释放这个链表
```

注意到我将 `ai_family` 设置为 `AF_UNSPEC`，表示我不在乎用的是 IPv4 或 IPv6。如果你想要指定其中一种，可以将它设置为 `AF_INET` 或 `AF_INET6`。

还有，你会在这里看到 `AI_PASSIVE` 标志；它告诉 `getaddrinfo()` 将我本地主机的地址填入 socket 结构体。这样很好，因为你就不用把地址写死了。（或者你也可以将特定的地址放在 `getaddrinfo()` 的第一个参数，就是上面我现在写 `NULL` 的地方。）

然后我们进行调用。若有错误发生（`getaddrinfo()` 返回非零的值），如你所见，我们可以用 `gai_strerror()` 函数将错误打印出来。若一切正常，`servinfo` 就会指向一个由 `struct addrinfo` 组成的链表，其中每个节点都包含一个我们之后可以用的某种 `struct sockaddr`！真棒！

最后，当我们终于用完 `getaddrinfo()` 如此慷慨地帮我们分配的链表之后，我们可以（也应该）调用 `freeaddrinfo()` 将它全部释放。

这里有另一个调用示例，假设你是一个客户端，想要连接到特定的服务器，比如“www.example.net”的端口 3490。再次强调，这里并没有真的进行连接，它只是设置我们之后要用的结构体：

```c
int status;
struct addrinfo hints;
struct addrinfo *servinfo;  // 将指向结果

memset(&hints, 0, sizeof hints); // 确保结构体是空的
hints.ai_family = AF_UNSPEC;     // 不管是 IPv4 还是 IPv6
hints.ai_socktype = SOCK_STREAM; // TCP stream socket

// 准备连接
status = getaddrinfo("www.example.net", "3490", &hints, &servinfo);

// servinfo 现在指向一个链表，
// 里面有一个或多个 struct addrinfo

// 后续略。
```

我一直说 `servinfo` 是一个包含各种地址信息的链表。让我们写一个简短的示例程序来展示这些信息。[这个小程序](https://beej.us/guide/bgnet/source/examples/showip.c)会打印出你在命令行中指定的主机的 IP 地址：

```c
/*
** showip.c
**
** 显示命令行所指定主机的 IP 地址
*/

#include <stdio.h>
#include <string.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>
#include <arpa/inet.h>
#include <netinet/in.h>

int main(int argc, char *argv[])
{
    struct addrinfo hints, *res, *p;
    int status;
    char ipstr[INET6_ADDRSTRLEN];

    if (argc != 2) {
        fprintf(stderr,"usage: showip hostname\n");
        return 1;
    }

    memset(&hints, 0, sizeof hints);
    hints.ai_family = AF_UNSPEC;  // IPv4 或 IPv6 都可以
    hints.ai_socktype = SOCK_STREAM;

    if ((status = getaddrinfo(argv[1], NULL, &hints, &res)) != 0) {
        fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(status));
        return 2;
    }

    printf("IP addresses for %s:\n\n", argv[1]);

    for(p = res;p != NULL; p = p->ai_next) {
        void *addr;
        char *ipver;
        struct sockaddr_in *ipv4;
        struct sockaddr_in6 *ipv6;

        // 取得指向地址本身的指针，
        // IPv4 与 IPv6 的字段不同：
        if (p->ai_family == AF_INET) { // IPv4
            ipv4 = (struct sockaddr_in *)p->ai_addr;
            addr = &(ipv4->sin_addr);
            ipver = "IPv4";
        } else { // IPv6
            ipv6 = (struct sockaddr_in6 *)p->ai_addr;
            addr = &(ipv6->sin6_addr);
            ipver = "IPv6";
        }

        // 将 IP 转换为字符串并打印出来：
        inet_ntop(p->ai_family, addr, ipstr, sizeof ipstr);
        printf("  %s: %s\n", ipver, ipstr);
    }

    freeaddrinfo(res); // 释放链表

    return 0;
}
```

如你所见，代码使用你在命令行输入的参数调用 `getaddrinfo()`，它会填好 `res` 所指的链表，接着我们就可以遍历这个链表，打印出内容或做任何事情。

（里面有一点丑陋的地方，就是我们必须根据 IP 的版本，深入处理不同类型的 `struct sockaddr`。抱歉！我不确定有没有更好的方法。）

来运行看看！大家都爱看屏幕截图：

```
$ showip www.example.net
IP addresses for www.example.net:

  IPv4: 192.0.2.88

$ showip ipv6.example.com
IP addresses for ipv6.example.com:

  IPv4: 192.0.2.101
  IPv6: 2001:db8:8c00:22::171
```

现在我们已经掌握它了，接下来会将 `getaddrinfo()` 得到的结果传给其它的 socket 函数，而且终于可以建立我们的网络连接了！继续读下去吧！
