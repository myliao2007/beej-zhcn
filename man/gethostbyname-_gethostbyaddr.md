# gethostbyname(), gethostbyaddr()

取得 hostname 的 IP address for a hostname，反之亦然

## 函数原型

```c
#include <sys/socket.h>
#include <netdb.h>

struct hostent *gethostbyname(const char *name); // 不建议使用！
struct hostent *gethostbyaddr(const char *addr, int len, int type);
```

## 说明

请注意：这两个函数已经由 getaddrinfo() 与 getnameinfo() 取而代之！实际上，gethostbyname() 无法在 IPv6 中正常运作。

这些函数可以转换 host names 与 IP addresses。例如：你可以用 gethostbyname() 取得 " 其 IP addresses，并存储在 struct in\_addr。

反之，如果你有一个 struct in\_addr 或 struct in6\_addr，你可以用 gethostbyaddr() 取回 hostname。gethostbyaddr() 与 IPv6 兼容，但是你应该使用新的 getnameinfo() 取代之。

（如果你有一个字符串是句点与数字组成的格式，你想要查询它的 hostname，你在使用 getaddrinfo() 时最好要搭配 AI\_CANONNAME flag）。

gethostbyname() 接收一个类似 "www.yahoo.com" 的字符串，然后返回一个 struct hostent，里面包含几万吨的数据，包括了 IP address（其它的信息是官方的 host name、一连串的别名、地址类型、地址长度、以及地址清单。这是个通用的数据结构，在特定的用途上也很易于使用）。

在 gethostbyaddr() 代入一个 struct in\_addr 或 struct in6\_addr，然后就会提供你一个相对应的 host name（如果有），因此，它是 gethostbyname() 的相反式。至于参数，addr 是一个 char\*，你实际上想要用一个指向 struct in\_addr 的指针传递；len 应是 sizeof(struct in\_addr)，而 type 应为 AF\_INET。所以这个 struct hostent 会带回什么呢？它有许多字段，包含 host 的相关信息。

char _h\_name 真正的 real canonical host name。 char **h\_aliases 一连串的别名，可以用数组访问—最后一个元素（element）是 NULL。 int h\_addrtype address type 的答案，这个在我们的用途应该是 AF\_INET。 int length address 的长度（以 byte 为单位），这个在 IP (version 4) address 是 4。 char** h\_addr\_list 这个主机的 IP addresses 清单。虽然这是个 char\*\*，不过实际上是 struct in\_addr_s 所伪装的数组，最后一个元素是 NULL。 h\_addr 为 h\_addr\_list\[0] 所定义的通用别名，如果你只是想要任意一个旧有的 IP addres，就用这个字段吧。（耶，它们可以大于一个）。

## 返回值

成功时返回指向 struct hostent 结果的指针，错误时返回 NULL。

跟你平常使用的错误报告工具不同，也不是一般的 perror()，这些函数在 h\_errno 变量中有同样的结果，可以使用 herror() 或 hstrerror() 函数印出来，这些函数运作的方式类似你常用的典型 errnor、perror() 及 strerror() 函数。

## 示例

```c
// 不建议使用这个方式取得 host name
// 建议使用 getaddrinfo()！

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

  if ((he = gethostbyname(argv[1])) == NULL) { // 取得 host 信息
    herror("gethostbyname");
    return 2;
  }

  // 印出关于这个 host 的信息：
  printf("Official name is: %s\n", he->h_name);
  printf(" IP addresses: ");
  addr_list = (struct in_addr **)he->h_addr_list;
  for(i = 0; addr_list[i] != NULL; i++) {
    printf("%s ", inet_ntoa(*addr_list[i]));
  }
  printf("\n");

  return 0;
}
// 这个方法已经被 getnameinfo() 取代了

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

getaddrinfo(), getnameinfo(), gethostname(), errno, perror(), strerror(), struct in\_addr
