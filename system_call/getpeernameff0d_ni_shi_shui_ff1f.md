# 5.10. getpeername()——你是谁？

这个函数很简单。

它太简单了，我几乎不想给它一个自己的章节，不过还是给了。

`getpeername()` 函数会告诉你，已连接的 stream socket 的另一端是谁。函数原型如下：

```c
#include <sys/socket.h>

int getpeername(int sockfd, struct sockaddr *addr, int *addrlen);
```

`sockfd` 是已连接的 stream socket 的描述符，`addr` 是一个指向 `struct sockaddr`（或 `struct sockaddr_in`）的指针，它会存放连接另一端的信息，而 `addrlen` 是一个指向 `int` 的指针，应该将它初始化为 `sizeof *addr` 或 `sizeof(struct sockaddr)`。

函数在错误时返回 `-1`，并设置相应的 `errno`。

一旦你取得了对方的地址，你就可以用 `inet_ntop()`、`getnameinfo()` 或 `gethostbyaddr()` 来打印或取得更多的信息。不，你无法取得他们的登录名。（好好好，如果另一台电脑运行着 ident 守护进程（daemon），是有可能的。不过，这已经超出本教程的范围。更多信息请参考 [RFC 1413](https://tools.ietf.org/html/rfc1413)。）
