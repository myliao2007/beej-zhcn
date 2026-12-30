# inet\_ntoa(), inet\_aton(), inet\_addr

将 IP addresses 从句号与数字格式的字符串转换为 struct in\_addr，以及转换回来

## 函数原型

```c
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>

// 这些都不建议使用！请使用 inet_pton() 或 inet_ntop() 取代！

char *inet_ntoa(struct in_addr in);
int inet_aton(const char *cp, struct in_addr *inp);
in_addr_t inet_addr(const char *cp);
```

## 说明

因为这些函数无法处理 IPv6，所以建议不要使用！请使用 inet\_ntop() 或 inet\_pton() 来代替！将它们放上来的理由是因为还是可以在某些代码看到它们的踪迹。

这里的函数都是将 struct in\_addr（struct sockaddr\_in 的一部分）转换为句号与数字组成的字符串格式（例如："192.168.5.10"），反之亦然。如果你将一个 IP address 通过命令列或某种方式传递，这是将 struct in\_addr 提供给 connect() 最简单的方式，诸如此类。如果你需要更多权力，可以试试一些 DNS 用途的函数，比如： gethostbyname()，或者试著在你的国家发动政变。

inet\_ntoa() 函数将 network address 由 struct in\_addr 转换为句号与数字组成的字符串格式，依照过去的习惯，"ntoa" 里的 "n" 表示 network，而 "a" 表示 ASCII（所以这是 "network To ASCII" - "toa" 后缀类似它的好朋友，C 库的 atoi()，这是用来将 ASCII 字符串转换为整数 ）。

inet\_aton() 函数则是相反的功能，将句号与数字组成的字符串格式转换到 in\_addr\_t（这你 struct in\_addr 中 s\_addr 字段的类型）。

最后，inet\_addr() 是个旧函数，基本上与 inet\_aton() 是一样的东西，理论上不宜使用，但是你还是会很常遇到它，而且如果你用了，警察也不会来找你。

## 返回值

inet\_aton() 若 address 是合法的，则返回非零的值，而若地址是非法的，则返回零。

inet\_ntoa() 在 static 缓冲区中返回句点与数字格式的字符串，每次调用这个函数时都会覆盖缓冲区。

inet\_addr() 以 in\_addr\_t 返回 address，若发生错误时返回 -1（如果你试著转换一个合法的 IP address 字符串 "255.255.255.255"，也是会有同样的结果，这就是为什么 inet\_aton() 比较好了）。

## 示例

```c
struct sockaddr_in antelope;
char *some_addr;

inet_aton("10.0.0.1", &antelope.sin_addr); // 将 IP 存在 antelope

some_addr = inet_ntoa(antelope.sin_addr); // 返回 IP
printf("%s\n", some_addr); // 输出 "10.0.0.1"

// 而这个调用与上面的 inet_aton() call 相同:
antelope.sin_addr.s_addr = inet_addr("10.0.0.1");
```

## 参见

inet\_ntop(), inet\_pton(), gethostbyname(), gethostbyaddr()
