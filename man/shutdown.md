# 9.22. shutdown()

停止在 socket 上进行后续的传送与接收

## 函数原型

```c
#include <sys/socket.h>

int shutdown(int s, int how);
```

## 说明

够了！我受够了！不允许再在这个 socket 上 `send()` 了，但是我还是想要在上面 `recv()` 数据！或者反过来！我该怎么做呢？

当你 `close()` 一个 socket 描述符时，它会关闭 socket 读取与写入的两边，并释放该 socket 描述符。如果你只想要关闭其中一边，你可以使用这个 `shutdown()` 调用。

至于参数，`s` 显然就是你想要对它执行这个动作的 socket，而要执行什么动作，可以用 `how` 参数来指定。`how` 可以是 `SHUT_RD`，以避免后续的 `recv()`；可以是 `SHUT_WR`，以禁止后续的 `send()`；或者是 `SHUT_RDWR`，两者都禁止。

要注意的是，`shutdown()` 不会释放 socket 描述符，所以即使 socket 已经完全 shutdown 了，你最后还是必须 `close()` 它。

这是一个很少使用的系统调用。

## 返回值

成功时返回零，错误时返回 `-1`（并设置相应的 `errno`）。

## 示例

```c
int s = socket(PF_INET, SOCK_STREAM, 0);

// ……在这里做一些 send() 之类的事情……

// 既然我们已经完成了，就不再允许任何 send()：
shutdown(s, SHUT_WR);
```

## 参考

[`close()`](close.md)
