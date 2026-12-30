# getpeername()

返回远程连接的地址信息

## 函数原型

```c
#include <sys/socket.h>

int getpeername(int s, struct sockaddr *addr, socklen_t *len);
```

## 说明

一旦你接受了（accept()）远程的连接，或者连接到（connect()）一个 server，你现在已经知道对方端点（peer）的信息了，这个 peer 就是你所连接的电脑，通过一个 IP address 与一个 port 来识别，所以 ...

getpeername() 单纯返回一个 struct sockaddr\_in，里面包含了与你连接的主机信息。

为什么它称为 "name" 呢？

好，有许多不同的 socket 类型，不仅是我们这本书所使用的 Internet Sockets，所以 "name" 是一个好的通用术语，可以涵盖全部的例子。以我们这个例子而言，peer 的 "name" 就是它的 IP address 与 port。

因为这个函数返回 len 所指定的 address 大小，所以你必须预先将 addr 的大小存放在 len 里面。

## 返回值

成功时返回零，错误时返回 -1（并设置相对应的 errno）。

## 示例

```c
// 假设 s 是已连接的 socket

socklen_t len;
struct sockaddr_storage addr;
char ipstr[INET6_ADDRSTRLEN];
int port;

len = sizeof addr;
getpeername(s, (struct sockaddr*)&addr, &len);

// 处理 IPv4 与 IPv6：
if (addr.ss_family == AF_INET) {
    struct sockaddr_in *s = (struct sockaddr_in *)&addr;
    port = ntohs(s->sin_port);
    inet_ntop(AF_INET, &s->sin_addr, ipstr, sizeof ipstr);
} else { // AF_INET6
    struct sockaddr_in6 *s = (struct sockaddr_in6 *)&addr;
    port = ntohs(s->sin6_port);
    inet_ntop(AF_INET6, &s->sin6_addr, ipstr, sizeof ipstr);
}

printf("Peer IP address: %s\n", ipstr);
printf("Peer port      : %d\n", port);
```

## 参考

gethostname(), gethostbyname(), gethostbyaddr()
