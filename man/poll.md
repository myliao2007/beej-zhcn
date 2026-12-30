# poll()

同时对多个 socket 进行事件测试

## 函数原型

```c
#include <sys/poll.h>

int poll(struct pollfd *ufds, unsigned int nfds, int timeout);
```

## 说明

这个函数非常类似 select()，它们两者都监看整组 file descriptor 的事件，比如进入的数据是就绪可收（ready to recv()）、socket 是就绪可送（ready to send()） 数据、out-of-band 数据是就绪可收（ready to recv()）、错误等。

基本的想法是，你通过 ufds 传递一个有 nfds 个 struct pollfd 的数组，并以毫秒（millisecond）为单位设置 timeout 时间（一秒有 1,000 毫秒），若数组中的每个 socket descriptor 都没有事件发生时，则随著 timeout 时间耗尽，poll() 就会返回。如果你不需要 timeout，要让 poll() 一直等待，那么可以将 timeout 设置为负值。

数组中的每个 struct pollfd 元素（element）表示一个 socket descriptor，且包含了下列的字段：

```c
struct pollfd {
    int fd;         // the socket descriptor
    short events;   // bitmap of events we're interested in
    short revents;  // when poll() returns, bitmap of events that occurred
};
```

在调用 poll() 以前，将 fd 带入 socket descriptor 的值（若你将 fd 设置为负值，这个 struct pollfd 就会被忽略掉，并且将它的 revents 字段设置为零），接著用 OR 位运算下列的 macros（宏）以建构 events 字段：

* POLLIN          当这个 socket 上的数据已经就绪可以收（recv()）时，通知（alert）我。
* POLLOUT         当我可以送（send()）数据到这个 socket 而不会 blocking 时，通知我。
*   POLLPRI         当 out-of-band data 就绪可收时，通知我。

    一旦 poll() call 返回时，会通过对上述字段进行 OR 位运算来建构 revents 字段，以告诉你哪些 descriptor 目前已经有事件发生，此外，其它的字段可能会保持原值：
* POLLERR         在这个 socket 上已经发生错误
* POLLHUP         远程连接已经断线。
* POLLNVAL        fd socket descriptor 有点问题，或许是因为没有初始化？

## 返回值

返回 ufds 数组中，有事件发生的元素（element）数量；如果发生 timeout 时，这个值会是零。错误时会返回 -1（并设置相对应的 errno）。

## 示例

```c
int s1, s2;
int rv;
char buf1[256], buf2[256];
struct pollfd ufds[2];

s1 = socket(PF_INET, SOCK_STREAM, 0);
s2 = socket(PF_INET, SOCK_STREAM, 0);

// 假设此时我们已经都连接到 server 了
//connect(s1, ...)...
//connect(s2, ...)...

// 设置 file descriptors 数组
//
// 在此例中，我们想要知道何时有就绪的一般数据或 out-of-band（频外）数据要收
// 

ufds[0].fd = s1;
ufds[0].events = POLLIN | POLLPRI; // 要检查是一般数据或 out-of-band 数据

ufds[1] = s2;
ufds[1].events = POLLIN; // 只检查一般的数据

// 等待 sockets 上的事件，timeout 时间是 3.5 秒
rv = poll(ufds, 2, 3500);

if (rv == -1) {
    perror("poll"); // poll() 时发生错误
} else if (rv == 0) {
    printf("Timeout occurred!  No data after 3.5 seconds.\n");
} else {
    // 检查 s1 上的事件：
    if (ufds[0].revents & POLLIN) {
        recv(s1, buf1, sizeof buf1, 0); // 接收一般的数据
    }
    if (ufds[0].revents & POLLPRI) {
        recv(s1, buf1, sizeof buf1, MSG_OOB); // out-of-band 数据
    }

    // 检查 s2 上的事件：
    if (ufds[1].revents & POLLIN) {
        recv(s2, buf2, sizeof buf2, 0);
    }
}
```

## 参考

select()
