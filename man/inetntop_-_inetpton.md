# 9.14. inet\_ntop(), inet\_pton()

将 IP 地址转换为人类可读的形式，以及反向转换

## 函数原型

```c
#include <arpa/inet.h>

const char *inet_ntop(int af, const void *src,
                      char *dst, socklen_t size);

int inet_pton(int af, const char *src, void *dst);
```

## 说明

这些函数用来处理人类可读的 IP 地址，并将它们转换为二进制表示，供各种函数与系统调用使用。“n”代表“network”，而“p”代表“presentation”（表示），或者“text presentation”（文字表示）。不过你可以将它想成“printable”（可打印）。“ntop”就是“network to printable”。懂了吗？

有时候，你在看 IP 地址时，不想要看一堆二进制数字。你想要漂亮的可打印形式，像是 `192.0.2.180` 或 `2001:db8:8714:3a90::12`。在这种情况下，`inet_ntop()` 就适合你。

`inet_ntop()` 的 `af` 参数接受地址族（`AF_INET` 或 `AF_INET6`）。`src` 参数应该是一个指针，指向包含你想要转换为字符串的地址的 `struct in_addr` 或 `struct in6_addr`。最后，`dst` 与 `size` 是指向目的字符串的指针，以及该字符串的最大长度。

`dst` 字符串的最大长度应该是多少呢？IPv4 与 IPv6 地址的最大长度是多少？幸运的是，有几个宏可以帮你。最大长度分别是：`INET_ADDRSTRLEN` 与 `INET6_ADDRSTRLEN`。

另一些时候，你可能有一个字符串，里面包含可读形式的 IP 地址，而你想要将它填入 `struct sockaddr_in` 或 `struct sockaddr_in6`。在这种情况下，你要的就是相反的函数 `inet_pton()`。

`inet_pton()` 的 `af` 参数同样接受地址族（`AF_INET` 或 `AF_INET6`）。`src` 参数是一个指针，指向包含可打印形式 IP 地址的字符串。最后，`dst` 参数指向应该存放结果的地方，大概是一个 `struct in_addr` 或 `struct in6_addr`。

这些函数不会进行 DNS 查询，你需要用 `getaddrinfo()` 来做那件事。

## 返回值

`inet_ntop()` 成功时会返回 `dst` 参数，失败时返回 `NULL`（并设置 `errno`）。

`inet_pton()` 成功时返回 `1`。如果有错误，会返回 `-1`（并设置 `errno`）；如果输入不是有效的 IP 地址，则返回 `0`。

## 示例

```c
// inet_ntop() 与 inet_pton() 的 IPv4 示例

struct sockaddr_in sa;
char str[INET_ADDRSTRLEN];

// 将这个 IP 地址存入 sa：
inet_pton(AF_INET, "192.0.2.33", &(sa.sin_addr));

// 现在将它取回来并打印出来
inet_ntop(AF_INET, &(sa.sin_addr), str, INET_ADDRSTRLEN);

printf("%s\n", str); // 打印出 "192.0.2.33"
```

```c
// inet_ntop() 与 inet_pton() 的 IPv6 示例
// （基本上一样，只是到处多了一些 6）

struct sockaddr_in6 sa;
char str[INET6_ADDRSTRLEN];

// 将这个 IP 地址存入 sa：
inet_pton(AF_INET6, "2001:db8:8714:3a90::12", &(sa.sin6_addr));

// 现在将它取回来并打印出来
inet_ntop(AF_INET6, &(sa.sin6_addr), str, INET6_ADDRSTRLEN);

printf("%s\n", str); // 打印出 "2001:db8:8714:3a90::12"
```

```c
// 你可以使用的辅助函数：

//将 struct sockaddr 地址转换为字符串，IPv4 与 IPv6 皆可：

char *get_ip_str(const struct sockaddr *sa, char *s, size_t maxlen)
{
    switch(sa->sa_family) {
        case AF_INET:
            inet_ntop(AF_INET,
                    &(((struct sockaddr_in *)sa)->sin_addr), s,
                    maxlen);
            break;

        case AF_INET6:
            inet_ntop(AF_INET6,
                    &(((struct sockaddr_in6 *)sa)->sin6_addr), s,
                    maxlen);
            break;

        default:
            strncpy(s, "Unknown AF", maxlen);
            return NULL;
    }

    return s;
}
```

## 参考

[`getaddrinfo()`](getaddrinfo-_freeaddrinfo-_gaistrerror.md)
