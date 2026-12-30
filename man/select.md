# select()

检查 sockets descriptors 是否就绪可读或可写

## 函数原型

```c
#include <sys/select.h>

int select(int n, fd_set *readfds, fd_set *writefds, fd_set *exceptfds,
           struct timeval *timeout);

FD_SET(int fd, fd_set *set);
FD_CLR(int fd, fd_set *set);
FD_ISSET(int fd, fd_set *set);
FD_ZERO(fd_set *set);
```

## 说明

select() 函数让你可以同步检查多个 sockets，检查它们是否有数据需要接收，或者是否你可以送出数据而不会发生 blocking，或者是否有例外发生。

你可以使用如上述的 FD\_SET() macros（宏）来调整 socket descriptors set。

如果你想要知道 set 上的哪些 sockets 有数据可以接收（就绪可读），则将这个 set 放在 readfds 参数；

如果你想要知道 set 上的哪些 sockets 有数据可以传送（就绪可写），则将这个 set 放在 writefds 参数；

若你想知道哪些 sockets 有例外（错误）发生，则可以将 set 摆在 exceptfds 参数。

没兴趣知道的事件可以将 select() 相对应的参数设置为 NULL。

在 select() 返回之后，这些 sets 的值会改变，用以标示哪些 sockets 是就绪可读、可写，及有例外发生等事件。

第一个参数 n 的值是最大的那个 socket descriptor 数值在加上 1。

最后，struct timeval 可以设置 timeout 的时间，用来告诉 select() 要等待多久的时间。 select() 会在有任何事件发生或 timeout 之后返回。struct timeval 有两个字段：tv\_sec 设置秒（second）、tv\_usec 设置微秒（microsecond）（一秒钟有 1,000,000 微秒）。

用到的 macros 功能如下：

* FD\_SET(int fd, fd\_set \*set); 将 fd 新增至 set。
* FD\_CLR(int fd, fd\_set \*set); 从 set 中移除 fd。
* FD\_ISSET(int fd, fd\_set \*set); 若 fd 在 set 中则返回 true。
* FD\_ZERO(fd\_set \*set); 将 set 清为零。

## 返回值

成功时返回 set 中的 descriptors 数量，若发生 timeout 时返回 0，错误时返回 -1（并设置相对应的 errno），还有，sets 会被改过，用以表示哪几个 sockets 是已经就绪的。

## 示例

```c
int s1, s2, n;
fd_set readfds;
struct timeval tv;
char buf1[256], buf2[256];

// 假装我们此时已经都连接到 server 了
//s1 = socket(...);
//s2 = socket(...);
//connect(s1, ...)...
//connect(s2, ...)...

// 事先清除 set
FD_ZERO(&readfds);

// 将我们的 descriptors 新增到 set
FD_SET(s1, &readfds);
FD_SET(s2, &readfds);

// 因为 s2 是后来才取得的，所以它的数值会＂比较大＂，所以我们用它作为 select() 中的 n 参数

n = s2 + 1;

// 在 timeout 以前会一直等待，看是否已经有数据可以接收的 socket（timeout 时间是 10.5 秒）
tv.tv_sec = 10;
tv.tv_usec = 500000;
rv = select(n, &readfds, NULL, NULL, &tv);

if (rv == -1) {
    perror("select"); // select() 发生错误
} else if (rv == 0) {
    printf("Timeout occurred!  No data after 10.5 seconds.\n");
} else {
    // 至少一个 descriptor(s) 有数据
    if (FD_ISSET(s1, &readfds)) {
        recv(s1, buf1, sizeof buf1, 0);
    }
    if (FD_ISSET(s2, &readfds)) {
        recv(s2, buf2, sizeof buf2, 0);
    }
}
```

## 参考

poll()
