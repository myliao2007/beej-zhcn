# 8. 常见的问题

**我可以从哪里取得那些头文件呢？**

如果你的系统上还没有它们，你可能就不需要它们。请查看你平台的手册。若你在 Windows 上开发，那么你只需要 `#include <winsock.h>`。

**当 `bind()` 回报“Address already in use”（地址已被使用）时，我该怎么办呢？**

你必须在监听的 socket 上，使用 `setsockopt()` 设置 `SO_REUSEADDR` 选项。请参考 [`bind()` 一节](system_call/bind_wo_zai_na_ge_port.md)与 [`select()` 一节](advanced_tech/selectff1a_tong_bu_i__o_duo_gong.md)中的示例。

**我该如何取得系统上已打开的 sockets 列表呢？**

使用 `netstat`。完整的细节请查看 `man` 手册，不过你应该只要输入下列命令，就能得到一些不错的输出：

```
$ netstat
```

唯一的诀窍是，要判断哪个 socket 是属于哪个程序的。`:-)`

**我该如何查看路由表（routing table）呢？**

运行 `route` 命令（在多数的 Linux 系统中位于 `/sbin`），或者 `netstat -r` 命令，或者 `ip route` 命令。

**如果我只有一台电脑，我该如何运行客户端与服务器程序呢？我不是需要网络才能写网络程序吗？**

你很幸运，几乎所有的机器都实现了一个回环（loopback）网络“设备”，它位于内核中，并假装成一张网卡。（这就是在路由表中列为“`lo`”的接口。）

假设你登录了一台名为“`goat`”的机器，在一个窗口运行客户端，并在另一个窗口运行服务器。或者在后台启动服务器（“`server &`”），然后在同一个窗口运行客户端。回环设备的好处是，你可以用 `client goat` 或 `client localhost`（因为“`localhost`”很可能已经定义在你的 `/etc/hosts` 文件中），这样不需要网络，就能让客户端与服务器对话！

简而言之，不需要修改任何代码，就可以让它在单一一台没有联网的机器上运行！好耶！

**我该怎么知道远程那边已经关闭连接呢？**

你可以知道，因为 `recv()` 会返回 `0`。

**我该如何实现一个“ping”工具呢？什么是 ICMP 呢？我可以在哪里找到更多关于 raw sockets 与 `SOCK_RAW` 的信息呢？**

