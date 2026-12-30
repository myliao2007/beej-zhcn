# getnameinfo()

由 struct sockaddr 提供的信息查询主机名称（host name）及服务名称（service name）信息。

## 函数原型

```c
#include <sys/socket.h>
#include <netdb.h>

int getnameinfo(const struct sockaddr *sa, socklen_t salen,
                char *host, size_t hostlen,
                char *serv, size_t servlen, int flags);
```

## 说明

这个函数是 getaddrinfo() 的对比，将已填好的 struct sockaddr 代入这个函数，就可以查询 hostname 与 service。它取代了旧有的 gethostbyaddr() 与 getservbyport() 函数。

你必须将一个指向 struct sockaddr 的指针（实际上这个可能是你转型过的 struct sockaddr\_in 或 struct sockaddr\_in6 ）传递给 sa 参数，而这个 struct 的长度是 salen。

结果会将查到的 host name 与 service name 写入 host 与 serv 参数所指的区域空间里，当然，你必须用 hostlen 与 servlen 来指定这些缓冲区的最大长度。

最后，有几个你能传递的 flags（旗标），但是这里有两个好物。NI\_NOFQDN 会让 host 只包含 host name，而不是全部的 domain name（网域名称）；如果在 DNS 查询时无法找到 name 的时候，NI\_NAMEREQD 会让函数发生失败（如果你没有指定这个 flag，而又无法找到 name 时，那 getnameinfo() 就会改为将一个字符串版本的 IP address 放在 host 里面）。

同样地，完整的内容请参考你电脑上的 man 使用手册。

## 返回值

成功时返回零，或错误时返回非零。若返回值是非零，则可以将返回值传递给 gai\_strerror()，以取得我们可读的字符串，细节请参考 getaddrinfo 。

## 示例

```c
struct sockaddr_in6 sa; // 如果你想，也可以是 IPv4 
char host[1024];
char service[20];

// 假设 sa 充满了主机与 port 相关的信息 ...

getnameinfo(&sa, sizeof sa, host, sizeof host, service, sizeof service, 0);

printf(" host: %s\n", host); // 例如: "www.example.com"
printf("service: %s\n", service); // 例如: "http"
```

## 参考

getaddrinfo(), gethostbyaddr()
