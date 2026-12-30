# 6.3. Datagram Sockets

我们已经在前面讨论 [`sendto()` 与 `recvfrom()`](../system_call/sendto_yu_recvfrom__lai_dian_dgram.md) 时，涵盖了 UDP datagram sockets 的基础，所以我就直接展示一对示例程序：`talker.c` 与 `listener.c`。

`listener` 会待在一台机器上，等待进入端口 4950 的数据包。`talker` 会送出一个数据包到指定机器的那个端口，数据包的内容就是用户在命令行所输入的东西。

因为 datagram sockets 是无连接的，只会把数据包丢出去，完全不在乎成功与否，所以我们要让客户端与服务器都明确使用 IPv6。这样可以避免服务器在 IPv6 上监听，而客户端却用 IPv4 送出的情况；那样数据就根本收不到。（在我们有连接的 TCP stream sockets 世界里，还是可能会有不匹配的情况，不过 `connect()` 在某一种地址族上出错时，会让我们重新尝试另一种。）

这里是 [`listener.c` 的代码](https://beej.us/guide/bgnet/source/examples/listener.c)：

```c
/*
** listener.c -- datagram socket“服务器”示例
*/

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <errno.h>
#include <string.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <netdb.h>

#define MYPORT "4950"    // 用户将要连接的端口

#define MAXBUFLEN 100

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
    int sockfd;
    struct addrinfo hints, *servinfo, *p;
    int rv;
    int numbytes;
    struct sockaddr_storage their_addr;
    char buf[MAXBUFLEN];
    socklen_t addr_len;
    char s[INET6_ADDRSTRLEN];

    memset(&hints, 0, sizeof hints);
    hints.ai_family = AF_INET6; // 设为 AF_INET 则使用 IPv4
    hints.ai_socktype = SOCK_DGRAM;
    hints.ai_flags = AI_PASSIVE; // 使用我的 IP

    if ((rv = getaddrinfo(NULL, MYPORT, &hints, &servinfo)) != 0) {
        fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(rv));
        return 1;
    }

    // 遍历所有结果，绑定到第一个可用的
    for(p = servinfo; p != NULL; p = p->ai_next) {
        if ((sockfd = socket(p->ai_family, p->ai_socktype,
                p->ai_protocol)) == -1) {
            perror("listener: socket");
            continue;
        }

        if (bind(sockfd, p->ai_addr, p->ai_addrlen) == -1) {
            close(sockfd);
            perror("listener: bind");
            continue;
        }

        break;
    }

    if (p == NULL) {
        fprintf(stderr, "listener: failed to bind socket\n");
        return 2;
    }

    freeaddrinfo(servinfo);

    printf("listener: waiting to recvfrom...\n");

    addr_len = sizeof their_addr;
    if ((numbytes = recvfrom(sockfd, buf, MAXBUFLEN-1 , 0,
        (struct sockaddr *)&their_addr, &addr_len)) == -1) {
        perror("recvfrom");
        exit(1);
    }

    printf("listener: got packet from %s\n",
        inet_ntop(their_addr.ss_family,
            get_in_addr((struct sockaddr *)&their_addr),
            s, sizeof s));
    printf("listener: packet is %d bytes long\n", numbytes);
    buf[numbytes] = '\0';
    printf("listener: packet contains \"%s\"\n", buf);

    close(sockfd);

    return 0;
}
```

注意到我们在调用 `getaddrinfo()` 时，终于用到了 `SOCK_DGRAM`。还要注意的是，不需要 `listen()` 或 `accept()`。这是使用未连接的 datagram sockets 的好处之一！

接着是 [`talker.c` 的代码](https://beej.us/guide/bgnet/source/examples/talker.c)：

```c
/*
** talker.c -- datagram“客户端”示例
*/

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <errno.h>
#include <string.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <netdb.h>

#define SERVERPORT "4950"   // 用户将要连接的端口

int main(int argc, char *argv[])
{
    int sockfd;
    struct addrinfo hints, *servinfo, *p;
    int rv;
    int numbytes;

    if (argc != 3) {
        fprintf(stderr,"usage: talker hostname message\n");
        exit(1);
    }

    memset(&hints, 0, sizeof hints);
    hints.ai_family = AF_INET6; // 设为 AF_INET 则使用 IPv4
    hints.ai_socktype = SOCK_DGRAM;

    rv = getaddrinfo(argv[1], SERVERPORT, &hints, &servinfo);
    if (rv != 0) {
        fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(rv));
        return 1;
    }

    // 遍历所有结果，创建一个 socket
    for(p = servinfo; p != NULL; p = p->ai_next) {
        if ((sockfd = socket(p->ai_family, p->ai_socktype,
                p->ai_protocol)) == -1) {
            perror("talker: socket");
            continue;
        }

        break;
    }

    if (p == NULL) {
        fprintf(stderr, "talker: failed to create socket\n");
        return 2;
    }

    if ((numbytes = sendto(sockfd, argv[2], strlen(argv[2]), 0,
             p->ai_addr, p->ai_addrlen)) == -1) {
        perror("talker: sendto");
        exit(1);
    }

    freeaddrinfo(servinfo);

    printf("talker: sent %d bytes to %s\n", numbytes, argv[1]);
    close(sockfd);

    return 0;
}
```

全部就这些了！在某台机器上运行 `listener`，然后在另一台机器运行 `talker`。看它们互相沟通！这是老少咸宜、适合全家人的乐趣！

这次你甚至不用运行服务器！你可以只运行 `talker`，它会很开心地将数据包丢到网络上，如果另一端没有人准备好用 `recvfrom()` 接收的话，它们就会消失不见。请记住：使用 UDP datagram sockets 传送的数据，不保证会送达！

还有一个我之前提过很多次的小细节：已连接的 datagram sockets。我需要在这里谈一下，因为我们正在讲 datagram 的章节。假设 `talker` 调用 `connect()`，并指定了 `listener` 的地址。从那时起，`talker` 就只能向 `connect()` 所指定的地址传送数据，也只能从该地址接收数据。因此，你不必使用 `sendto()` 与 `recvfrom()`，可以直接使用 `send()` 与 `recv()`。
