# 9.9. getpeername()

返回关于连接的远程那边的地址信息

## 函数原型

```c
#include <sys/socket.h>

int getpeername(int s, struct sockaddr *addr, socklen_t *len);
```

## 说明

一旦你 `accept()` 了一个远程的连接，或者 `connect()` 到一个服务器，你现在就有了所谓的*对端*（peer）。你的对端就是你所连接的电脑，以 IP 地址与端口来识别。所以……

`getpeername()` 只会返回一个 `struct sockaddr_in`，里面填入了关于你所连接的机器的信息。

为什么它称为“name”（名称）呢？嗯，有很多不同种类的 sockets，不只是我们在本教程中使用的 Internet Sockets，所以“name”是一个涵盖所有情况的好用通称。不过在我们的例子中，对端的“name”就是它的 IP 地址与端口。

虽然这个函数会在 `len` 中返回结果地址的大小，但是你必须预先将 `addr` 的大小填入 `len`。

## 返回值

成功时返回零，错误时返回 `-1`（并设置相应的 `errno`）。

## 示例

```c
// 假设 s 是一个已连接的 socket

socklen_t len;
struct sockaddr_storage addr;
char ipstr[INET6_ADDRSTRLEN];
int port;

len = sizeof addr;
getpeername(s, (struct sockaddr*)&addr, &len);

// 同时处理 IPv4 与 IPv6：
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

[`gethostname()`](gethostname.md)、[`gethostbyname()`](gethostbyname-_gethostbyaddr.md)、[`gethostbyaddr()`](gethostbyname-_gethostbyaddr.md)
