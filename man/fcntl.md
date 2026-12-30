# 9.11. fcntl()

控制 socket 描述符

## 函数原型

```c
#include <sys/unistd.h>
#include <sys/fcntl.h>

int fcntl(int s, int cmd, long arg);
```

## 说明

这个函数通常用来进行文件锁定以及其它与文件有关的事情，不过它也有几个与 socket 有关的功能，你可能偶尔会看到或用到。

参数 `s` 是你想要操作的 socket 描述符，`cmd` 应该设置为 `F_SETFL`，而 `arg` 可以是下列其中一个命令。（如我所说，`fcntl()` 能做的比我在这里讲的还要多，不过我会尽量只谈 socket。）

| `cmd`        | 说明                                                                                                   |
| ------------ | ---------------------------------------------------------------------------------------------------- |
| `O_NONBLOCK` | 将 socket 设置为非阻塞。细节请见[阻塞](../advanced_tech/blockingff08_zu_sai_ff09.md)一节。                                                              |
| `O_ASYNC`    | 将 socket 设置为进行异步 I/O。当 socket 上有数据可以 `recv()` 时，会触发 `SIGIO` 信号。这很少见，而且超出了本教程的范围。我认为它只在某些系统上可用。 |

## 返回值

成功时返回零，错误时返回 `-1`（并设置相应的 `errno`）。

`fcntl()` 系统调用的不同用法，其实有不同的返回值，不过我没有在这里介绍它们，因为它们与 socket 无关。更多信息请见你本地的 `fcntl()` man 手册。

## 示例

```c
int s = socket(PF_INET, SOCK_STREAM, 0);

fcntl(s, F_SETFL, O_NONBLOCK);  // 设置为非阻塞
fcntl(s, F_SETFL, O_ASYNC);     // 设置为异步 I/O
```

## 参考

[阻塞（Blocking）](../advanced_tech/blockingff08_zu_sai_ff09.md)、[`send()`](send-_sendto.md)
