# shutdown()

停止对 socket 继续传送与接收

## 函数原型

```c
#include <sys/socket.h>

int shutdown(int s, int how);
```

## 说明

如果我不需要再对 socket 进行传送（send()），但是我仍然想要接收（recv()）socket 的数据，反之亦然，那我该怎么做呢？

当你使用 close() 关闭 socket descriptor 时，它会将 socket 的传送与接收两端都关闭，并且释放 socket descriptor。若你只想要关闭其中一端，你就可以使用 shutdown() call。

在这些参数中，s 显然是你想要进行动作的 socket，而要进行什么样的动作，则要由 how 参数指定。要如何使用 SHUT\_RD 来关闭接收，SHUT\_WR 以关闭传送，或者 SHUT\_RDWR 将收送功能都关闭。

要注意 shutdown() 并没有释放 socket descriptor，所以即使 socket 已经整个 shutdown 了，最终仍然得通过 close() 关闭 socket。

这是蛮少用的 system call。

## 返回值

成功时返回零，或者错误时返回 -1（并设置相对应的 errno）。

## 示例

```c
int s = socket(PF_INET, SOCK_STREAM, 0);

// ...在这里进行一些 send() 与工作...

// 而现在我们已经完成该做的事情，不再需要传送了：
shutdown(s, SHUT_WR);
```

## 参考

close()
