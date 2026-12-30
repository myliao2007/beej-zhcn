# 7.3. select()——同步 I/O 多路复用，老派作风

这个函数有点奇怪，不过它很好用。看看下面这个情况：你是一个服务器，而你想要监听进来的连接，同时继续从已经建立的连接读取数据。

你说，没问题，只要一个 `accept()` 加上几个 `recv()` 就好了。慢着，老兄！如果你在 `accept()` 调用时阻塞了怎么办？你要如何同时 `recv()` 数据呢？“那就使用非阻塞的 sockets！”不行！你不会想成为霸占 CPU 的人吧。那该怎么办？

`select()` 让你有能力同时监视多个 sockets。它会告诉你哪些已经就绪可读、哪些已经就绪可写，如果你真的想知道，还会告诉你哪些 sockets 发生了异常。

> *警告：`select()` 的可移植性虽然非常好，不过当连接数量非常庞大时，它会慢得可怕。在这种情况下，使用像 [libevent](https://libevent.org/) 这样的事件库会得到更好的性能，它会尝试使用你系统上可用的最快方法。*

好了，不啰嗦，下面是 `select()` 的函数原型：

```c
#include <sys/time.h>
#include <sys/types.h>
#include <unistd.h>

int select(int numfds, fd_set *readfds, fd_set *writefds,
           fd_set *exceptfds, struct timeval *timeout);
```

这个函数会监视文件描述符的“集合”（set）；具体来说，就是 `readfds`、`writefds` 与 `exceptfds`。如果你想要知道你是否能读取标准输入（standard input）以及某个 socket 描述符 `sockfd`，只要将文件描述符 `0` 与 `sockfd` 加入 `readfds` 集合就好。`numfds` 参数应该设置为最大的文件描述符的值加一。在这个例子中，它应该设置为 `sockfd+1`，因为 `sockfd` 一定大于标准输入（`0`）。

当 `select()` 返回时，`readfds` 会被修改，用来反映你所选择的文件描述符中，哪些已经就绪可读。你可以用下面的 `FD_ISSET()` 宏来检测它们。

在继续谈下去以前，我要先说说该如何操作这些集合。每个集合的类型都是 `fd_set`。下列的宏可以操作这个类型：

| 函数                               | 说明                          |
| -------------------------------- | --------------------------- |
| `FD_SET(int fd, fd_set *set);`   | 将 `fd` 加入 `set`。             |
| `FD_CLR(int fd, fd_set *set);`   | 将 `fd` 从 `set` 中移除。          |
| `FD_ISSET(int fd, fd_set *set);` | 如果 `fd` 在 `set` 中，就返回 true。 |
| `FD_ZERO(fd_set *set);`          | 清除 `set` 中的所有项目。            |

最后，这个奇怪的 `struct timeval` 是什么东西呢？嗯，有时候你不想要永远等着别人送数据给你。也许每隔 96 秒，即使什么事都没发生，你还是想要在终端打印出“Still Going...”。这个时间结构体让你可以指定超时的时间。如果时间到了，而 `select()` 还没有找到任何就绪的文件描述符，它就会返回，让你可以继续处理其它事情。

`struct timeval` 有下列字段：

```c
struct timeval {
    int tv_sec;     // 秒
    int tv_usec;    // 微秒
};
```

只要将 `tv_sec` 设置为要等待的秒数，并将 `tv_usec` 设置为要等待的微秒数。没错，是*微*秒，不是毫秒。一毫秒有 1,000 微秒，而一秒有 1,000 毫秒，所以一秒有 1,000,000 微秒。为什么是“usec”呢？这个“u”是要让它看起来像希腊字母 μ（Mu），我们用它来表示“微”（micro）。还有，当函数返回时，`timeout` *可能*会被更新，用来表示还剩下多少时间。这取决于你使用的是哪种 Unix。

译注：因为有些系统平台的 `select()` 会修改 `timeout` 的值，而有些系统不会，所以如果要重复调用 `select()` 的话，每次都应该要重新设置 `timeout` 的值，以确保程序的行为可以符合预期。

哇！我们有微秒精度的计时器了！嗯，不过别太指望它。无论你将 `struct timeval` 设置得多小，你大概还是要等待一部分标准的 Unix 时间片（timeslice）。

其它有趣的事情：如果你将 `struct timeval` 的字段设置为 `0`，`select()` 就会立即超时，等于是轮询集合中的所有文件描述符。如果你将 `timeout` 参数设置为 NULL，它就永远不会超时，会一直等到第一个文件描述符就绪为止。最后，如果你不在乎等待某个集合，只要在调用 `select()` 时将它设置为 NULL 就好。

[下列的代码片段](https://beej.us/guide/bgnet/source/examples/select.c)会等待 2.5 秒，看标准输入是否有东西出现：

```c
/*
** select.c -- select() 示例
*/

#include <stdio.h>
#include <sys/time.h>
#include <sys/types.h>
#include <unistd.h>

#define STDIN 0  // 标准输入的文件描述符

int main(void)
{
    struct timeval tv;
    fd_set readfds;

    tv.tv_sec = 2;
    tv.tv_usec = 500000;

    FD_ZERO(&readfds);
    FD_SET(STDIN, &readfds);

    // 不关心 writefds 与 exceptfds：
    select(STDIN+1, &readfds, NULL, NULL, &tv);

    if (FD_ISSET(STDIN, &readfds))
        printf("A key was pressed!\n");
    else
        printf("Timed out.\n");

    return 0;
}
```

如果你用的是行缓冲（line buffered）的终端，你按的键应该是 RETURN，否则它还是会超时。

现在，有些人可能会认为，这是个在 datagram socket 上等待数据的好方法。你是对的：它*可能*是。有些 Unix 系统可以用这种方式使用 select，有些则不行。如果你想要尝试，应该先看看你本地的 man 手册对这件事的说明。

有些 Unix 系统会更新 `struct timeval` 的时间，用来反映距离超时还剩下多少时间，不过其它的不会。如果你想要程序可移植，就不要依赖这个行为。（如果你需要追踪经过的时间，请使用 `gettimeofday()`。我知道这很令人失望，不过事实就是这样。）

如果读取集合（read set）中的某个 socket 关闭了连接，会发生什么事呢？嗯，在这种情况下，`select()` 返回时，会将该 socket 描述符标示为“就绪可读”。当你真的对它调用 `recv()` 时，`recv()` 会返回 `0`。这样你就能知道客户端已经关闭连接了。

关于 `select()` 还有一件有趣的事：如果你有一个正在 `listen()` 的 socket，你可以将该 socket 的文件描述符放入 `readfds` 集合，来检查是否有新的连接。

我的朋友，以上就是全能的 `select()` 函数的快速概览。

不过，应观众要求，这里提供一个深入的示例。不幸的是，前面那个极简单的示例，跟这一个之间的差距相当大。不过先看一看，然后读后面的说明吧。

[这个程序](https://beej.us/guide/bgnet/source/examples/selectserver.c)的行为就像一个简单的多用户聊天服务器。在一个窗口中运行它，然后从多个其它的窗口 `telnet` 到它（“`telnet hostname 9034`”）。当你在其中一个 `telnet` 会话中输入一些东西时，它应该会出现在所有其它的窗口中。

```c
/*
** selectserver.c -- 简陋的多人聊天服务器
*/

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <netdb.h>

#define PORT "9034"   // 我们监听的端口

/*
 * 将 socket 地址转换为 IP 地址字符串。
 * addr: struct sockaddr_in 或 struct sockaddr_in6
 */
const char *inet_ntop2(void *addr, char *buf, size_t size)
{
    struct sockaddr_storage *sas = addr;
    struct sockaddr_in *sa4;
    struct sockaddr_in6 *sa6;
    void *src;

    switch (sas->ss_family) {
        case AF_INET:
            sa4 = addr;
            src = &(sa4->sin_addr);
            break;
        case AF_INET6:
            sa6 = addr;
            src = &(sa6->sin6_addr);
            break;
        default:
            return NULL;
    }

    return inet_ntop(sas->ss_family, src, buf, size);
}

/*
 * 返回一个监听用的 socket
 */
int get_listener_socket(void)
{
    struct addrinfo hints, *ai, *p;
    int yes=1;    // 供下面的 setsockopt() SO_REUSEADDR 使用
    int rv;
    int listener;

    // 取得一个 socket 并绑定它
    memset(&hints, 0, sizeof hints);
    hints.ai_family = AF_UNSPEC;
    hints.ai_socktype = SOCK_STREAM;
    hints.ai_flags = AI_PASSIVE;
    if ((rv = getaddrinfo(NULL, PORT, &hints, &ai)) != 0) {
        fprintf(stderr, "selectserver: %s\n", gai_strerror(rv));
        exit(1);
    }

    for(p = ai; p != NULL; p = p->ai_next) {
        listener = socket(p->ai_family, p->ai_socktype,
                p->ai_protocol);
        if (listener < 0) {
            continue;
        }

        // 避开烦人的“address already in use”错误信息
        setsockopt(listener, SOL_SOCKET, SO_REUSEADDR, &yes,
                sizeof(int));

        if (bind(listener, p->ai_addr, p->ai_addrlen) < 0) {
            close(listener);
            continue;
        }

        break;
    }

    // 如果运行到这里，表示我们没有绑定成功
    if (p == NULL) {
        fprintf(stderr, "selectserver: failed to bind\n");
        exit(2);
    }

    freeaddrinfo(ai); // 不再需要这个了

    // 开始监听
    if (listen(listener, 10) == -1) {
        perror("listen");
        exit(3);
    }

    return listener;
}

/*
 * 将新进来的连接加入适当的集合
 */
void handle_new_connection(int listener, fd_set *master, int *fdmax)
{
    socklen_t addrlen;
    int newfd;        // 新 accept() 的 socket 描述符
    struct sockaddr_storage remoteaddr; // 客户端地址
    char remoteIP[INET6_ADDRSTRLEN];

    addrlen = sizeof remoteaddr;
    newfd = accept(listener,
        (struct sockaddr *)&remoteaddr,
        &addrlen);

    if (newfd == -1) {
        perror("accept");
    } else {
        FD_SET(newfd, master); // 加入 master 集合
        if (newfd > *fdmax) {  // 记录最大值
            *fdmax = newfd;
        }
        printf("selectserver: new connection from %s on "
            "socket %d\n",
            inet_ntop2(&remoteaddr, remoteIP, sizeof remoteIP),
            newfd);
    }
}

/*
 * 将消息广播给所有客户端
 */
void broadcast(char *buf, int nbytes, int listener, int s,
               fd_set *master, int fdmax)
{
    for(int j = 0; j <= fdmax; j++) {
        // 发送给每个人！
        if (FD_ISSET(j, master)) {
            // 除了监听 socket 与我们自己
            if (j != listener && j != s) {
                if (send(j, buf, nbytes, 0) == -1) {
                    perror("send");
                }
            }
        }
    }
}

/*
 * 处理客户端的数据与断开连接
 */
void handle_client_data(int s, int listener, fd_set *master,
                        int fdmax)
{
    char buf[256];    // 存放客户端数据的缓冲区
    int nbytes;

    // 处理来自客户端的数据
    if ((nbytes = recv(s, buf, sizeof buf, 0)) <= 0) {
        // 出错，或客户端关闭了连接
        if (nbytes == 0) {
            // 连接已关闭
            printf("selectserver: socket %d hung up\n", s);
        } else {
            perror("recv");
        }
        close(s); // 再见！
        FD_CLR(s, master); // 从 master 集合中移除
    } else {
        // 我们从客户端收到了一些数据
        broadcast(buf, nbytes, listener, s, master, fdmax);
    }
}

/*
 * 主程序
 */
int main(void)
{
    fd_set master;    // 主要的（master）文件描述符列表
    fd_set read_fds;  // 供 select() 使用的临时文件描述符列表
    int fdmax;        // 最大的文件描述符编号

    int listener;     // 监听用的 socket 描述符

    FD_ZERO(&master);    // 清空 master 与临时集合
    FD_ZERO(&read_fds);

    listener = get_listener_socket();

    // 将监听 socket 加入 master 集合
    FD_SET(listener, &master);

    // 记录最大的文件描述符
    fdmax = listener; // 目前就是这一个

    // 主循环
    for(;;) {
        read_fds = master; // 复制一份
        if (select(fdmax+1, &read_fds, NULL, NULL, NULL) == -1) {
            perror("select");
            exit(4);
        }

        // 遍历现有的连接，寻找可以
        // 读取的数据
        for(int i = 0; i <= fdmax; i++) {
            if (FD_ISSET(i, &read_fds)) { // 找到一个！！
                if (i == listener)
                    handle_new_connection(i, &master, &fdmax);
                else
                    handle_client_data(i, listener, &master, fdmax);
            }
        }
    }

    return 0;
}
```

注意到我在代码中有两个文件描述符集合：`master` 与 `read_fds`。第一个 `master` 存放了所有目前已连接的 socket 描述符，以及正在监听新连接的 socket 描述符。

我之所以要有 `master` 集合，是因为 `select()` 实际上会*改变*你传进去的集合，用来反映哪些 sockets 就绪可读。因为我必须在两次 `select()` 调用之间记住有哪些连接，所以我必须将它们安全地存放在某个地方。在最后一刻，我才将 `master` 复制到 `read_fds`，然后调用 `select()`。

可是这不就代表每次有新的连接时，我都必须将它加入 `master` 集合吗？没错！而每次有连接关闭时，我都必须将它从 `master` 集合中移除吗？是的，没错。

注意到我会检查 `listener` 这个 socket 是否就绪可读。如果是，就表示有一个等待中的新连接，我会 `accept()` 它，并将它加入 `master` 集合。同样地，当客户端的连接就绪可读，而 `recv()` 返回 `0` 时，我就知道客户端已经关闭了连接，必须将它从 `master` 集合中移除。

不过，如果客户端的 `recv()` 返回非零的值，我就知道已经收到了一些数据。所以我取得它，然后遍历 `master` 列表，将该数据送给所有其它已连接的客户端。

我的朋友，以上就是全能的 `select()` 函数不太简单的概览。

给所有 Linux 粉丝的小提醒：在很罕见的情况下，Linux 的 `select()` 可能会返回“就绪可读”，但其实并没有真的就绪可读！这表示在 `select()` 说不会阻塞之后，它还是会在 `read()` 上阻塞！你这个小坏蛋……！总之，解决的方法是在接收的 socket 上设置 `O_NONBLOCK` 标志，这样它就会以 `EWOULDBLOCK` 报错（如果发生了，你可以放心地忽略它）。关于将 socket 设置为非阻塞的更多信息，请见 [`fcntl()` 的参考页](../man/fcntl.md)。

此外，这里有个额外的补充：还有另一个函数叫做 `poll()`，它的行为与 `select()` 很像，不过它用不同的方式来管理文件描述符集合。[去看看吧！](../man/poll.md)
