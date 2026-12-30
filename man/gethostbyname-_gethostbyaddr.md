# 9.7. gethostbyname(), gethostbyaddr()

取得主机名的 IP 地址，或者反过来

## 函数原型

```c
#include <sys/socket.h>
#include <netdb.h>

struct hostent *gethostbyname(const char *name); // 已弃用！
struct hostent *gethostbyaddr(const char *addr, int len, int type);
```

## 说明

*请注意：这两个函数已被 `getaddrinfo()` 与 `getnameinfo()` 取代！*特别是 `gethostbyname()` 无法很好地用于 IPv6。

这些函数可以在主机名与 IP 地址之间来回对应。例如，如果你有“www.example.com”，你可以使用 `gethostbyname()` 取得它的 IP 地址，并将它存入 `struct in_addr`。

反过来，如果你有一个 `struct in_addr` 或 `struct in6_addr`，你可以使用 `gethostbyaddr()` 取回主机名。`gethostbyaddr()` *是*与 IPv6 兼容的，不过你应该改用更新更闪亮的 `getnameinfo()`。

（如果你有一个包含点分数字格式 IP 地址的字符串，而你想要查询它的主机名，最好使用 `getaddrinfo()` 加上 `AI_CANONNAME` 标志。）

`gethostbyname()` 接受像“www.yahoo.com”这样的字符串，并返回一个 `struct hostent`，里面包含了大量的信息，包括 IP 地址。（其它信息包括正式的主机名、别名列表、地址类型、地址长度，以及地址列表。它是一个通用的结构体，一旦你了解之后，要用于我们特定的目的相当简单。）

`gethostbyaddr()` 接受一个 `struct in_addr` 或 `struct in6_addr`，并帮你找出对应的主机名（如果有的话），所以它算是 `gethostbyname()` 的反向操作。至于参数，虽然 `addr` 是 `char*`，但你实际上要传入的是一个指向 `struct in_addr` 的指针。`len` 应该是 `sizeof(struct in_addr)`，而 `type` 应该是 `AF_INET`。

那么，返回的这个 `struct hostent` 是什么呢？它有一些字段，包含了关于该主机的信息。

| 字段                   | 说明                                                                                                          |
| -------------------- | ----------------------------------------------------------------------------------------------------------- |
| `char *h_name`       | 真正的规范主机名。                                                                                                   |
| `char **h_aliases`   | 可以用数组方式访问的别名列表，最后一个元素是 `NULL`                                                                               |
| `int h_addrtype`     | 结果的地址类型，对我们的目的来说，它其实应该是 `AF_INET`。                                                                           |
| `int length`         | 地址以字节为单位的长度，对于 IP（第 4 版）地址来说是 4。                                                                             |
| `char **h_addr_list` | 这台主机的 IP 地址列表。虽然它是 `char**`，但其实是伪装过的 `struct in_addr*` 数组。最后一个数组元素是 `NULL`。 |
| `h_addr`             | `h_addr_list[0]` 的一个常用别名。如果你只是想要这台主机的任何一个 IP 地址（没错，它们可以有不止一个），只要使用这个字段就好。                         |

## 返回值

成功时返回一个指向结果 `struct hostent` 的指针，错误时返回 `NULL`。

这些函数不使用一般的 `perror()` 以及你平常用来回报错误的那些东西，而是在变量 `h_errno` 中有对应的结果，可以使用 `herror()` 或 `hstrerror()` 函数打印出来。它们的运作方式就跟你熟悉的经典 `errno`、`perror()` 与 `strerror()` 函数一样。

## 示例

```c
// 这是取得主机名的已弃用方法
// 请改用 getaddrinfo()！

#include <stdio.h>
#include <errno.h>
#include <netdb.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>

int main(int argc, char *argv[])
{
    int i;
    struct hostent *he;
    struct in_addr **addr_list;

    if (argc != 2) {
        fprintf(stderr,"usage: ghbn hostname\n");
        return 1;
    }

    if ((he = gethostbyname(argv[1])) == NULL) {  // 取得主机信息：
        herror("gethostbyname");
        return 2;
    }

    // 打印关于这台主机的信息：
    printf("Official name is: %s\n", he->h_name);
    printf("    IP addresses: ");
    addr_list = (struct in_addr **)he->h_addr_list;
    for(i = 0; addr_list[i] != NULL; i++) {
        printf("%s ", inet_ntoa(*addr_list[i]));
    }
    printf("\n");

    return 0;
}
```

```c
// 这个方法已被取代
// 请改用 getnameinfo()！

struct hostent *he;
struct in_addr ipv4addr;
struct in6_addr ipv6addr;

inet_pton(AF_INET, "192.0.2.34", &ipv4addr);
he = gethostbyaddr(&ipv4addr, sizeof ipv4addr, AF_INET);
printf("Host name: %s\n", he->h_name);

inet_pton(AF_INET6, "2001:db8:63b3:1::beef", &ipv6addr);
he = gethostbyaddr(&ipv6addr, sizeof ipv6addr, AF_INET6);
printf("Host name: %s\n", he->h_name);
```

## 参考

[`getaddrinfo()`](getaddrinfo-_freeaddrinfo-_gaistrerror.md)、[`getnameinfo()`](getnameinfo.md)、[`gethostname()`](gethostname.md)、[`errno`](errno.md)、[`perror()`](perror-_strerror.md)、[`strerror()`](perror-_strerror.md)、[`struct in_addr`](struct_sockaddr_and_pals.md)
