# 7.7. 广播数据包：Hello World！

到目前为止，本教程讲的都是将数据从一台主机传送到另一台主机。但是我坚持，只要有适当的权限，你就可以将数据*同时*传送给多台主机！

使用 UDP（只有 UDP，TCP 不行）与标准的 IPv4，可以通过一种叫做*广播*（broadcasting）的机制做到。IPv6 不支持广播，你必须改用通常更为优越的*多播*（multicasting）技术，很遗憾，我现在不会讨论它。不过，美好的未来就先别想了，我们现在还困在 32 位的世界里。

不过，等一下！你不能就这样随便开始广播；你必须先设置 socket 选项 `SO_BROADCAST`，才能将广播数据包送到网络上。它就像是他们盖在导弹发射开关上的那种小塑料盖！你手上掌握的力量就是这么大！

不过说真的，使用广播数据包有个危险，那就是：每个收到广播数据包的系统，都必须像剥洋葱一样剥开所有的数据封装层，直到找出数据是要送往哪个端口，然后才将数据交出去或丢弃。不管是哪一种情况，对于每台收到广播数据包的机器来说，都是很大的工作量，而且因为是本地网络上的所有机器，这可能会让很多机器做很多不必要的工作。当 Doom 这款游戏刚推出时，这就是大家对它的网络代码的抱怨之一。

好，剥猫皮的方法不止一种…… 等一下，真的不止一种方法可以剥猫皮吗？这是什么说法啊？呃，同样地，送出广播数据包的方法也不止一种。所以，进入正题：你要如何指定广播消息的目的地址呢？有两种常见的方法：

> 郑重声明，我爱猫。它们是最棒的。这些年来，我有过许多心爱的猫伙伴。虽然我知道有些人反对这个病态的比喻，而它的词源也早已失传，不过我认为这一段用它来讲最合适。

译注：“There is more than one way to skin a cat”是英文谚语，意思是达成目的的方法不止一种。

1. 将数据送到特定子网的广播地址。这就是子网的网络编号，并将地址的主机部分全部设为 1。举例来说，我家里的网络是 `192.168.1.0`，我的网络掩码是 `255.255.255.0`，所以地址的最后一个字节就是我的主机编号（因为依据网络掩码，前三个字节是网络编号）。所以我的广播地址就是 `192.168.1.255`。在 Unix 下，`ifconfig` 命令实际上会给你所有这些信息。（如果你感到好奇，取得广播地址的位运算逻辑是 `network_number` OR (NOT `netmask`)。）你可以将这种类型的广播数据包送到远程网络，也可以送到你的本地网络，不过送到远程网络时，数据包有被目的端路由器丢弃的风险。（如果它们没有丢弃它，那么某个蓝色小精灵（smurf）就可以开始用广播流量淹没它们的局域网了。）

2. 将数据送到“全局”广播地址。这就是 `255.255.255.255`，又称为 `INADDR_BROADCAST`。许多机器会自动将它与你的网络编号进行按位与，转换为网络广播地址，不过有些不会。情况不一。讽刺的是，路由器不会将这种类型的广播数据包转发出你的本地网络。

译注：smurf 也是一种攻击手法的名称（Smurf attack），它会利用广播地址来产生大量流量。

那么，如果你试着将数据送到广播地址，却没有先设置 `SO_BROADCAST` socket 选项，会发生什么事呢？嗯，让我们启动老朋友 [`talker` 与 `listener`](../client-server_basic/datagram_sockets.md)，看看会发生什么事情。

```
$ talker 192.168.1.2 foo
sent 3 bytes to 192.168.1.2
$ talker 192.168.1.255 foo
sendto: Permission denied
$ talker 255.255.255.255 foo
sendto: Permission denied
```

是的，它一点也不高兴…… 因为我们没有设置 `SO_BROADCAST` socket 选项。设置它，现在你就可以 `sendto()` 到任何你想要的地方了！

