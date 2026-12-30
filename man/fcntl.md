# fcntl()

控制 socket descriptors

## 函数原型

```c
#include <sys/unistd.h>
#include <sys/fcntl.h>

int fcntl(int s, int cmd, long arg);
```

## 说明

这个函数通常用来进行文件锁定与其它文件导向的用途，但是它也有几个与 socket 相关的功能，你之后可能会用的到。

参数 s 是 你想要控制的 socket descriptor，而 cmd 应该要设置为 F\_SETFL，至于 arg 可以是下列任一个指令（如我所述，参数比我这边介绍的还要多，但是我只会探讨与 socket 相关的部分）。

* O\_NONBLOCK    将 socket 设置为 non-blocking，细节请参考 blocking 章节。
* O\_ASYNC     将 socket 设置为非同步 I/O（asynchronous I/O），当 socket 上的数据就绪可收时，会触发 SIGIO 信号。这几乎不会遇到，并且在本书的讨论范围之外，而我认为这只会在某些系统上出现。

## 返回值

成功时返回零，错误时返回 -1（并设置相对应的 errno）

fcntl() system call 依据不同的用法会有不同的返回值，但是我在这里不会全部涵盖，因为有些与 socket 无关，细节请参考 fcntl() 的 man 手册。

## 示例

```c
int s = socket(PF_INET, SOCK_STREAM, 0);

fcntl(s, F_SETFL, O_NONBLOCK);  // 设置为非阻塞（non-blocking）
fcntl(s, F_SETFL, O_ASYNC);     // 设置为非同步 I/O
```

## 参考

Blocking, send()
