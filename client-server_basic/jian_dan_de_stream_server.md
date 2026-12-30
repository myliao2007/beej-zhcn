# 6.1. 简易的 Stream Server

这个服务器所做的事情，就是通过 stream 连接送出“`Hello, world!`”字符串。要测试这个服务器，你只需要在一个窗口中运行它，然后从另一个窗口用 telnet 连接：

```
$ telnet remotehostname 3490
```

其中的 `remotehostname` 就是你运行服务器的机器名称。

[服务器的代码](https://beej.us/guide/bgnet/source/examples/server.c)：

```c
/*
** server.c -- stream socket 服务器示例
*/

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <errno.h>
#include <string.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <netdb.h>
#include <arpa/inet.h>
#include <sys/wait.h>
#include <signal.h>

#define PORT "3490"  // 用户将要连接的端口

#define BACKLOG 10   // 队列可以容纳多少个等待中的连接

void sigchld_handler(int s)
{
    (void)s; // 消除“变量未使用”的警告

    // waitpid() 可能会覆盖 errno，所以我们先保存再恢复：
    int saved_errno = errno;

    while(waitpid(-1, NULL, WNOHANG) > 0);

    errno = saved_errno;
}


// 取得 sockaddr，IPv4 或 IPv6：
void *get_in_addr(struct sockaddr *sa)
{
    if (sa->sa_family == AF_INET) {
        return &(((struct sockaddr_in*)sa)->sin_addr);
    }

    return &(((struct sockaddr_in6*)sa)->sin6_addr);
}

int main(void)
{
    // 在 sockfd 监听，新的连接在 new_fd
    int sockfd, new_fd;
    struct addrinfo hints, *servinfo, *p;
    struct sockaddr_storage their_addr; // 连接方的地址信息
    socklen_t sin_size;
    struct sigaction sa;
    int yes=1;
    char s[INET6_ADDRSTRLEN];
    int rv;

    memset(&hints, 0, sizeof hints);
    hints.ai_family = AF_INET;
    hints.ai_socktype = SOCK_STREAM;
    hints.ai_flags = AI_PASSIVE; // 使用我的 IP

    if ((rv = getaddrinfo(NULL, PORT, &hints, &servinfo)) != 0) {
        fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(rv));
        return 1;
    }

    // 遍历所有结果，绑定到第一个可用的
    for(p = servinfo; p != NULL; p = p->ai_next) {
        if ((sockfd = socket(p->ai_family, p->ai_socktype,
                p->ai_protocol)) == -1) {
            perror("server: socket");
            continue;
        }

        if (setsockopt(sockfd, SOL_SOCKET, SO_REUSEADDR, &yes,
                sizeof(int)) == -1) {
            perror("setsockopt");
            exit(1);
        }

        if (bind(sockfd, p->ai_addr, p->ai_addrlen) == -1) {
            close(sockfd);
            perror("server: bind");
            continue;
        }

        break;
    }

    freeaddrinfo(servinfo); // 不再需要这个结构体了

    if (p == NULL)  {
        fprintf(stderr, "server: failed to bind\n");
        exit(1);
    }

    if (listen(sockfd, BACKLOG) == -1) {
        perror("listen");
        exit(1);
    }

    sa.sa_handler = sigchld_handler; // 回收所有已结束的进程
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = SA_RESTART;
    if (sigaction(SIGCHLD, &sa, NULL) == -1) {
        perror("sigaction");
        exit(1);
    }

    printf("server: waiting for connections...\n");

    while(1) {  // 主要的 accept() 循环
        sin_size = sizeof their_addr;
        new_fd = accept(sockfd, (struct sockaddr *)&their_addr,
            &sin_size);
        if (new_fd == -1) {
            perror("accept");
            continue;
        }

        inet_ntop(their_addr.ss_family,
            get_in_addr((struct sockaddr *)&their_addr),
            s, sizeof s);
        printf("server: got connection from %s\n", s);

        if (!fork()) { // 这是子进程
            close(sockfd); // 子进程不需要监听 socket
            if (send(new_fd, "Hello, world!", 13, 0) == -1)
                perror("send");
            close(new_fd);
            exit(0);
        }
        close(new_fd);  // 父进程不需要这个
    }

    return 0;
}
```

如果你感到好奇的话，我为了让语法比较清楚（我个人觉得），所以将代码都放在一个大的 `main()` 函数中。如果你觉得将它分成几个小一点的函数会比较好，可以尽管去做。

（还有，`sigaction()` 这整件事对你来说可能是新东西，没有关系。那段代码是用来回收僵尸进程（zombie process）的，它们会在 `fork()` 出来的子进程结束时出现。如果你制造了许多僵尸却不回收它们，你的系统管理员就会变得焦躁不安。）

译注：当子进程结束，而父进程没有取得子进程的结束状态时，就会出现僵尸进程。

你可以使用下一节所列出的客户端，来取得这个服务器的数据。
