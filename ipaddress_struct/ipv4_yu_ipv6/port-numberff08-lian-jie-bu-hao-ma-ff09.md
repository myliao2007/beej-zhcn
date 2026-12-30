# 3.1.2. Port Number（端口号）

如果你还记得，我之前跟你说过[分层网络模型](../../whatissocket/di_ceng_man_tan_yu_wang_lu_li_lun.md)，它将互联网层（IP）与主机到主机的传输层（TCP 与 UDP）分开。请先跟上这部分的进度，再看下一段。

原来，除了（IP 层使用的）IP 地址之外，TCP（stream sockets）还使用另一种地址，而刚好 UDP（datagram sockets）也是。它就是*端口号*（port number）。这是一个 16 位的数字，就像是连接的本地地址一样。

可以把 IP 地址想成酒店的街道地址，而端口号就是房间号。这是个不错的比喻；或许以后我会再想一个跟汽车工业有关的比喻。

假设你想要用一台电脑同时处理收到的电子邮件与网页服务，你要如何在只有一个 IP 地址的电脑上区分这两者呢？

嗯，互联网上不同的服务都有不同的知名（well-known）端口号。你可以在[庞大的 IANA 端口列表](https://www.iana.org/assignments/port-numbers)中找到它们，或者若你用的是 Unix 系统，可以看 `/etc/services` 文件。HTTP（网页）是端口 80、telnet 是端口 23、SMTP 是端口 25，而 [DOOM](https://en.wikipedia.org/wiki/Doom_%281993_video_game%29) 这款游戏使用端口 666 等，诸如此类。1024 以下的端口通常被视为特殊端口，一般需要特殊的操作系统权限才能使用。

嗯，大概就是这样了！
