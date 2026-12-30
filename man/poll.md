# 9.17. poll()

同时检测多个 sockets 上的事件

## 函数原型

```c
#include <sys/poll.h>

int poll(struct pollfd *ufds, unsigned int nfds, int timeout);
```

## 说明

这个函数与 `select()` 非常类似，它们都会监视一组文件描述符上的事件，例如有进来的数据可以 `recv()`、socket 可以 `send()` 数据、有带外（out-of-band）数据可以 `recv()`、错误等。

基本的概念是，你在 `ufds` 中传入一个由 `nfds` 个 `struct pollfd` 组成的数组，以及以毫秒为单位的超时时间（一秒有 1000 毫秒）。如果你想要永远等待，`timeout` 可以是负数。如果在超时之前，任何一个 socket 描述符上都没有发生事件，`poll()` 就会返回。

`struct pollfd` 数组中的每个元素代表一个 socket 描述符，并包含下列字段：

```c
struct pollfd {
    int fd;         // socket 描述符
    short events;   // 我们感兴趣的事件位图
    short revents;  // 返回后，已发生的事件位图
};
```

在调用 `poll()` 之前，将 socket 描述符填入 `fd`（如果你将 `fd` 设置为负数，这个 `struct pollfd` 就会被忽略，而它的 `revents` 字段会设置为零），然后将下列的宏进行按位或，组成 `events` 字段：

| 宏         | 说明                                     |
| --------- | -------------------------------------- |
| `POLLIN`  | 当这个 socket 有数据可以 `recv()` 时通知我。        |
| `POLLOUT` | 当我可以对这个 socket `send()` 数据而不会阻塞时通知我。 |
| `POLLPRI` | 当这个 socket 有带外数据可以 `recv()` 时通知我。      |

当 `poll()` 调用返回时，`revents` 字段会由上面字段的按位或组成，告诉你哪些描述符确实发生了该事件。此外，还可能会出现这些其它的字段：

| 宏          | 说明                                      |
| ---------- | --------------------------------------- |
| `POLLERR`  | 这个 socket 发生了错误。                       |
| `POLLHUP`  | 连接的远程那边已挂断。                            |
| `POLLNVAL` | socket 描述符 `fd` 有问题，也许它没有初始化？ |

## 返回值

返回 `ufds` 数组中有事件发生的元素数量；如果发生超时，它可以是零。错误时也会返回 `-1`（并设置相应的 `errno`）。

## 示例

```c
int s1, s2;
int rv;
char buf1[256], buf2[256];
struct pollfd ufds[2];

s1 = socket(PF_INET, SOCK_STREAM, 0);
s2 = socket(PF_INET, SOCK_STREAM, 0);

// 假设此时我们已经将两者都连接到服务器
//connect(s1, ...)...
//connect(s2, ...)...

// 设置文件描述符数组。
//
// 在这个示例中，我们想要知道何时有一般数据或
// 带外（OOB）数据就绪，可以 recv()……

ufds[0].fd = s1;
ufds[0].events = POLLIN | POLLPRI; // 检查一般数据或带外数据

ufds[1].fd = s2;
ufds[1].events = POLLIN; // 只检查一般数据

// 等待 sockets 上的事件，3.5 秒超时
rv = poll(ufds, 2, 3500);

if (rv == -1) {
    perror("poll"); // poll() 发生错误
} else if (rv == 0) {
    printf("Timeout occurred! No data after 3.5 seconds.\n");
} else {
    // 检查 s1 上的事件：
    if (ufds[0].revents & POLLIN) {
        recv(s1, buf1, sizeof buf1, 0); // 接收一般数据
    }
    if (ufds[0].revents & POLLPRI) {
        recv(s1, buf1, sizeof buf1, MSG_OOB); // 带外数据
    }

    // 检查 s2 上的事件：
    if (ufds[1].revents & POLLIN) {
        recv(s1, buf2, sizeof buf2, 0);
    }
}
```

## 参考

[`select()`](select.md)
