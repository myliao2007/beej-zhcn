# 7.2. poll()——同步 I/O 多路复用

你真正想要做的，是能以某种方式同时监视*一堆* sockets，然后处理那些有数据就绪的。这样你就不用不断地轮询所有的 sockets，看哪些已经就绪可读。

> *警告：当连接数量非常庞大时，`poll()` 会慢得可怕。在这种情况下，使用像 [libevent](https://libevent.org/) 这样的事件库会得到更好的性能，它会尝试使用你系统上可用的最快方法。*

那么要如何避免轮询呢？有点讽刺的是，你可以用 `poll()` 系统调用来避免轮询。简而言之，我们会请操作系统帮我们做所有的苦工，只要在某些 sockets 有数据就绪可读时通知我们就好。在这段期间，我们的进程可以去睡觉，节省系统资源。

大致的计划是，准备一个由 `struct pollfd` 组成的数组，里面记录我们想要监视哪些 socket 描述符，以及想要监视哪些种类的事件。操作系统会阻塞在 `poll()` 调用上，直到其中一个事件发生（例如“socket 就绪可读！”），或者到达用户指定的超时（timeout）时间。

很有用的是，当有新进来的连接可以 `accept()` 时，正在 `listen()` 的 socket 会返回“就绪可读”。

闲聊够了。我们要如何使用它呢？

```c
#include <poll.h>

int poll(struct pollfd fds[], nfds_t nfds, int timeout);
```

`fds` 是我们的信息数组（要监视哪些 sockets 的什么事件），`nfds` 是数组中的元素数量，而 `timeout` 是以毫秒为单位的超时时间。它会返回数组中有事件发生的元素数量。

我们来看看这个 `struct`：

```c
struct pollfd {
    int fd;         // socket 描述符
    short events;   // 我们感兴趣的事件位图
    short revents;  // 返回时，已发生的事件位图
};
```

所以我们会有一个由它们组成的数组，并将每个元素的 `fd` 字段设置为我们有兴趣监视的 socket 描述符，然后设置 `events` 字段，表示我们感兴趣的事件种类。

`events` 字段是下列值的按位或（bitwise-OR）：

| 宏         | 说明                                 |
| --------- | ---------------------------------- |
| `POLLIN`  | 当这个 socket 有数据可以 `recv()` 时通知我。    |
| `POLLOUT` | 当我可以对这个 socket `send()` 数据而不会阻塞时通知我。 |
| `POLLHUP` | 当远程关闭了连接时通知我。                      |

准备好 `struct pollfd` 数组之后，你就可以将它传给 `poll()`，同时传入数组的大小，以及以毫秒为单位的超时值。（你可以指定负数的超时值，表示永远等待。）

在 `poll()` 返回之后，你可以检查 `revents` 字段，看看 `POLLIN` 或 `POLLOUT` 是否被设置，如果有，就表示该事件发生了。

（`poll()` 调用其实还可以做更多事情。细节请见后面的 [`poll()` man 手册](../man/poll.md)。）

这里有[一个示例](https://beej.us/guide/bgnet/source/examples/poll.c)，我们会等待 2.5 秒，看标准输入是否有数据就绪可读，也就是你有没有按下 `RETURN`：

```c
#include <stdio.h>
#include <poll.h>

int main(void)
{
    struct pollfd pfds[1]; // 想要监视更多就加大

    pfds[0].fd = 0;          // 标准输入
    pfds[0].events = POLLIN; // 就绪可读时通知我

    // 如果你还需要监视其它东西：
    //pfds[1].fd = some_socket; // 某个 socket 描述符
    //pfds[1].events = POLLIN;  // 就绪可读时通知我

    printf("Hit RETURN or wait 2.5 seconds for timeout\n");

    int num_events = poll(pfds, 1, 2500); // 2.5 秒超时

    if (num_events == 0) {
        printf("Poll timed out!\n");
    } else {
        int pollin_happened = pfds[0].revents & POLLIN;

        if (pollin_happened) {
            printf("File descriptor %d is ready to read\n",
                    pfds[0].fd);
        } else {
            printf("Unexpected event occurred: %d\n",
                    pfds[0].revents);
        }
    }

    return 0;
}
```

再次注意，`poll()` 会返回 `pfds` 数组中有事件发生的元素数量。它不会告诉你是数组中的*哪些*元素（你还是得自己扫描），不过它会告诉你有多少个元素的 `revents` 字段不为零（所以当你找到这么多个之后，就可以停止扫描）。

这里可能会出现几个问题：要如何将新的文件描述符加入传给 `poll()` 的集合？你只要确保数组有足够的空间，或者在需要时用 `realloc()` 取得更多空间就好。

那要如何从集合中删除项目呢？你可以将数组中的最后一个元素复制过来，盖掉你要删除的那个，然后在传给 `poll()` 的数量中少算一个。另一种做法是，你可以将任何一个 `fd` 字段设置为负数，`poll()` 就会忽略它。

我们要如何把这些全部组合起来，做成一个可以用 `telnet` 连接的聊天服务器呢？

我们要做的是，启动一个监听用的 socket，并将它加入 `poll()` 的文件描述符集合。（当有连接进来时，它会显示就绪可读。）

然后我们会将新的连接加入我们的 `struct pollfd` 数组。如果空间不够了，就动态地扩大它。

当连接关闭时，我们会将它从数组中移除。

当某个连接就绪可读时，我们会读取它的数据，并将该数据送给所有其它的连接，这样大家就可以看到其他用户输入了什么。

所以试试[这个 poll 服务器](https://beej.us/guide/bgnet/source/examples/pollserver.c)吧。在一个窗口中运行它，然后在几个其它的终端窗口中运行 `telnet localhost 9034`。你应该可以在其它窗口中，看到你在某个窗口中输入的内容（在你按下 RETURN 之后）。

不仅如此，如果你按下 `CTRL-]` 并输入 `quit` 来离开 `telnet`，服务器应该会检测到断开连接，并将你从文件描述符数组中移除。

```c
/*
** pollserver.c -- 简陋的多人聊天服务器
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
#include <poll.h>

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
 * 返回一个监听用的 socket。
 */
int get_listener_socket(void)
{
    int listener;     // 监听用的 socket 描述符
    int yes=1;        // 供下面的 setsockopt() SO_REUSEADDR 使用
    int rv;

    struct addrinfo hints, *ai, *p;

    // 取得一个 socket 并绑定它
    memset(&hints, 0, sizeof hints);
    hints.ai_family = AF_INET;
    hints.ai_socktype = SOCK_STREAM;
    hints.ai_flags = AI_PASSIVE;
    if ((rv = getaddrinfo(NULL, PORT, &hints, &ai)) != 0) {
        fprintf(stderr, "pollserver: %s\n", gai_strerror(rv));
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
        return -1;
    }

    freeaddrinfo(ai); // 不再需要这个了

    // 开始监听
    if (listen(listener, 10) == -1) {
        return -1;
    }

    return listener;
}

/*
 * 将新的文件描述符加入集合。
 */
void add_to_pfds(struct pollfd **pfds, int newfd, int *fd_count,
        int *fd_size)
{
    // 如果空间不够，就扩大 pfds 数组
    if (*fd_count == *fd_size) {
        *fd_size *= 2; // 加倍
        *pfds = realloc(*pfds, sizeof(**pfds) * (*fd_size));
    }

    (*pfds)[*fd_count].fd = newfd;
    (*pfds)[*fd_count].events = POLLIN; // 检查是否就绪可读
    (*pfds)[*fd_count].revents = 0;

    (*fd_count)++;
}

/*
 * 从集合中移除指定索引的文件描述符。
 */
void del_from_pfds(struct pollfd pfds[], int i, int *fd_count)
{
    // 将最后一个复制过来盖掉这一个
    pfds[i] = pfds[*fd_count-1];

    (*fd_count)--;
}

/*
 * 处理进来的连接。
 */
void handle_new_connection(int listener, int *fd_count,
        int *fd_size, struct pollfd **pfds)
{
    struct sockaddr_storage remoteaddr; // 客户端地址
    socklen_t addrlen;
    int newfd;  // 新 accept() 的 socket 描述符
    char remoteIP[INET6_ADDRSTRLEN];

    addrlen = sizeof remoteaddr;
    newfd = accept(listener, (struct sockaddr *)&remoteaddr,
            &addrlen);

    if (newfd == -1) {
        perror("accept");
    } else {
        add_to_pfds(pfds, newfd, fd_count, fd_size);

        printf("pollserver: new connection from %s on socket %d\n",
                inet_ntop2(&remoteaddr, remoteIP, sizeof remoteIP),
                newfd);
    }
}

/*
 * 处理客户端的一般数据或断开连接。
 */
void handle_client_data(int listener, int *fd_count,
        struct pollfd *pfds, int *pfd_i)
{
    char buf[256];    // 存放客户端数据的缓冲区

    int nbytes = recv(pfds[*pfd_i].fd, buf, sizeof buf, 0);

    int sender_fd = pfds[*pfd_i].fd;

    if (nbytes <= 0) { // 出错，或客户端关闭了连接
        if (nbytes == 0) {
            // 连接已关闭
            printf("pollserver: socket %d hung up\n", sender_fd);
        } else {
            perror("recv");
        }

        close(pfds[*pfd_i].fd); // 再见！

        del_from_pfds(pfds, *pfd_i, fd_count);

        // 重新检查刚才删除的位置
        (*pfd_i)--;

    } else { // 我们从客户端收到了一些有效数据
        printf("pollserver: recv from fd %d: %.*s", sender_fd,
                nbytes, buf);
        // 发送给每个人！
        for(int j = 0; j < *fd_count; j++) {
            int dest_fd = pfds[j].fd;

            // 除了监听 socket 与我们自己
            if (dest_fd != listener && dest_fd != sender_fd) {
                if (send(dest_fd, buf, nbytes, 0) == -1) {
                    perror("send");
                }
            }
        }
    }
}

/*
 * 处理所有现有的连接。
 */
void process_connections(int listener, int *fd_count, int *fd_size,
        struct pollfd **pfds)
{
    for(int i = 0; i < *fd_count; i++) {

        // 检查是否有人就绪可读
        if ((*pfds)[i].revents & (POLLIN | POLLHUP)) {
            // 找到一个！！

            if ((*pfds)[i].fd == listener) {
                // 如果是监听 socket，就表示有新的连接
                handle_new_connection(listener, fd_count, fd_size,
                        pfds);
            } else {
                // 否则就只是一般的客户端
                handle_client_data(listener, fd_count, *pfds, &i);
            }
        }
    }
}

/*
 * 主程序：创建监听 socket 与连接集合，无限循环
 * 处理连接。
 */
int main(void)
{
    int listener;     // 监听用的 socket 描述符

    // 一开始先预留 5 个连接的空间
    // （有需要时会再 realloc）
    int fd_size = 5;
    int fd_count = 0;
    struct pollfd *pfds = malloc(sizeof *pfds * fd_size);

    // 设置并取得一个监听用的 socket
    listener = get_listener_socket();

    if (listener == -1) {
        fprintf(stderr, "error getting listening socket\n");
        exit(1);
    }

    // 将监听 socket 加入集合；
    // 有连接进来时回报就绪可读
    pfds[0].fd = listener;
    pfds[0].events = POLLIN;

    fd_count = 1; // 监听 socket 占一个

    puts("pollserver: waiting for connections...");

    // 主循环
    for(;;) {
        int poll_count = poll(pfds, fd_count, -1);

        if (poll_count == -1) {
            perror("poll");
            exit(1);
        }

        // 遍历所有连接，寻找可以读取的数据
        process_connections(listener, &fd_count, &fd_size, &pfds);
    }

    free(pfds);
}
```

在下一节，我们会看一个类似的、比较老的函数，叫做 `select()`。`select()` 与 `poll()` 提供的功能与性能都差不多，只是使用方式不同。`select()` 的可移植性可能稍微好一点，不过用起来也许有点笨重。选你最喜欢的那个就好，只要你的系统有支持。
