# 5.8. sendto() 与 recvfrom()——用 DGRAM 风格跟我说说话

“这些都很好很棒，”我听到你说，“可是未连接的 datagram sockets 该怎么办呢？”没问题，朋友，我们正好有这个东西。

因为 datagram sockets 没有连接到远程主机，猜猜看，我们在送出数据包以前需要提供什么信息呢？没错！目的地址！请看：

```c
int sendto(int sockfd, const void *msg, int len, unsigned int flags,
           const struct sockaddr *to, socklen_t tolen);
```

如你所见，这个调用基本上与调用 `send()` 一样，只是多了两个额外的信息。`to` 是一个指向 `struct sockaddr` 的指针（它或许是另一个你在最后一刻才转换的 `struct sockaddr_in`、`struct sockaddr_in6` 或 `struct sockaddr_storage`），里面包含了目的 IP 地址与端口。`tolen` 说穿了就是一个 `int`，可以单纯地将它设置为 `sizeof *to` 或 `sizeof(struct sockaddr_storage)`。

要取得目的地址结构体，你大概会从 `getaddrinfo()` 或下面的 `recvfrom()` 得到它，或者你也可以手动填写。

如同 `send()`，`sendto()` 会返回实际送出的字节数（一样，这可能会少于你要它送出的数量！），错误时则返回 `-1`。

`recv()` 与 `recvfrom()` 也同样类似。`recvfrom()` 的函数原型如下：

```c
int recvfrom(int sockfd, void *buf, int len, unsigned int flags,
             struct sockaddr *from, int *fromlen);
```

一样，它跟 `recv()` 很像，只是多了几个字段。`from` 是一个指向本地 `struct sockaddr_storage` 的指针，它会被填入来源机器的 IP 地址与端口。`fromlen` 是一个指向本地 `int` 的指针，应该将它初始化为 `sizeof *from` 或 `sizeof(struct sockaddr_storage)`。当函数返回时，`fromlen` 会包含实际存放在 `from` 中的地址长度。

`recvfrom()` 会返回接收到的字节数，错误时则返回 `-1`（并设置相应的 `errno`）。

所以这里有个问题：为什么我们要用 `struct sockaddr_storage` 作为 socket 的类型呢？为什么不用 `struct sockaddr_in`？因为，你看，我们不想要把自己绑死在 IPv4 或 IPv6。所以我们使用通用的 `struct sockaddr_storage`，我们知道它大到两者都可以容纳。

（所以…… 这里有另一个问题：为什么 `struct sockaddr` 本身不够大，不能容纳任何地址呢？我们甚至还将通用的 `struct sockaddr_storage` 转换为通用的 `struct sockaddr`！看起来有点多此一举，对吧？答案是，它就是不够大，而我猜在这个时候更改它会有问题。所以他们就做了一个新的。）

记住，如果你对一个 datagram socket 调用 `connect()`，之后你就可以在所有的传输中直接使用 `send()` 与 `recv()`。Socket 本身仍然是 datagram socket，而数据包仍然使用 UDP，但是 socket 接口会自动帮你加上目的与来源信息。
