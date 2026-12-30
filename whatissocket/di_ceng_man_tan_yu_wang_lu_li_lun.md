# 2.2. 底层漫谈与网络理论

既然我刚刚提到了协议的分层，那就该来谈谈网络到底是如何运作的，并且举一些例子说明 `SOCK_DGRAM` 数据包是如何打造的。实际上，你大概可以跳过这一节。不过，这是很好的背景知识。

![数据封装](../.gitbook/assets/encapsulation_packet.png)

嘿！孩子们，该是学习*数据封装*（Data Encapsulation）的时候了！这非常非常重要。它重要到如果你来我们奇科州立大学（Chico State）上网络课程，说不定就能学到它 `;-)`。基本上它是这么说的：一个数据包诞生了，第一个协议（例如 TFTP 协议）用一个头部（header，偶尔还有尾部 footer）将数据包包装（“封装”）起来，然后下一个协议（例如 UDP）将全部的东西（包含 TFTP 头部）再封装一次，接着再由下一个协议（IP）封装一次，最后由硬件（物理）层上的协议（例如以太网，Ethernet）再封装一次。

当另一台电脑收到数据包时，硬件会剥掉以太网头部，内核会剥掉 IP 与 UDP 头部，TFTP 程序会剥掉 TFTP 头部，最后终于取得数据。

现在我终于可以谈谈声名狼藉的*分层网络模型*（Layered Network Model，亦称“ISO/OSI”）。这个网络模型描述了一个网络功能的体系，它比其它模型有许多优点。例如，你可以写出完全一样的 socket 程序，而不用管数据在物理上是怎么传送的（串口、细缆以太网、AUI，随便什么），因为在底层的程序会帮你处理这件事。实际的网络硬件与拓扑对 socket 程序员而言是透明的。

不啰嗦，我直接列出这个完整模型的分层。网络课考试时要记住这些：

* 应用层（Application）
* 表示层（Presentation）
* 会话层（Session）
* 传输层（Transport）
* 网络层（Network）
* 数据链路层（Data Link）
* 物理层（Physical）

物理层就是硬件（串口、以太网等）。而应用层则是你所能想象离物理层最远的地方，这是用户与网络互动的地方。

其实，这个模型实在太通用了，如果你真的想要的话，或许还可以拿它当汽车修理指南来用。与 Unix 比较一致的分层模型可能是：

* 应用层（Application Layer：*telnet、ftp 等*）
* 主机到主机的传输层（Host-to-Host Transport Layer：*TCP、UDP*）
* 互联网层（Internet Layer：*IP 与路由*）
* 网络接入层（Network Access Layer：*以太网、Wi-Fi，诸如此类*）

此时，你或许能看出这几层是如何对应到原始数据的封装。

看看打造一个简单的数据包需要多少工作？天啊！而且你还得自己用“`cat`”输入数据包的头部！开玩笑的啦。对于 stream sockets，你需要做的只有用 `send()` 将数据送出。对于 datagram sockets，你需要做的只有用你所选择的方式封装数据包，然后用 `sendto()` 送出。内核会自动帮你加上传输层与互联网层，而硬件会处理网络接入层。啊，现代科技。

我们短暂的网络理论之旅就到此结束。喔对了，我忘记告诉你我想要谈的关于路由（routing）的所有事情：什么都没有！没错，我完全不打算谈它。路由器（router）会剥开数据包到 IP 头部，查询它的路由表（routing table），*巴拉巴拉巴拉*。如果你真的真的很在意，就去看 [IP RFC](https://tools.ietf.org/html/rfc791)。如果你永远都没学过它，嗯，你还是会活得好好的。

译注：

若读者想要深入了解互联网或 TCP/IP 观念，以下是译者推荐的参考文献，这些都是网络 TCP/IP 观念的经典著作。

\[C1] Behrouz Forouzan, [TCP/IP Protocol Suite](http://www.google.com/url?q=http%3A%2F%2Fwww.amazon.com%2Fgp%2Fproduct%2F0073376043%2Fref%3Das\_li\_tf\_tl%3Fie%3DUTF8%26camp%3D1789%26creative%3D9325%26creativeASIN%3D0073376043%26linkCode%3Das2%26tag%3Dapla0fb9-20\&sa=D\&sntz=1\&usg=AOvVaw0aBv4fWUC2rKA373nsWVhh), 4 edition, Mcgraw-Hill Inc., 2009.

\[C2] Kevin R. Fall and W. Richard Stevens, [TCP/IP Illustrated, The Protocols](http://www.google.com/url?q=http%3A%2F%2Fwww.amazon.com%2Fgp%2Fproduct%2F0321336313%2Fref%3Das\_li\_tf\_tl%3Fie%3DUTF8%26camp%3D1789%26creative%3D9325%26creativeASIN%3D0321336313%26linkCode%3Das2%26tag%3Dapla0fb9-20\&sa=D\&sntz=1\&usg=AOvVaw0a8x8MjgHUvYM-WuYeuOX0), Vol. 1, 2 edition, Addison-Wesley Inc., 2011.

\[C3] Douglas E. Comer, [Internetworking with TCP/IP principles, protocols, and architecture](http://www.google.com/url?q=http%3A%2F%2Fwww.amazon.com%2Fgp%2Fproduct%2F013608530X%2Fref%3Das\_li\_tf\_tl%3Fie%3DUTF8%26camp%3D1789%26creative%3D9325%26creativeASIN%3D013608530X%26linkCode%3Das2%26tag%3Dapla0fb9-20\&sa=D\&sntz=1\&usg=AOvVaw2DXvVtfo6LzZM1bNzZWRd8), Vol. 1, 6 edition, Pearson education Inc., 2013.

\[C4] Pat Eyler, Networking Linux: A Practical Guide to TCP/IP, New Riders Inc., 2001.
