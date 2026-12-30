# 9.19. select()

检查 socket 描述符是否就绪可读／可写

## 函数原型

```c
#include <sys/select.h>

int select(int n, fd_set *readfds, fd_set *writefds,
           fd_set *exceptfds, struct timeval *timeout);

FD_SET(int fd, fd_set *set);
FD_CLR(int fd, fd_set *set);
FD_ISSET(int fd, fd_set *set);
FD_ZERO(fd_set *set);
```

## 说明

`select()` 函数让你可以同时检查多个 sockets，看它们是否有数据等着被 `recv()`，或者你是否可以对它们 `send()` 数据而不会阻塞，或者是否有某些异常发生。

你使用上面像 `FD_SET()` 这样的宏，填入你的 socket 描述符集合。有了集合之后，你将它作为下列其中一个参数传入函数：如果你想要知道集合中的任何 socket 何时可以 `recv()` 数据，就用 `readfds`；如果想知道任何 socket 是否可以 `send()` 数据，就用 `writefds`；如果你需要知道任何 socket 何时发生异常（错误），就用 `exceptfds`。如果你对那些类型的事件不感兴趣，这些参数中的任何一个或全部都可以是 `NULL`。在 `select()` 返回之后，集合中的值会被更改，用来显示哪些就绪可读或可写，以及哪些有异常。

第一个参数 `n` 是编号最大的 socket 描述符（它们只是 `int`，还记得吗？）加一。

最后是末尾的 `struct timeval` `timeout`，它让你可以告诉 `select()` 要检查这些集合多久。它会在超时之后，或者在事件发生时返回，以先发生者为准。`struct timeval` 有两个字段：`tv_sec` 是秒数，再加上 `tv_usec`，也就是微秒数（一秒有 1,000,000 微秒）。

辅助的宏会做下列事情：

| 宏                                | 说明                          |
| -------------------------------- | --------------------------- |
| `FD_SET(int fd, fd_set *set);`   | 将 `fd` 加入 `set`。             |
| `FD_CLR(int fd, fd_set *set);`   | 将 `fd` 从 `set` 中移除。          |
| `FD_ISSET(int fd, fd_set *set);` | 如果 `fd` 在 `set` 中，就返回 true。 |
| `FD_ZERO(fd_set *set);`          | 清除 `set` 中的所有项目。            |

给 Linux 用户的提醒：Linux 的 `select()` 可能会返回“就绪可读”，但其实并没有真的就绪可读，因而导致后续的 `read()` 调用阻塞。你可以在接收的 socket 上设置 `O_NONBLOCK` 标志，让它以 `EWOULDBLOCK` 报错，然后在发生这个错误时忽略它，来绕过这个 bug。关于将 socket 设置为非阻塞的更多信息，请见 [`fcntl()` 的 man 手册](fcntl.md)。

## 返回值

成功时返回集合中的描述符数量，如果超时则返回 `0`，错误时返回 `-1`（并设置相应的 `errno`）。此外，集合会被修改，用来显示哪些 sockets 已经就绪。

## 示例

```c
int s1, s2, n;
fd_set readfds;
struct timeval tv;
char buf1[256], buf2[256];

// 假设此时我们已经将两者都连接到服务器
//s1 = socket(...);
//s2 = socket(...);
//connect(s1, ...)...
//connect(s2, ...)...

// 事先清空集合
FD_ZERO(&readfds);

// 将我们的描述符加入集合
FD_SET(s1, &readfds);
FD_SET(s2, &readfds);

// 因为 s2 是第二个取得的，所以它“比较大”，我们用它
// 作为 select() 的 n 参数
n = s2 + 1;

// 一直等到任一个 socket 有数据可以 recv()
// （10.5 秒超时）
tv.tv_sec = 10;
tv.tv_usec = 500000;
rv = select(n, &readfds, NULL, NULL, &tv);

if (rv == -1) {
    perror("select"); // select() 发生错误
} else if (rv == 0) {
    printf("Timeout occurred! No data after 10.5 seconds.\n");
} else {
    // 其中一个或两个描述符有数据
    if (FD_ISSET(s1, &readfds)) {
        recv(s1, buf1, sizeof buf1, 0);
    }
    if (FD_ISSET(s2, &readfds)) {
        recv(s2, buf2, sizeof buf2, 0);
    }
}
```

## 参考

[`poll()`](poll.md)
