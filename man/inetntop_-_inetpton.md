# inet\_ntop(), inet\_pton()

将 IP addresses 转换为可读的格式，及转换回来。

## 函数原型

```c
#include <arpa/inet.h>

const char *inet_ntop(int af, const void *src, char *dst, socklen_t size);

int inet_pton(int af, const char *src, void *dst);
```

## 说明

这些函数用于处理将可读的 IP addresses 转换为许多函数与 system calls 使用的二进位格式，"n" 表示 "network"，而 "p" 表示 "presentation" 或 "text presentation"。可是你可以想成它是“可印的”，而 "ntop" 表示 "network to printable"，这样知道了吗？

有时你不想要看一堆二进制数字格式的 IP address，你想要比较好懂的格式，类似 192.0.2.180 或 2001:db8:8714:3a90::12 这样的格式。在这种情况下，你可以使用 inet\_ntop()。

inet\_ntop() 在 af 参数中代入 address family（不是 AF\_INET 就是 AF\_INET6），src 参数应该是个指向 struct in\_addr 或 struct in6\_addr 的指针，会包含你想要转换为字符串的 address。最后，dst 与 size 是指向目的字符串与该字符串最大长度的指针。

dst 字符串的最大长度是多少呢？ IPv4 与 IPv6 address 的最大长度是多少呢？很幸运地，有两个 macros（宏）可以帮你做这件事，最大长度是：INET\_ADDRSTRLEN 与 INET6\_ADDRSTRLEN。

有时你可能会需要将字符串格式的 IP address 封装到 struct sockaddr\_in 或 struct sockaddr\_in6，此时，相对的 inet\_pton() 就是你需要的函数。

inet\_pton() 也会在 af 参数代入一个 address family（不是 AF\_INET 就是 AF\_INET6）、src 参数是指向可打印格式的 IP address 字符串、最后的 dst 参数指向要存储结果的地方，这可能是 struct in\_addr 或 struct in6\_addr。

上述的这些函数不能做 DNS 查询，你需要使用 getaddinfo()。

## 返回值

inet\_ntop() 成功时返回 dst 参数，失败时返回 NULL（并设置 errno）。

inet\_pton() 成功时返回 1，有错误时返回 -1（设置 errno）；若输入的 IP address 不正确，则返回 0。

## 示例

```c
// inet_ntop() 与 inet_pton() 的 IPv4 demo

struct sockaddr_in sa;
char str[INET_ADDRSTRLEN];

// 将这个 IP address 存储在 sa：
inet_pton(AF_INET, "192.0.2.33", &(sa.sin_addr));

// 现在取回并印出来
inet_ntop(AF_INET, &(sa.sin_addr), str, INET_ADDRSTRLEN);

printf("%s\n", str); // 印出 "192.0.2.33"
// inet_ntop() 与 inet_pton() 的 IPv6 Demo
// （基本上一样，除了多个 6）

struct sockaddr_in6 sa;
char str[INET6_ADDRSTRLEN];

// 将 IP address 存储在 sa：
inet_pton(AF_INET6, "2001:db8:8714:3a90::12", &(sa.sin6_addr));

// 现在取回并印出来
inet_ntop(AF_INET6, &(sa.sin6_addr), str, INET6_ADDRSTRLEN);

printf("%s\n", str); // 印出 "2001:db8:8714:3a90::12"
// 你会用到的实用函数：

//将 sockaddr address 转换为字符串，包含 IPv4 与 IPv6：

char *get_ip_str(const struct sockaddr *sa, char *s, size_t maxlen)
{
    switch(sa->sa_family) {
        case AF_INET:
            inet_ntop(AF_INET, &(((struct sockaddr_in *)sa)->sin_addr),
                    s, maxlen);
            break;

        case AF_INET6:
            inet_ntop(AF_INET6, &(((struct sockaddr_in6 *)sa)->sin6_addr),
                    s, maxlen);
            break;

        default:
            strncpy(s, "Unknown AF", maxlen);
            return NULL;
    }

    return s;
}
```

## 参考

getaddrinfo()
