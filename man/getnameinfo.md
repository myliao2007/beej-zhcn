# 9.8. getnameinfo()

查询给定的 `struct sockaddr` 的主机名与服务名信息

## 函数原型

```c
#include <sys/socket.h>
#include <netdb.h>

int getnameinfo(const struct sockaddr *sa, socklen_t salen,
                char *host, size_t hostlen,
                char *serv, size_t servlen, int flags);
```

## 说明

这个函数与 `getaddrinfo()` 相反，也就是说，这个函数接受一个已经填好的 `struct sockaddr`，并对它进行主机名与服务名的查询。它取代了旧的 `gethostbyaddr()` 与 `getservbyport()` 函数。

你必须在 `sa` 参数中，传入一个指向 `struct sockaddr` 的指针（实际上大概是你强制转换过的 `struct sockaddr_in` 或 `struct sockaddr_in6`），并在 `salen` 中传入该 `struct` 的长度。

结果的主机名与服务名，会写入 `host` 与 `serv` 参数所指向的区域。当然，你必须在 `hostlen` 与 `servlen` 中指定这些缓冲区的最大长度。

最后，有几个标志可以传入，不过这里有几个好用的。`NI_NOFQDN` 会让 `host` 只包含主机名，而不是整个域名。`NI_NAMEREQD` 会让函数在无法以 DNS 查询找到名称时失败（如果你没有指定这个标志，而名称又无法找到，`getnameinfo()` 就会改为在 `host` 中放入字符串形式的 IP 地址）。

一如往常，完整的内容请查看你本地的 man 手册。

## 返回值

成功时返回零，错误时返回非零。如果返回值为非零，可以将它传给 `gai_strerror()`，取得人类可读的字符串。更多信息请见 `getaddrinfo`。

## 示例

```c
struct sockaddr_in6 sa; // 如果你想要，也可以是 IPv4
char host[1024];
char service[20];

// 假设 sa 已经填好了主机与端口的信息……

getnameinfo(&sa, sizeof sa, host, sizeof host, service,
            sizeof service, 0);

printf("   host: %s\n", host);    // 例如 "www.example.com"
printf("service: %s\n", service); // 例如 "http"
```

## 参考

[`getaddrinfo()`](getaddrinfo-_freeaddrinfo-_gaistrerror.md)、[`gethostbyaddr()`](gethostbyname-_gethostbyaddr.md)
