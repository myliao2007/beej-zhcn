# 9.6. gethostname()

返回系统的名称

## 函数原型

```c
#include <sys/unistd.h>

int gethostname(char *name, size_t len);
```

## 说明

你的系统有一个名称。它们都有。跟我们一直在谈的其它网络东西比起来，这个比较偏向 Unix，不过它还是有它的用途。

例如，你可以取得你的主机名，然后调用 `gethostbyname()` 来找出你的 IP 地址。

`name` 参数应该指向一个用来存放主机名的缓冲区，而 `len` 是该缓冲区以字节为单位的大小。`gethostname()` 不会写超过缓冲区的结尾（它可能会返回错误，或者只是停止写入），而且如果缓冲区中有空间，它会以 `NUL` 结束该字符串。

## 返回值

成功时返回零，错误时返回 `-1`（并设置相应的 `errno`）。

## 示例

```c
char hostname[128];

gethostname(hostname, sizeof hostname);
printf("My hostname: %s\n", hostname);
```

## 参考

[`gethostbyname()`](gethostbyname-_gethostbyaddr.md)