事实上，这就是能广播与不能广播的 UDP 应用程序之间*唯一的差别*。所以让我们拿旧的 `talker` 应用程序，加上一段设置 `SO_BROADCAST` socket 选项的代码。我们将这个程序称为 [`broadcaster.c`](https://beej.us/guide/bgnet/source/examples/broadcaster.c)：

```c
/*
** broadcaster.c -- 类似 talker.c 的 datagram“客户端”，
**                  差别在于这个可以广播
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

#define SERVERPORT 4950    // 用户将要连接的端口

int main(int argc, char *argv[])
{
    int sockfd;
    struct sockaddr_in their_addr; // 连接方的地址信息
    struct hostent *he;
    int numbytes;
    int broadcast = 1;
    //char broadcast = '1'; // 如果上面那行不能用，改用这行

    if (argc != 3) {
        fprintf(stderr,"usage: broadcaster hostname message\n");
        exit(1);
    }

    if ((he=gethostbyname(argv[1])) == NULL) {  // 取得主机信息
        perror("gethostbyname");
        exit(1);
    }

    if ((sockfd = socket(PF_INET, SOCK_DGRAM, 0)) == -1) {
        perror("socket");
        exit(1);
    }

    // 就是这个调用让我们可以送出广播数据包：
    if (setsockopt(sockfd, SOL_SOCKET, SO_BROADCAST, &broadcast,
        sizeof broadcast) == -1) {
        perror("setsockopt (SO_BROADCAST)");
        exit(1);
    }

    their_addr.sin_family = AF_INET;     // 主机字节序
    their_addr.sin_port = htons(SERVERPORT); // 网络字节序
    their_addr.sin_addr = *((struct in_addr *)he->h_addr);
    memset(their_addr.sin_zero, '\0', sizeof their_addr.sin_zero);

    numbytes = sendto(sockfd, argv[2], strlen(argv[2]), 0,
             (struct sockaddr *)&their_addr, sizeof their_addr);

    if (numbytes == -1) {
        perror("sendto");
        exit(1);
    }

    printf("sent %d bytes to %s\n", numbytes,
        inet_ntoa(their_addr.sin_addr));

    close(sockfd);

    return 0;
}
```

这跟“一般的”UDP 客户端/服务器有什么不同呢？没有！（除了在这个例子中，客户端被允许送出广播数据包。）因此，继续在一个窗口中运行旧的 UDP [`listener`](../client-server_basic/datagram_sockets.md) 程序，并在另一个窗口中运行 `broadcaster`。你现在应该可以完成前面所有失败的传送了。

```
$ broadcaster 192.168.1.2 foo
sent 3 bytes to 192.168.1.2
$ broadcaster 192.168.1.255 foo
sent 3 bytes to 192.168.1.255
$ broadcaster 255.255.255.255 foo
sent 3 bytes to 255.255.255.255
```

而你应该会看到 `listener` 回应说它收到了数据包。（如果 `listener` 没有回应，可能是因为它绑定到 IPv6 地址了。试着将 `listener.c` 中的 `AF_INET6` 改为 `AF_INET`，强制使用 IPv4。）

嗯，这还挺令人兴奋的。不过现在，在同一个网络上、你旁边的另一台机器启动 `listener`，这样你就有两份在运行，每台机器上各一份，然后再次用你的广播地址运行 `broadcaster`…… 嘿！虽然你只调用了一次 `sendto()`，但是两个 `listener` 都收到了数据包！酷喔！

如果 `listener` 可以收到你直接送给它的数据，却收不到广播地址上的数据，可能是因为你本地的机器上有防火墙，挡住了这些数据包。（是的，Pat 与 Bapper，谢谢你们比我更早发现，这就是我的示例代码无法运作的原因。我跟你们说过我会在教程中提到你们，就是这里了。所以，*略略略*。）

再次提醒，使用广播数据包要小心。因为局域网上的每台机器都会被迫处理这个数据包，不管它有没有 `recvfrom()` 它，这可能会对整个计算机网络造成相当大的负担。一定要谨慎、适当地使用它们。
