# 2.1. 两种 Internet Sockets

这是什么？有两种 Internet sockets 吗？是的。喔不，我骗你的啦。其实有更多种，只是我不想吓唬你。这里我只打算讨论两种。只有这句话例外：我要告诉你，“Raw Sockets”（原始套接字）也是很强大的东西，你应该好好研究一下。

译注：

一般的 socket 只能读取传输层（transport layer）以上（不含）的数据，raw socket 一般用在设计 network sniffer，可以让应用程序取得网络数据包底层的数据（如 TCP 层、IP 层，甚至 link layer socket 可以读取到 link layer 层），并用以分析数据包。这份教程不会谈到这类的编程，有兴趣的读者可自行参考：[Unix Network Programming Vol. 1](http://www.google.com/url?q=http%3A%2F%2Fwww.amazon.com%2Fgp%2Fproduct%2F0131411551%2Fref%3Das\_li\_tf\_tl%3Fie%3DUTF8%26camp%3D1789%26creative%3D9325%26creativeASIN%3D0131411551%26linkCode%3Das2%26tag%3Dapla0fb9-20\&sa=D\&sntz=1\&usg=AOvVaw3WmiGfMTYE25kH5xUOzW7j)、[TCP/IP 网路程式实验与设计](http://www.google.com/url?q=http%3A%2F%2Fwww.books.com.tw%2Fexep%2Fassp.php%2Fmyliao2007%2Fproducts%2F0010384126%3Futm\_source%3Dmyliao2007%26utm\_medium%3Dap-books%26utm\_content%3Drecommend%26utm\_campaign%3Dap-201404\&sa=D\&sntz=1\&usg=AOvVaw1GRHMXp5KPC2PD7QXpxurF)或 [libpcap](http://www.google.com/url?q=http%3A%2F%2Fsourceforge.net%2Fprojects%2Flibpcap%2F\&sa=D\&sntz=1\&usg=AOvVaw0n\_SibM2GOKK\_PdgOj1kI3)。

好吧，不聊了。那到底是哪两种呢？一种是“Stream Sockets”（流式套接字），另一种是“Datagram Sockets”（数据报套接字），之后我们分别以“`SOCK_STREAM`”与“`SOCK_DGRAM`”来表示。Datagram sockets 有时也称为“无连接的 sockets”（connectionless sockets）。（虽然如果你真的想要，也可以对它们调用 `connect()`，请见后面的 [`connect()`](../system_call/connectff0c_hei_ff01_ni_hao_3002.md)。）

Stream sockets 是可靠的、双向连接的通信流。若你以“1、2”的顺序将两个项目输出到 socket，它们在另一端就会以“1、2”的顺序抵达。它们也不会出错。我非常确定它们不会出错，所以如果有人想反驳，我就会用手指塞住耳朵，然后唱*啦啦啦啦*。

什么会用到 stream sockets 呢？嗯，你应该听过 `telnet` 或 `ssh` 应用程序吧？它们就是使用 stream sockets。你输入的每个字符都必须按照你输入的顺序抵达，对吧？还有，网页浏览器使用的超文本传输协议（HTTP，Hypertext Transfer Protocol）也是使用 stream sockets 取得网页。的确，如果你 telnet 到一个网站的端口 80，输入“`GET / HTTP/1.0`”，然后按两下 Enter，它就会把 HTML 输出给你！

> 如果你没有安装 `telnet` 而且也不想安装，或者你的 `telnet` 对于要连接的对象很挑剔，本教程附带了一个类似 `telnet` 的程序，叫做 [`telnot`](https://beej.us/guide/bgnet/source/examples/telnot.c)。它应该足以应付本教程的所有需要。（要注意的是，telnet 其实是一个[有规范的网络协议](https://tools.ietf.org/html/rfc854)，而 `telnot` 完全没有实现这个协议。）

Stream sockets 是如何达成如此高质量的数据传输呢？它们用的是所谓的“传输控制协议”（The Transmission Control Protocol），也就是常见的“TCP”（TCP 的极详细信息请参考 [RFC 793](https://tools.ietf.org/html/rfc793)）。TCP 可以确保你的数据依序抵达而且不会出错。你以前可能听过“TCP”，它是“TCP/IP”中比较优秀的那一半，这里的“IP”是指“互联网协议”（Internet Protocol，请见 [RFC 791](https://tools.ietf.org/html/rfc791)）。IP 主要处理互联网路由（Internet routing），通常不负责数据的完整性。

酷喔。那 Datagram sockets 呢？为什么它们称为无连接呢？这到底是怎么回事？为什么它们不可靠？好，这里有一些事实：如果你送出一个数据报（datagram），它可能会抵达，也可能不按顺序抵达。而如果它抵达了，数据包里的数据就会是正确的。

译注：

TCP 会在传输层将上层送来的过大数据分割成多个 TCP 段（TCP segments），而 UDP 本身不会，UDP 是消息导向的（message oriented），若 UDP 消息过大时（整体数据包长度超过 MTU），则会由主机（host）或路由器（router）在 IP 层对数据包进行分片，将一个 IP packet 分割成多个 IP fragments。IP fragmentation 的缺点是，到达端的系统需要做 IP 数据包的重组，将多个 fragments 重组合并为原本的 IP 数据包，同时也会增加数据包丢失的可能性。如将一个 IP packet 分割成多个 IP fragments，只要其中一个 IP fragment 丢失了，到达端就会无法顺利重组 IP 数据包，因而造成数据包的丢失，若是高可靠度的应用，则上层协议需重送整个 packet 的数据。

Datagram sockets 也使用 IP 进行路由，不过它们不用 TCP，而是用“用户数据报协议”（User Datagram Protocol），也就是“UDP”（请见 [RFC 768](https://tools.ietf.org/html/rfc768)）。

为什么它们是无连接的？好，基本上，这是因为你不用像使用 stream sockets 那样维护一个打开的连接。你只需打造数据包、给它一个带有目的信息的 IP 头部，然后送出去，不需要连接。它们通常用在没有可用的 TCP 协议栈（TCP stack）时，或者偶尔丢几个数据包也不会世界末日的时候。这类应用程序的例子有：`tftp`（trivial file transfer protocol，简易文件传输协议，是 FTP 的小兄弟）、`dhcpcd`（一个 DHCP 客户端）、多人游戏、音频流、视频会议等。

“等一下！`tftp` 和 `dhcpcd` 是用来将二进制的应用程序从一台主机传输到另一台的！如果你希望应用程序抵达之后还能正常运行，数据就不能丢失啊！这是什么黑魔法？”

嗯，我的人类朋友，`tftp` 与类似的程序在 UDP 之上还有它们自己的协议。比如：tftp 协议规定，对于每个送出的数据包，接收端都必须送回一个数据包表示：“我收到了！”（一个“ACK”数据包）。若原数据包的发送端在（比方说）五秒内没有收到回应，它就会重送这个数据包，直到收到 ACK 为止。在实现可靠的 `SOCK_DGRAM` 应用程序时，这个确认的过程非常重要。

对于无需可靠的应用程序，如游戏、音频或视频，你只需忽略丢失的数据包，或者试着用技巧弥补回来。（雷神之锤（Quake）的玩家都知道，这个现象的专业术语叫做：*accursed lag*。在这里，“accursed”（受诅咒的）这个字代表任何极度不雅的字眼。）

为什么你会想用一个不可靠的底层协议？有两个理由：速度，还是速度。送出去就不管了，比起追踪哪些数据已安全抵达、确保它们依序排好等等，要快得多。如果你要传送聊天消息，TCP 很好；不过如果你每秒要送出全世界玩家的 40 个位置更新，也许丢掉一两个并没有太大关系，此时 UDP 就是个好选择。

译注：

stream（流式）socket 是指应用程序要传输的数据就如水流在水管中传输一般，经由这个 stream socket 流向目的地，由传输层负责处理数据丢失、依序送达等工作，确保应用程序所送出的数据能够可靠且依序抵达。应用程序若对数据有可靠与依序的需求时，使用 stream socket 就不用自行处理这类的工作。

datagram（数据报）socket 是基于消息导向的方式传送数据，应用程序送出的每笔数据会如平信的概念送出，由于转送数据包的路径可能会随着网络条件而改变，每笔数据抵达的顺序不一定会按照送出的顺序，并且如平信般，信件可能在递送过程丢失，而寄件人并无法知道是否递送成功。

初步简单知道应用这两种 sockets 的时机：当需要数据能完整送达目的地时，就使用 stream socket，若是部分数据丢失也无妨时，就可以使用 datagram socket。
