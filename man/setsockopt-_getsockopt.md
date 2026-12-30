# 9.20. setsockopt(), getsockopt()

为 socket 设置各种选项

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

Sockets 是相当容易配置的野兽。事实上，它们可以配置的东西实在太多，我甚至不打算在这里全部介绍。反正它大概也与系统有关。不过我会谈谈基础的部分。

很明显，这些函数会取得与设置 socket 上的某些选项。在 Linux 机器上，所有关于 socket 的信息都在第 7 节的 socket man 手册中。（输入“`man 7 socket`”就可以取得所有这些好东西。）

至于参数，`s` 是你要操作的 socket，level 应该设置为 `SOL_SOCKET`。然后你将 `optname` 设置为你感兴趣的名称。同样地，所有的选项请见你的 man 手册，不过这里有一些最好玩的：

| `optname`         | 说明                                                                                                                  |
| ----------------- | ------------------------------------------------------------------------------------------------------------------- |
| `SO_BINDTODEVICE` | 将这个 socket 绑定到像 `eth0` 这样的符号设备名称，而不是使用 `bind()` 将它绑定到 IP 地址。在 Unix 下输入 `ifconfig` 命令，可以看到设备名称。                        |
| `SO_REUSEADDR`    | 允许其它 sockets `bind()` 到这个端口，除非已经有一个活动中的监听 socket 绑定到该端口。当你的服务器崩溃后，你试着重新启动它时，这可以让你避开那些“Address already in use”错误信息。 |
| `SO_BROADCAST`    | 允许 UDP datagram（`SOCK_DGRAM`）sockets 传送与接收，发往或来自广播地址的数据包。对 TCP stream sockets 没有任何作用，*完全没有*！！哈哈哈！                    |

至于 `optval` 参数，它通常是一个指向 `int` 的指针，表示相关的值。对于布尔值，零是假，非零是真。这是绝对的事实，除非在你的系统上不一样。如果没有要传入的参数，`optval` 可以是 `NULL`。

最后一个参数 `optlen` 应该设置为 `optval` 的长度，大概是 `sizeof(int)`，不过会依选项而有所不同。要注意的是，在 `getsockopt()` 的情况下，它是一个指向 `socklen_t` 的指针，指定了可以存入 `optval` 的对象的最大大小（以避免缓冲区溢出）。而 `getsockopt()` 会修改 `optlen` 的值，用来反映实际设置的字节数。

**警告**：在某些系统上（特别是 Sun 与 Windows），该选项可以是 `char` 而不是 `int`，并且设置为，例如，字符值 `'1'`，而不是 `int` 值 `1`。同样地，更多信息请用“`man setsockopt`”与“`man 7 socket`”查看你自己的 man 手册！

## 返回值

成功时返回零，错误时返回 `-1`（并设置相应的 `errno`）。

## 示例

```c
int optval;
int optlen;
char *optval2;

// 将 socket 的 SO_REUSEADDR 设置为 true（1）：
optval = 1;
setsockopt(s1, SOL_SOCKET, SO_REUSEADDR, &optval, sizeof optval);

// 将 socket 绑定到设备名称（不一定能在所有系统上运作）：
optval2 = "eth1"; // 长度为 4 字节，所以下面是 4：
setsockopt(s2, SOL_SOCKET, SO_BINDTODEVICE, optval2, 4);

// 看看 SO_BROADCAST 标志是否已设置：
getsockopt(s3, SOL_SOCKET, SO_BROADCAST, &optval, &optlen);
if (optval != 0) {
    print("SO_BROADCAST enabled on s3!\n");
}
```

## 参考

[`fcntl()`](fcntl.md)
