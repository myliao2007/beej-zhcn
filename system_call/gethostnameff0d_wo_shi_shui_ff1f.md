# 5.11. gethostname()——我是谁？

比 `getpeername()` 更简单的函数是 `gethostname()`。它会返回运行你程序的电脑名称。之后可以将这个名称用在前面的 `getaddrinfo()`，来确定你本地机器的 IP 地址。

还有什么比这更有趣的？我可以想到一些事情，不过它们跟 socket 编程无关。总之，函数原型如下：

```c
#include <unistd.h>

int gethostname(char *hostname, size_t size);
```

参数很简单：`hostname` 是一个指向字符数组的指针，函数返回时它会存放主机名，而 `size` 是 `hostname` 数组以字节为单位的长度。

函数在成功时返回 `0`，在错误时返回 `-1`，并一样设置 `errno`。
