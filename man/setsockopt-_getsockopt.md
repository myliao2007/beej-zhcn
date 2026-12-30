# setsockopt(), getsockopt()

为 socket 设置多个选项

## 函数原型

```c
#include <sys/types.h>
#include <sys/socket.h>

int getsockopt(int s, int level, int optname, void *optval,
               socklen_t *optlen);
int setsockopt(int s, int level, int optname, const void *optval,
               socklen_t optlen);
```

## 说明

这里会讲些基础的 Sockets 设置。

很明显的，这些函数是用来取得 socket 的信息或设置 socket。在 Linux 系统上，全部的 socket 信息都在 man 使用手册第 7 节（输入 "man 7 socket" 就可以查看这些信息）。

至于参数，s 是想要设置的 socket， level 应该要设置为 SOL\_SOCKET，然后你可以将 optname 设置为你有兴趣的名称，再来，完整的参数请参考你的 man 使用手册，这边只会介绍比较好玩的那一部分：

* SO\_BINDTODEVICE    将这个 socket bind 到类似 eth0 名称的 symbolic device，而不是用 bind() 将 socket bind  到一个 IP address，在 Unix 底下输入 ifconfig 可以查看网络装置名称。
* SO\_REUSEADDR    除非已经有 listening socket 绑定到这个 port，不然可以允许其它的 sockets bind() 这个 port。这样可以让你在 server 当机之后，重新启动 server 时不会遇到 "Address already in use（地址已经在使用中）" 这个错误消息。
*   SO\_BROADCAST    让 UDP datagram (SOCK\_DGRAM) sockets 可以传送或接收数据包到广播地址（broadcast address）！

    至于 optval 参数，通常是个指向一个 int 类型变量的指针，若是 booleans，零为 false（假），而非零为 true（真）。除非在你的系统不一样，不然这是不争的事实。如果没有参数要传递，可以将 optval 设置为 NULL。

最后一个 optlen 参数是你用 getsockopt() 取得的，而你必须在 setsockopt() 时指定它，大小可能是 sizeof(int)。

警告：在一些系统上（特别是 Sun 与 Windows），所要设置的选项会是个字符，而不是 int，比如：是一个 '1' 的字符值，而不是 1 的整数值。还有，细节请参考你 man 使用手册，用 "man setsockopt" 以及 "man 7 socket"！

## 返回值

成功时返回零，或者错误时返回 -1（并设置相对应的 errno）。

## 示例

```c
int optval;
int optlen;
char *optval2;

// 表示对 socket 设置 SO_REUSEADDR(1) 是 true：
optval = 1;
setsockopt(s1, SOL_SOCKET, SO_REUSEADDR, &optval, sizeof optval);

// 将 socket 绑定（bind）到一个装置名称（可能不是每个系统都有效果）：
optval2 = "eth1"; // 4 bytes long, so 4, below:
setsockopt(s2, SOL_SOCKET, SO_BINDTODEVICE, optval2, 4);

// 检测是否有设置 SO_BROADCAST flag：
getsockopt(s3, SOL_SOCKET, SO_BROADCAST, &optval, &optlen);
if (optval != 0) {
    print("SO_BROADCAST enabled on s3!\n");
}
```

## 参考

fcntl()
