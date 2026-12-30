# 9.5. getaddrinfo(), freeaddrinfo(), gai\_strerror()

取得关于主机名及／或服务的信息，并将结果填入 `struct sockaddr`

## 函数原型

```c
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>

int getaddrinfo(const char *nodename, const char *servname,
                const struct addrinfo *hints,
                struct addrinfo **res);

void freeaddrinfo(struct addrinfo *ai);

const char *gai_strerror(int ecode);

struct addrinfo {
  int     ai_flags;          // AI_PASSIVE、AI_CANONNAME……
  int     ai_family;         // AF_xxx
  int     ai_socktype;       // SOCK_xxx
  int     ai_protocol;       // 0（自动）或 IPPROTO_TCP、IPPROTO_UDP

  socklen_t  ai_addrlen;     // ai_addr 的长度
  char   *ai_canonname;      // nodename 的规范名称
  struct sockaddr  *ai_addr; // 二进制地址
  struct addrinfo  *ai_next; // 链表中的下一个结构体
};
```

## 说明

`getaddrinfo()` 是一个很棒的函数，它会返回关于特定主机名的信息（例如它的 IP 地址），并帮你填好 `struct sockaddr`，处理掉琐碎的细节（例如它是 IPv4 还是 IPv6）。它取代了旧的函数 `gethostbyname()` 与 `getservbyname()`。下面的说明包含了很多信息，可能会有点吓人，不过实际的用法相当简单。先看看示例可能会比较好。

你感兴趣的主机名要放在 `nodename` 参数。它可以是主机名，例如“www.example.com”，也可以是 IPv4 或 IPv6 地址（以字符串传递）。如果你使用 `AI_PASSIVE` 标志（见下文），这个参数也可以是 `NULL`。

`servname` 参数基本上就是端口号。它可以是一个端口号（以字符串传递，像是“80”），也可以是服务名，像是“http”、“tftp”、“smtp”或“pop”等。众所周知的服务名可以在 [IANA 端口列表](https://www.iana.org/assignments/port-numbers)或你的 `/etc/services` 文件中找到。

最后，输入参数的部分还有 `hints`。这才是你真正定义 `getaddrinfo()` 函数要做什么的地方。在使用之前，请先用 `memset()` 将整个结构体清为零。让我们看看在使用前需要设置的字段。

`ai_flags` 可以设置为各种东西，不过这里有几个重要的。（多个标志可以用 `|` 运算符进行按位或来指定。）完整的标志列表请查看你的 man 手册。

`AI_CANONNAME` 会让结果的 `ai_canonname` 填入主机的规范（真正的）名称。`AI_PASSIVE` 会让结果的 IP 地址填入 `INADDR_ANY`（IPv4）或 `in6addr_any`（IPv6）；这会让后续的 `bind()` 调用，自动以目前主机的地址填入 `struct sockaddr` 的 IP 地址。当你设置服务器，又不想将地址写死时，这非常好用。

如果你使用了 `AI_PASSIVE` 标志，那么你可以在 `nodename` 传入 `NULL`（因为 `bind()` 之后会帮你填入）。

继续看输入参数，你大概会想要将 `ai_family` 设置为 `AF_UNSPEC`，它会告诉 `getaddrinfo()` 同时寻找 IPv4 与 IPv6 地址。你也可以用 `AF_INET` 或 `AF_INET6`，将自己限制在其中一种。

接下来，`socktype` 字段应该设置为 `SOCK_STREAM` 或 `SOCK_DGRAM`，取决于你想要哪种类型的 socket。

最后，只要让 `ai_protocol` 保持为 `0`，就会自动选择你的协议类型。

好了，当你把所有东西都放进去之后，你*终于*可以调用 `getaddrinfo()` 了！

当然，这才是好玩的开始。`res` 现在会指向一个由 `struct addrinfo` 组成的链表，而你可以遍历这个链表，取得所有符合你在 hints 中传入的条件的地址。

不过，有可能会得到一些因为某些原因而无法使用的地址，所以 Linux 的 man 手册的做法，是循环遍历该链表，调用 `socket()` 与 `connect()`（如果你是用 `AI_PASSIVE` 标志设置服务器，则是 `bind()`），直到成功为止。

最后，当你用完该链表时，需要调用 `freeaddrinfo()` 来释放内存（否则就会内存泄漏，而*某些人*会不高兴）。

## 返回值

成功时返回零，错误时返回非零。如果它返回非零，你可以使用 `gai_strerror()` 函数，取得返回值中错误码的可打印版本。

## 示例

```c
// 客户端连接到服务器的代码
// 也就是连接到 www.example.com 端口 80（http）的 stream socket
// IPv4 或 IPv6 都可以

int sockfd;
struct addrinfo hints, *servinfo, *p;
int rv;

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC; // 使用 AF_INET6 可以强制使用 IPv6
hints.ai_socktype = SOCK_STREAM;

rv = getaddrinfo("www.example.com", "http", &hints, &servinfo);
if (rv != 0) {
    fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(rv));
    exit(1);
}

// 遍历所有结果，连接到第一个可用的
for(p = servinfo; p != NULL; p = p->ai_next) {
    if ((sockfd = socket(p->ai_family, p->ai_socktype,
            p->ai_protocol)) == -1) {
        perror("socket");
        continue;
    }

    if (connect(sockfd, p->ai_addr, p->ai_addrlen) == -1) {
        perror("connect");
        close(sockfd);
        continue;
    }

    break; // 如果运行到这里，就表示已经连接成功
}

if (p == NULL) {
    // 遍历完整个链表都没有连接成功
    fprintf(stderr, "failed to connect\n");
    exit(2);
}

freeaddrinfo(servinfo); // 不再需要这个结构体了
```

```c
// 服务器等待连接的代码
// 也就是在本主机 IP、端口 3490 上的 stream socket
// IPv4 或 IPv6 都可以。

int sockfd;
struct addrinfo hints, *servinfo, *p;
int rv;

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC; // 使用 AF_INET6 可以强制使用 IPv6
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_PASSIVE; // 使用我的 IP 地址

if ((rv = getaddrinfo(NULL, "3490", &hints, &servinfo)) != 0) {
    fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(rv));
    exit(1);
}

// 遍历所有结果，绑定到第一个可用的
for(p = servinfo; p != NULL; p = p->ai_next) {
    if ((sockfd = socket(p->ai_family, p->ai_socktype,
            p->ai_protocol)) == -1) {
        perror("socket");
        continue;
    }

    if (bind(sockfd, p->ai_addr, p->ai_addrlen) == -1) {
        close(sockfd);
        perror("bind");
        continue;
    }

    break; // 如果运行到这里，就表示已经连接成功
}

if (p == NULL) {
    // 遍历完整个链表都没有绑定成功
    fprintf(stderr, "failed to bind socket\n");
    exit(2);
}

freeaddrinfo(servinfo); // 不再需要这个结构体了
```

## 参考

[`gethostbyname()`](gethostbyname-_gethostbyaddr.md)、[`getnameinfo()`](getnameinfo.md)
