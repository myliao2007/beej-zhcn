# 5.7. send() 与 recv()——宝贝，跟我说说话！

这两个函数是用来通过 stream sockets 或已连接的 datagram sockets 进行通信。若你想要使用一般的、未连接的 datagram sockets，你会需要参考后面的 [`sendto()` 与 `recvfrom()`](sendto_yu_recvfrom__lai_dian_dgram.md) 一节。

> 有件事对你来说可能是（也可能不是）新知识：它们是*阻塞*（blocking）的调用。也就是说，`recv()` 会*阻塞*，直到有数据可以接收为止。“可是‘阻塞’到底是什么意思？！”意思是你的程序会停在那里，停在那个系统调用上，直到有人送东西给你。（那句话里的“停”，操作系统技术人员的行话其实叫做*睡眠*（sleep），所以我可能会交替使用这些说法。）如果你要送出的东西因为某些原因塞住了，`send()` 也可能会阻塞，不过这比较少见。我们会在[后面再回来谈这个概念](../advanced_tech/blockingff08_zu_sai_ff09.md)，并讨论在需要时如何避免它。

`send()` 调用如下：

```c
int send(int sockfd, const void *msg, int len, int flags);
```

`sockfd` 是你想要送数据过去的 socket 描述符（不论它是 `socket()` 返回的，还是你用 `accept()` 取得的）。`msg` 是一个指针，指向你想要传送的数据，而 `len` 是该数据以字节为单位的长度。`flags` 设置为 `0` 就好。（更多关于 flags 的信息请见 `send()` 的 man 手册。）

示例代码如下：

```c
char *msg = "Beej was here!";
int len, bytes_sent;
.
.
.
len = strlen(msg);
bytes_sent = send(sockfd, msg, len, 0);
.
.
.
```

`send()` 会返回实际送出的字节数，*这可能会少于你要它送出的数量！*你看，有时候你叫它送出一大堆数据，而它就是无法处理这么多。它会尽可能地将数据送出，并相信你之后会再送出剩下的部分。请记住，如果 `send()` 返回的值与 `len` 的值不符，你就需要负责再送出字符串剩下的部分。好消息是：如果数据包很小（大约小于 1K），它*大概*能一次就把全部的东西送出去。同样地，错误时会返回 `-1`，并将 `errno` 设置为错误码。

`recv()` 调用在许多方面都很类似：

```c
int recv(int sockfd, void *buf, int len, int flags);
```

`sockfd` 是要读取的 socket 描述符，`buf` 是存放读取内容的缓冲区（buffer），`len` 是缓冲区的最大长度，而 `flags` 一样可以设置为 `0`。（关于 flags 的信息请见 `recv()` 的 man 手册。）

`recv()` 会返回实际读到缓冲区的字节数，错误时则返回 `-1`（并设置相应的 `errno`）。

等等！`recv()` 可能会返回 `0`。这只代表一件事：远程那边已经关闭了与你的连接！返回 `0` 就是 `recv()` 让你知道这件事的方式。

这样很简单，不是吗？你现在可以在 stream sockets 上来回传送数据了！嘻嘻！你是 Unix 网络程序员了！
