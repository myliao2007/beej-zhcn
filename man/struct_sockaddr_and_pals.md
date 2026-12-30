# 9.24. struct sockaddr and pals

用来处理互联网地址的结构体

## 函数原型

```c
#include <netinet/in.h>

// 所有指向 socket 地址结构体的指针，在用于各种函数
// 与系统调用之前，通常都会先强制转换为
// 指向这个类型的指针：

struct sockaddr {
    unsigned short    sa_family;    // 地址族，AF_xxx
    char              sa_data[14];  // 14 字节的协议地址
};


// IPv4 AF_INET sockets：

struct sockaddr_in {
    short            sin_family;   // 例如 AF_INET、AF_INET6
    unsigned short   sin_port;     // 例如 htons(3490)
    struct in_addr   sin_addr;     // 见下面的 struct in_addr
    char             sin_zero[8];  // 如果你想要，可以将它清为零
};

struct in_addr {
    unsigned long s_addr;          // 用 inet_pton() 填入
};


// IPv6 AF_INET6 sockets：

struct sockaddr_in6 {
    u_int16_t       sin6_family;   // 地址族，AF_INET6
    u_int16_t       sin6_port;     // 端口号，网络字节序
    u_int32_t       sin6_flowinfo; // IPv6 流信息
    struct in6_addr sin6_addr;     // IPv6 地址
    u_int32_t       sin6_scope_id; // 作用域 ID（Scope ID）
};

struct in6_addr {
    unsigned char   s6_addr[16];   // 用 inet_pton() 填入
};


// 通用的 socket 地址容器结构体，大到足以容纳
// struct sockaddr_in 或 struct sockaddr_in6 的数据：

struct sockaddr_storage {
    sa_family_t  ss_family;     // 地址族

    // 以下都是填充，依实现而定，请忽略：
    char      __ss_pad1[_SS_PAD1SIZE];
    int64_t   __ss_align;
    char      __ss_pad2[_SS_PAD2SIZE];
};
```

## 说明

这些是所有处理互联网地址的系统调用与函数的基本结构体。你通常会使用 `getaddrinfo()` 来填写这些结构体，然后在需要时读取它们。

在内存中，`struct sockaddr_in` 与 `struct sockaddr_in6` 的开头结构与 `struct sockaddr` 相同，你可以自由地将一种类型的指针强制转换为另一种，不会有任何伤害，除了可能会导致宇宙毁灭。

宇宙毁灭这件事只是开玩笑的…… 如果在你将 `struct sockaddr_in*` 强制转换为 `struct sockaddr*` 时，宇宙真的毁灭了，我保证那纯粹是巧合，你根本不用担心。

所以，请记住，每当一个函数说它接受 `struct sockaddr*` 时，你都可以轻松又安全地，将你的 `struct sockaddr_in*`、`struct sockaddr_in6*` 或 `struct sockaddr_storage*` 强制转换为该类型。

`struct sockaddr_in` 是用于 IPv4 地址（例如“192.0.2.10”）的结构体。它存放了地址族（`AF_INET`）、`sin_port` 中的端口，以及 `sin_addr` 中的 IPv4 地址。

`struct sockaddr_in` 中还有这个 `sin_zero` 字段，有些人声称它必须设置为零。其他人则没有对它做任何声称（Linux 文档甚至完全没有提到它），而且将它设置为零，似乎其实并不必要。所以，如果你想要，就用 `memset()` 将它设置为零吧。

至于 `struct in_addr`，它在不同的系统上是只奇怪的野兽。有时候，它是一个疯狂的 `union`，里面有各种 `#define` 与其它乱七八糟的东西。不过你应该做的，是只使用这个结构体中的 `s_addr` 字段，因为许多系统只实现了那一个。

`struct sockaddr_in6` 与 `struct in6_addr` 非常类似，只是它们用于 IPv6。

`struct sockaddr_storage` 是一个结构体，当你试着编写与 IP 版本无关的代码，而且不知道新的地址会是 IPv4 还是 IPv6 时，你可以将它传给 `accept()` 或 `recvfrom()`。与原本小小的 `struct sockaddr` 不同，`struct sockaddr_storage` 结构体大到足以容纳这两种类型。

## 示例

```c
// IPv4：

struct sockaddr_in ip4addr;
int s;

ip4addr.sin_family = AF_INET;
ip4addr.sin_port = htons(3490);
inet_pton(AF_INET, "10.0.0.1", &ip4addr.sin_addr);

s = socket(PF_INET, SOCK_STREAM, 0);
bind(s, (struct sockaddr*)&ip4addr, sizeof ip4addr);
```

```c
// IPv6：

struct sockaddr_in6 ip6addr;
int s;

ip6addr.sin6_family = AF_INET6;
ip6addr.sin6_port = htons(4950);
inet_pton(AF_INET6, "2001:db8:8714:3a90::12", &ip6addr.sin6_addr);

s = socket(PF_INET6, SOCK_STREAM, 0);
bind(s, (struct sockaddr*)&ip6addr, sizeof ip6addr);
```

## 参考

[`accept()`](accept.md)、[`bind()`](bind.md)、[`connect()`](connect.md)、[`inet_aton()`](inetntoa_-_inetaton_-_inetaddr.md)、[`inet_ntoa()`](inetntoa_-_inetaton_-_inetaddr.md)
