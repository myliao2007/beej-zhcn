# socket()

配置一个 socket descriptor

## 函数原型

```c
#include <sys/types.h>
#include <sys/socket.h>

int socket(int domain, int type, int protocol);
```

## 说明

返回一个新的 socket descriptor，这通常是写 socket 程序用到的第一个调用，而你可以将这个 socket descriptor 用在后续的 listen()、bind()、accept() 或各种其它的函数。

一般的用法是从调用 getaddrinfo() 取得的参数值，如同下列示例所示，但是若你有意愿，你也可以手动填写。

* domain    domain 说明你有兴趣的 socket 类型。相信我，这可以是很广泛的东西，只是因为我们这边谈的是 socket，所以这里只会用到 IPv4 的 PF\_INET 及 IPv6 的 PF\_INET6。
* type    还有，type 参数可以是各种东西，不过你大概只会用到可靠 TCP socket 的 SOCK\_STREAM（send(), recv()）或者不可靠快速 UDP socket 之 SOCK\_DGRAM（sendto(), recvfrom()）（另一个有趣的 socket type 是 SOCK\_RAW，这个可以用来手动建构数据包表头，它超酷的！）
* protocol    最后，protocol 参数指定在特定的 socket type 要用的 protocol（通信协议），正如我所说的，比如：SOCK\_STREAM 使用 TCP。你很好命，在使用 SOCK\_STREAM 或 SOCK\_DGRAM 时，你可以直接将 protocol 设置为 0，这样它会自动使用适合的 protocol，要不然你可以用 getprotobyname() 查询适合的协议编号（protocol number）。

## 返回值

返回之后调用要用的新 socket descriptor，错误时返回 -1（并设置相对应的 errno）

## 示例

```c
struct addrinfo hints, *res;
int sockfd;

// 首先，使用 getaddrinfo() 载入地址结构：

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;     // AF_INET、AF_INET6 或 AF_UNSPEC
hints.ai_socktype = SOCK_STREAM; // SOCK_STREAM 或 SOCK_DGRAM

getaddrinfo("www.example.com", "3490", &hints, &res);

// 使用 getaddrinfo() 取得的信息来建立 socket
sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
```

## 参考

accept(), bind(), getaddrinfo(), listen()
