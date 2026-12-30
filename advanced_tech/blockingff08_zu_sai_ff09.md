# 7.1. Blocking（阻塞）

阻塞（blocking）。你听过它，不过它到底是什么鬼东西？简而言之，“阻塞”就是“睡眠”（sleep）的技术行话。你可能有注意到，当你运行前面的 `listener` 时，它只是待在那里，直到有数据包抵达。实际上是它调用了 `recvfrom()`，而那时没有数据，所以 `recvfrom()` 就“阻塞”了（也就是睡在那里），直到有数据抵达。

很多函数都会阻塞。`accept()` 会阻塞，所有的 `recv()` 类函数都会阻塞。它们之所以能这么做，是因为它们被允许这么做。当你一开始用 `socket()` 创建 socket 描述符时，内核会将它设置为阻塞。若你不想要 socket 阻塞，就必须调用 `fcntl()`：

```c
#include <unistd.h>
#include <fcntl.h>
.
.
.
sockfd = socket(PF_INET, SOCK_STREAM, 0);
fcntl(sockfd, F_SETFL, O_NONBLOCK);
.
.
.
```

将 socket 设置为非阻塞（non-blocking）之后，你就能有效地“轮询”（poll）这个 socket 来取得信息。如果你试着读取一个非阻塞的 socket，而那时没有数据，它不能阻塞，所以会返回 `-1`，并将 `errno` 设置为 `EAGAIN` 或 `EWOULDBLOCK`。

（等等，它可能返回 `EAGAIN` *或* `EWOULDBLOCK`？那你要检查哪一个？规范其实没有规定你的系统会返回哪一个，所以为了可移植性，两个都要检查。）

然而，一般来说，这种轮询是个坏主意。如果你让程序忙着等待（busy-wait）socket 上的数据，就会疯狂地消耗 CPU 时间。要检查是否有数据等着被读取，比较优雅的解法是下一节的 `poll()`。
