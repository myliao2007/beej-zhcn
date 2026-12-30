# 6. Client-Server（客户端-服务器）基础

宝贝，这是个客户端-服务器（client-server）的世界。网络上几乎所有的事情，都是客户端进程与服务器进程之间的对话。以 `telnet` 为例，当你用 telnet（客户端）连接到远程主机的端口 23 时，那台主机上的一个程序（称为 `telnetd`，服务器）就会活过来。它会处理进来的 telnet 连接，帮你显示登录提示等等。

![客户端与服务器的互动](../.gitbook/assets/client-server-interactive.png)

客户端与服务器之间的信息交换总结在上图中。

需要注意的是，客户端与服务器之间可以使用 `SOCK_STREAM`、`SOCK_DGRAM` 或任何其它方式（只要它们讲的是同一种语言）。一些不错的客户端-服务器例子有：`telnet`/`telnetd`、`ftp`/`ftpd` 或 `Firefox`/`Apache`。每次你使用 `ftp` 时，都会有一个远程程序 `ftpd` 来为你服务。

一台机器上通常只会有一个服务器，而该服务器会利用 `fork()` 来处理多个客户端。基本的流程是：服务器会等待连接，`accept()` 它，然后 `fork()` 出一个子进程（child process）来处理它。这就是我们在下一节的示例服务器所做的事情。
