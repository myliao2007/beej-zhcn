# 9.13. inet\_ntoa(), inet\_aton(), inet\_addr

将 IP 地址从点分数字字符串转换为 `struct in_addr`，以及反向转换

## 函数原型

```c
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>

// 这些全部都已弃用！
// 请改用 inet_pton() 或 inet_ntop()！

char *inet_ntoa(struct in_addr in);
int inet_aton(const char *cp, struct in_addr *inp);
in_addr_t inet_addr(const char *cp);
```

## 说明

*这些函数已经弃用，因为它们无法处理 IPv6！请改用 [`inet_ntop()`](inetntop_-_inetpton.md) 或 [`inet_pton()`](inetntop_-_inetpton.md)！之所以将它们放在这里，是因为仍然可以在外面看到它们。*

这些函数都可以将 `struct in_addr`（很可能是你的 `struct sockaddr_in` 的一部分）转换为点分数字格式的字符串（例如“192.168.5.10”），或者反过来。如果你有一个从命令行之类的地方传入的 IP 地址，要取得一个可以用来 `connect()` 之类的 `struct in_addr`，这是最简单的方法。如果你需要更强大的功能，可以试试像 `gethostbyname()` 这样的 DNS 函数，或者在你的国家尝试发动*政变*。

`inet_ntoa()` 函数将 `struct in_addr` 中的网络地址，转换为点分数字格式的字符串。“ntoa”中的“n”代表网络（network），而“a”因为历史的原因代表 ASCII（所以它是“Network To ASCII”。“toa”这个后缀在 C 库中有个类似的朋友，叫做 `atoi()`，它会将 ASCII 字符串转换为整数）。

`inet_aton()` 函数则相反，它将点分数字字符串转换为 `in_addr_t`（也就是 `struct in_addr` 中 `s_addr` 字段的类型）。

最后，`inet_addr()` 函数是一个比较老的函数，它做的事情基本上与 `inet_aton()` 相同。理论上它已经弃用，不过你会经常看到它，而且就算你使用它，警察也不会来抓你。

## 返回值

如果地址有效，`inet_aton()` 会返回非零；如果地址无效，则返回零。

`inet_ntoa()` 会返回存放在静态缓冲区中的点分数字字符串，每次调用该函数时，它都会被覆盖。

`inet_addr()` 会以 `in_addr_t` 返回该地址，如果有错误，则返回 `-1`。（如果你试着转换字符串“`255.255.255.255`”，结果也是一样的，而它是一个有效的 IP 地址。这就是为什么 `inet_aton()` 比较好。）

## 示例

```c
struct sockaddr_in antelope;
char *some_addr;

inet_aton("10.0.0.1", &antelope.sin_addr); // 将 IP 存入 antelope

some_addr = inet_ntoa(antelope.sin_addr); // 返回 IP
printf("%s\n", some_addr); // 打印出 "10.0.0.1"

// 而这个调用与上面的 inet_aton() 调用相同：
antelope.sin_addr.s_addr = inet_addr("10.0.0.1");
```

## 参考

[`inet_ntop()`](inetntop_-_inetpton.md)、[`inet_pton()`](inetntop_-_inetpton.md)、[`gethostbyname()`](gethostbyname-_gethostbyaddr.md)、[`gethostbyaddr()`](gethostbyname-_gethostbyaddr.md)