你对 raw sockets 的所有疑问，都可以在 [W. Richard Stevens 的 UNIX Network Programming 系列书籍](reference/shu_ji.md)中找到答案。还有，请看 Stevens 的 UNIX Network Programming 源代码中的 `ping/` 子目录，[可以在线取得](http://www.unpbook.com/src.html)。

**我该如何改变或缩短调用 `connect()` 的超时时间呢？**

我就不给你跟 W. Richard Stevens 一模一样的答案了，我直接请你去看 [UNIX Network Programming 源代码中的 `lib/connect_nonb.c`](http://www.unpbook.com/src.html)。

重点是，你要用 `socket()` 创建一个 socket 描述符，[将它设置为非阻塞](advanced_tech/blockingff08_zu_sai_ff09.md)，然后调用 `connect()`。如果一切顺利，`connect()` 会立即返回 `-1`，并将 `errno` 设置为 `EINPROGRESS`。接着你用想要的超时时间调用 [`select()`](advanced_tech/selectff1a_tong_bu_i__o_duo_gong.md)，并将该 socket 描述符同时放进读取与写入集合。如果它没有超时，就表示 `connect()` 调用已经完成。此时，你必须使用 `getsockopt()` 加上 `SO_ERROR` 选项，来取得 `connect()` 调用的返回值，如果没有错误，它应该是零。

最后，在你开始通过这个 socket 传输数据以前，你大概会想要将它设回阻塞。

要注意的是，这样做还有个额外的好处，就是让你的程序在连接的期间也可以做其它事情。比如，你可以将超时时间设置得很短，像是 500 毫秒，并在每次超时的时候更新画面上的指示器，然后再次调用 `select()`。当你调用 `select()` 并超时，比方说，20 次之后，你就知道该放弃这个连接了。

如我所说，请查看 Stevens 的源代码，那是个非常优秀的示例。

**我该如何在 Windows 上编译呢？**

首先，删除 Windows，然后安装 Linux 或 BSD。`};-)`。不是啦，其实只要看前言中[关于在 Windows 上编译的章节](introduction/windows_cheng_shi_she_ji_shi_gai_zhu_yi_de_shi.md)就好。

**我该如何在 Solaris/SunOS 上编译呢？我尝试编译时，一直遇到链接器错误！**

发生链接器（linker）错误，是因为 Sun 的机器不会自动编入 socket 库。请看前言中[关于在 Solaris/SunOS 上编译的章节](introduction/solarissunos_cheng_shi_she_ji_shi_gai_zhu_yi_de_shi.md)，里面有如何处理的示例。

**为什么 `select()` 一直因为信号（signal）而中断呢？**

信号往往会让被阻塞的系统调用返回 `-1`，并将 `errno` 设置为 `EINTR`。当你用 `sigaction()` 设置信号处理函数（signal handler）时，你可以设置 `SA_RESTART` 标志，它应该会在系统调用被中断之后重新启动它。

当然，这不是每次都管用。

我最喜欢的解法会用到 `goto` 语句。你知道这会让你的教授非常恼火，所以放手去做吧！

```c
select_restart:
if ((err = select(fdmax+1, &readfds, NULL, NULL, NULL)) == -1) {
    if (errno == EINTR) {
        // 某个信号中断了我们，所以重新启动
        goto select_restart;
    }
    // 在这里处理真正的错误：
    perror("select");
}
```

当然，在这个例子中，你*不需要*使用 `goto`；你可以用其它的结构来控制。但是我认为 `goto` 语句实际上比较简洁。

**我该如何为 `recv()` 的调用实现超时呢？**

使用 [`select()`](advanced_tech/selectff1a_tong_bu_i__o_duo_gong.md)！它可以让你为想要读取的 socket 描述符指定超时参数。或者，你可以将整个功能包在一个函数中，像这样：

```c
#include <unistd.h>
#include <sys/time.h>
#include <sys/types.h>
#include <sys/socket.h>

int recvtimeout(int s, char *buf, int len, int timeout)
{
    fd_set fds;
    int n;
    struct timeval tv;

    // 设置文件描述符集合
    FD_ZERO(&fds);
    FD_SET(s, &fds);

    // 设置超时用的 struct timeval
    tv.tv_sec = timeout;
    tv.tv_usec = 0;

    // 一直等到超时或收到数据
    n = select(s+1, &fds, NULL, NULL, &tv);
    if (n == 0) return -2; // 超时！
    if (n == -1) return -1; // 错误

    // 数据一定在这里了，所以进行一般的 recv()
    return recv(s, buf, len, 0);
}
.
.
.
// 调用 recvtimeout() 的示例：
n = recvtimeout(s, buf, sizeof buf, 10); // 10 秒超时

if (n == -1) {
    // 发生错误
    perror("recvtimeout");
}
else if (n == -2) {
    // 发生超时
} else {
    // 在 buf 中收到了一些数据
}
.
.
.
```

要注意的是，`recvtimeout()` 在超时的情况下会返回 `-2`。为什么不返回 `0` 呢？嗯，如果你还记得，调用 `recv()` 时的返回值 `0`，表示远程那边关闭了连接。所以那个返回值已经有人用了，而 `-1` 表示“错误”，所以我选择 `-2` 作为超时的标记。

**我该如何在通过 socket 送出数据之前，先将它加密或压缩呢？**

一个简单的加密方法是使用 SSL（secure sockets layer），不过这超出了本教程的范围。（更多信息请看 [OpenSSL 项目](https://www.openssl.org/)。）

不过，假设你想要插入或实现你自己的压缩或加密系统，你只需要将你的数据想成是在两端之间，经过一连串的步骤。每个步骤都会以某种方式改变数据。

1. 服务器从文件（或任何地方）读取数据
2. 服务器加密/压缩数据（你加上这个部分）
3. 服务器 `send()` 加密后的数据

现在反过来：

1. 客户端 `recv()` 加密后的数据
2. 客户端解密/解压缩数据（你加上这个部分）
3. 客户端将数据写入文件（或任何地方）

如果你既要压缩又要加密，只要记得先压缩。`:-)`

只要客户端正确地还原服务器所做的事情，不管你加入了多少中间步骤，数据最后都会完好如初。

所以，如果你要使用我的代码，你只需要找到读取数据与通过网络（使用 `send()`）送出数据之间的地方，然后在那里加上一些进行加密的代码。

**我一直看到的这个“`PF_INET`”是什么呢？它跟 `AF_INET` 有关系吗？**

是的，有关系。细节请看 [`socket()` 一节](system_call/socket.md)。

**我该如何写一个服务器，可以接受来自客户端的 shell 命令并执行它们呢？**

为了简单起见，假设客户端会 `connect()`、`send()`，然后 `close()` 连接（也就是说，如果客户端没有再次连接，就没有后续的系统调用）。

客户端的流程是：

1. `connect()` 到服务器
2. `send("/sbin/ls > /tmp/client.out")`
3. `close()` 连接

同时，服务器会处理数据并执行它：

1. `accept()` 来自客户端的连接
2. `recv(str)` 命令字符串
3. `close()` 连接
4. `system(str)` 来运行命令

*当心*！让服务器执行客户端所说的东西，就像是提供了远程的 shell 权限，人们连接到服务器时，可以对你的账号动手脚。例如，在上面的例子中，如果客户端送出“`rm -rf ~`”会怎么样呢？它会删除你账号中的所有东西，就是这样！

所以你学聪明了，你会阻止客户端使用任何命令，只允许几个你知道安全的工具，像是 `foobar`：

```c
if (!strncmp(str, "foobar", 6)) {
    sprintf(sysstr, "%s > /tmp/server.out", str);
    system(sysstr);
}
```

可是很不幸，你还是不安全：如果客户端输入“`foobar; rm -rf ~`”呢？最安全的做法，是写一个小函数，在命令参数中所有的非字母数字字符（如果适当的话，也包括空格）前面，加上转义字符（“`\`”）。

如你所见，当服务器开始执行客户端送来的东西时，安全性是个相当大的问题。

**我正在传送大量数据，可是当我 `recv()` 时，它一次只收到 536 字节或 1460 字节。可是如果我在本地机器上运行，它就会一次收到所有的数据。这是怎么回事呢？**

你碰到了 MTU，也就是物理介质所能处理的最大尺寸。在本地机器上，你使用的是回环设备，它可以处理 8K 或更多，没有问题。但是在以太网上，它只能处理 1500 字节（包含头部），所以你碰到了这个限制。通过调制解调器（modem）的话，MTU 是 576（同样包含头部），你碰到的限制更低。

首先，你必须确保所有的数据都已送出。（细节请看 [`sendall()`](advanced_tech/bu_wan_zheng_chuan_song_de_hou_xu_chu_li.md) 函数的实现。）确定之后，你需要在循环中调用 `recv()`，直到读取完所有的数据。

关于使用多次 `recv()` 调用来接收完整数据包的细节，请阅读[数据封装之子](advanced_tech/zi_liao_feng_zhuang.md)一节。

**我用的是 Windows，没有 `fork()` 系统调用，也没有任何 `struct sigaction`，该怎么办呢？**

如果它们在任何地方，那就会在 POSIX 库里，它可能附带在你的编译器中。因为我没有 Windows 机器，所以我真的无法告诉你答案，不过我似乎记得微软有一个 POSIX 兼容层，`fork()` 会在那里。（甚至 `sigaction` 可能也在。）

在 VC++ 附带的帮助中搜索“fork”或“POSIX”，看它是否能给你什么线索。

如果这完全行不通，就丢掉 `fork()`/`sigaction` 这些东西，用 Win32 中的等价物来取代：`CreateProcess()`。我不知道如何使用 `CreateProcess()`，它需要无数个参数，不过 VC++ 附带的文档中应该会有说明。

**我在防火墙后面，我该如何让防火墙外面的人知道我的 IP 地址，好让他们可以连接到我的机器呢？**

不幸的是，防火墙的目的就是要防止外面的人连接到防火墙里面的机器，所以允许他们这么做，基本上会被视为安全漏洞。

但这不是说完全没救了。首先，如果防火墙有做某种伪装（masquerading）或 NAT 之类的事情，你通常还是可以 `connect()` 穿过防火墙。只要将你的程序设计成总是由你来发起连接，这样就没问题了。

如果这样还不满意，你可以请你的系统管理员在防火墙上开个洞，好让人们可以连接到你。防火墙可以通过它的 NAT 软件，或通过代理（proxy）之类的东西，将连接转发给你。

要知道，防火墙上的洞不可掉以轻心。你必须确保不会让坏人访问内部网络；如果你是新手，要让软件安全，比你想象中困难得多。

不要让你的系统管理员生我的气。`;-)`

**我该如何写一个数据包嗅探器（packet sniffer）呢？我该如何将我的以太网接口设为混杂模式（promiscuous mode）呢？**

给不清楚的人说明一下，当网卡处于“混杂模式”时，它会将*所有的*数据包转送给操作系统，而不只是那些发给这台机器的数据包。（我们这里谈的是以太网层的地址，而不是 IP 地址，不过因为以太网比 IP 更底层，所以实际上所有的 IP 地址也都会被转送。更多信息请看[底层漫谈与网络理论](whatissocket/di_ceng_man_tan_yu_wang_lu_li_lun.md)一节。）

这就是数据包嗅探器运作的基础。它将接口设为混杂模式，然后操作系统就会收到经过网线的每一个数据包。你会有某种类型的 socket，可以从中读取这些数据。

不幸的是，这个问题的答案因平台而异，不过如果你用 Google 搜索，例如“windows promiscuous ioctl”，你大概会找到一些东西。至于 Linux，也有一个[看起来很有用的 Stack Overflow 讨论](https://stackoverflow.com/questions/21323023/)。

**我该如何为 TCP 或 UDP socket 设置自定义的超时值呢？**

这取决于你的系统。你可以在网上搜索 `SO_RCVTIMEO` 与 `SO_SNDTIMEO`（与 `setsockopt()` 一起使用），看看你的系统是否支持这样的功能。

Linux 的 man 手册建议使用 `alarm()` 或 `setitimer()` 作为替代。

**我该如何知道有哪些端口可以使用呢？有没有“官方的”端口号列表呢？**

通常这不是问题。如果你正在写，比方说，一个网页服务器，那么让你的软件使用众所周知的端口 80 是个好主意。如果你只是要写自己专用的服务器，那么随机选择一个端口（不过要大于 1023），然后试试看。

如果端口已经在使用中，当你尝试 `bind()` 时会得到“Address already in use”错误。那就选择另一个端口。（让你软件的用户可以通过配置文件或命令行参数来指定其它的端口，是个好主意。）

有一个由互联网号码分配局（IANA，Internet Assigned Numbers Authority）维护的[官方端口号列表](https://www.iana.org/assignments/port-numbers)。某个端口（大于 1023）在该列表中，并不代表你不能使用它。例如，Id Software 的 DOOM 使用的端口，跟“mdqs”一样，不管那是什么东西。重要的是，当你想要使用该端口时，*在同一台机器上*没有别人正在使用它。
