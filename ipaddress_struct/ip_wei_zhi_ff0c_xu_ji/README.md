# 3.4. IP 地址，Part II

还好你运气不错，有一堆函数能让你处理 IP 地址，不需要自己手动计算，再用 `<<` 运算符把它们塞进 `long` 里。

首先，假设你有一个 `struct sockaddr_in ina`，而且你有一个 IP 地址“`10.12.110.57`”或“`2001:db8:63b3:1::3490`”要存储进去。你要用的函数是 `inet_pton()`，它可以将点分数字表示法的 IP 地址，依照你指定的 `AF_INET` 或 `AF_INET6`，转换为 `struct in_addr` 或 `struct in6_addr`。（“`pton`”的意思是“presentation to network”，如果“printable to network”比较好记，你也可以这么称呼它。）IPv4 与 IPv6 的转换方式如下：

```c
struct sockaddr_in sa;   // IPv4
struct sockaddr_in6 sa6; // IPv6

inet_pton(AF_INET, "10.12.110.57", &(sa.sin_addr));
inet_pton(AF_INET6, "2001:db8:63b3:1::3490", &(sa6.sin6_addr));
```

（小记：以前的老方法是使用名为 `inet_addr()` 的函数或另一个名为 `inet_aton()` 的函数；这些现在都已经过时了，而且不适用于 IPv6。）

目前上述的代码片段还不是很健壮，因为没有错误检查。你看，`inet_pton()` 在错误时会返回 `-1`，而若地址格式有问题，则会返回 0。所以在使用之前，要检查并确认结果大于 0！

好了，现在你可以将字符串形式的 IP 地址转换为它们的二进制表示。那反过来呢？如果你有一个 `struct in_addr`，而你想要以点分数字表示法将它打印出来呢？（或者你有一个 `struct in6_addr`，而你想要以，呃，“十六进制与冒号”的表示法打印出来。）在这个情况下，你需要使用 `inet_ntop()` 函数（“ntop”意思是“network to presentation”，如果“network to printable”比较好记，你也可以这么称呼它），像是这样：

```c
// IPv4：

char ip4[INET_ADDRSTRLEN];  // 存放 IPv4 字符串的空间
struct sockaddr_in sa;      // 假设这里已经填好了内容

inet_ntop(AF_INET, &(sa.sin_addr), ip4, INET_ADDRSTRLEN);

printf("The IPv4 address is: %s\n", ip4);


// IPv6：

char ip6[INET6_ADDRSTRLEN]; // 存放 IPv6 字符串的空间
struct sockaddr_in6 sa6;    // 假设这里已经填好了内容

inet_ntop(AF_INET6, &(sa6.sin6_addr), ip6, INET6_ADDRSTRLEN);

printf("The address is: %s\n", ip6);
```

当你调用它时，你要传入地址的类型（IPv4 或 IPv6）、该地址、一个指向用来存放结果的字符串的指针，以及该字符串的最大长度。（有两个宏可以很方便地表示存放最长的 IPv4 或 IPv6 地址所需的字符串大小：`INET_ADDRSTRLEN` 与 `INET6_ADDRSTRLEN`。）

（另一个小记，再次提一下以前的老方法：以前做这种转换的函数名为 `inet_ntoa()`。它也已经过时了，而且不适用于 IPv6。）

最后，这些函数只能用在数值形式的 IP 地址上，它们不会对“`www.example.com`”这样的主机名做任何 DNS 查询。你要使用 `getaddrinfo()` 来做这件事，后面会看到。
