# 3.3. 数据结构（struct）

很好，终于讲到这里了，该是谈谈编程的时候了。在本节，我会介绍 socket 接口使用的各种数据类型，因为它们有些真的很难搞懂。

首先是最简单的：socket 描述符（socket descriptor）。Socket 描述符的类型如下：

```c
int
```

就是一般的 `int`。

从这里开始会变得有点奇怪，所以先读过去就好，请多担待。

我的第一个 Struct™——`struct addrinfo`。这个结构体是比较近期的发明，用来准备之后要用的 socket 地址结构体，也用在主机名（host name）及服务名（service name）的查询。等到后面实际使用时，你就会比较有概念，现在只需要知道，它是你在建立连接时最先会用到的东西之一。

```c
struct addrinfo {
    int              ai_flags;     // AI_PASSIVE、AI_CANONNAME 等
    int              ai_family;    // AF_INET、AF_INET6、AF_UNSPEC
    int              ai_socktype;  // SOCK_STREAM、SOCK_DGRAM
    int              ai_protocol;  // 用 0 表示“任意”
    size_t           ai_addrlen;   // ai_addr 的大小，单位是字节
    struct sockaddr *ai_addr;      // struct sockaddr_in 或 _in6
    char            *ai_canonname; // 完整的规范主机名

    struct addrinfo *ai_next;      // 链表的下一个节点
};
```

你会先在这个结构体中填入一些内容，然后调用 `getaddrinfo()`。它会返回一个指针，指向一个由这些结构体组成的新链表，里面已经填好了你所需要的东西。

你可以在 `ai_family` 字段中强制使用 IPv4 或 IPv6，或者将它设为 `AF_UNSPEC`，表示两者都可以。这很酷，因为这样你的代码就可以不用管 IP 的版本。

要注意的是，这是个链表：`ai_next` 指向下一个元素，可能会有多个结果让你选择。我会使用第一个能用的结果，不过你可能会有不同的业务需求；老兄，我又不是什么都知道！

你会看到 `struct addrinfo` 中的 `ai_addr` 字段是一个指向 `struct sockaddr` 的指针。从这里开始，我们要深入 IP 地址结构体内部的细节。

你通常不需要自己填写这些结构体；大多数时候，调用 `getaddrinfo()` 帮你填好 `struct addrinfo` 就够了。然而，你*还是*必须查看这些 `struct` 的内部才能取出其中的值，所以我在这里进行说明。

（还有，在发明 `struct addrinfo` 以前写的代码，我们都是手动填写这些东西，所以你会看到外面有很多 IPv4 的代码就是这么做的。你知道的，本教程的旧版也是这样。）

有些 `struct` 是 IPv4 的，有些是 IPv6 的，有些则两者都适用。我会注明它们属于哪一种。

总之，`struct sockaddr` 存放了许多种 socket 的地址信息。

```c
struct sockaddr {
    unsigned short    sa_family;    // 地址族，AF_xxx
    char              sa_data[14];  // 14 字节的协议地址
};
```

`sa_family` 可以是很多种东西，不过在本教程中，它会是 `AF_INET`（IPv4）或 `AF_INET6`（IPv6）。`sa_data` 包含了 socket 的目的地址与端口号。这样很不方便，因为你不会想要手动将地址塞进 `sa_data` 里。

为了处理 `struct sockaddr`，程序员创建了一个对应的结构体：`struct sockaddr_in`（“in”代表“Internet”），用在 IPv4。

而*重点*来了：指向 `struct sockaddr_in` 的指针可以强制转换（cast）为指向 `struct sockaddr` 的指针，反之亦然。所以即使 `connect()` 需要的是 `struct sockaddr*`，你还是可以使用 `struct sockaddr_in`，然后在最后一刻再转换它！

```c
// （仅限 IPv4——IPv6 请见 struct sockaddr_in6）

struct sockaddr_in {
    short int          sin_family;  // 地址族，AF_INET
    unsigned short int sin_port;    // 端口号
    struct in_addr     sin_addr;    // 互联网地址
    unsigned char      sin_zero[8]; // 补足到与 struct sockaddr 相同的大小
};
```

这个结构体让你可以轻松引用 socket 地址的各个成员。要注意的是，`sin_zero`（这是用来将结构体填充到 `struct sockaddr` 的长度）应该用 `memset()` 函数全部设为零。还有，`sin_family` 对应到 `struct sockaddr` 中的 `sa_family`，并应该设为“`AF_INET`”。最后，`sin_port` 必须是*网络字节序*（用 `htons()`！）。

让我们再深入一点！你看到 `sin_addr` 字段是一个 `struct in_addr`。那是什么？好，不是我要夸张，不过它是有史以来最恐怖的 union（联合体）之一：

```c
// （仅限 IPv4——IPv6 请见 struct in6_addr）

// 互联网地址（因历史原因而做成结构体）
struct in_addr {
    uint32_t s_addr; // 这是 32 位整数（4 字节）
};
```

哇！嗯，它*以前*是 union，不过那段日子似乎已经过去了。谢天谢地。因此，若你声明了类型为 `struct sockaddr_in` 的 `ina`，那么 `ina.sin_addr.s_addr` 就会引用到 4 字节的 IP 地址（网络字节序）。要注意的是，即使你的系统仍然在 `struct in_addr` 使用那个可怕的 union，你依然可以用跟我上面一模一样的方式引用到 4 字节的 IP 地址（这要归功于 `#define`）。

那么 IPv6 呢？它也有类似的 `struct`：

```c
// （仅限 IPv6——IPv4 请见 struct sockaddr_in 与 struct in_addr）

struct sockaddr_in6 {
    u_int16_t       sin6_family;   // 地址族，AF_INET6
    u_int16_t       sin6_port;     // 端口号，网络字节序
    u_int32_t       sin6_flowinfo; // IPv6 流信息
    struct in6_addr sin6_addr;     // IPv6 地址
    u_int32_t       sin6_scope_id; // 作用域 ID（Scope ID）
};

struct in6_addr {
    unsigned char   s6_addr[16];   // IPv6 地址
};
```

要注意 IPv6 有一个 IPv6 地址与一个端口号，就像 IPv4 有一个 IPv4 地址与一个端口号一样。

还要注意的是，我暂时不打算介绍 IPv6 的流信息（flow information）或作用域 ID（Scope ID）字段…… 这只是一份入门教程嘛。`:-)`

最后但同样重要的是另一个简单的结构体 `struct sockaddr_storage`，它的设计大到足以容纳 IPv4 与 IPv6 的结构体。你看，对于某些调用，你有时无法事先知道它会用 IPv4 还是 IPv6 地址来填写你的 `struct sockaddr`。所以你传入这个对应的结构体，它与 `struct sockaddr` 非常类似，只是比较大，然后再将它转换为你所需的类型：

```c
struct sockaddr_storage {
    sa_family_t  ss_family;     // 地址族

    // 以下都是填充，依实现而定，请忽略：
    char      __ss_pad1[_SS_PAD1SIZE];
    int64_t   __ss_align;
    char      __ss_pad2[_SS_PAD2SIZE];
};
```

重点是你可以在 `ss_family` 字段看到地址族（address family），检查它是 `AF_INET` 还是 `AF_INET6`（IPv4 还是 IPv6）。之后如果你想要，就可以将它转换为 `struct sockaddr_in` 或 `struct sockaddr_in6`。
