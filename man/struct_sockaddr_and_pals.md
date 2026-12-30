# struct sockaddr and pals

处理 internet addresses 的数据结构

## 函数原型

```c
#include <netinet/in.h>

// 全部指向 socket address structures 的指针，通常会在各种函数或 system calls 使用以前，
// 转型为对相对应类型的指针：

struct sockaddr {
    unsigned short    sa_family;    // address family, AF_xxx
    char              sa_data[14];  // 14 bytes 的 protocol address
};

// IPv4 AF_INET sockets:

struct sockaddr_in {
    short            sin_family;   // 例如：AF_INET, AF_INET6
    unsigned short   sin_port;     // 例如：htons(3490)
    struct in_addr   sin_addr;     // 参考下列的 struct in_addr
    char             sin_zero[8];  // 若你想要的话，将这个设置为零
};

struct in_addr {
    unsigned long s_addr;          // 用 inet_pton() 载入
};


// IPv6 AF_INET6 sockets:

struct sockaddr_in6 {
    u_int16_t       sin6_family;   // address family, AF_INET6
    u_int16_t       sin6_port;     // port number, Network Byte Order
    u_int32_t       sin6_flowinfo; // IPv6 flow 信息
    struct in6_addr sin6_addr;     // IPv6 address
    u_int32_t       sin6_scope_id; // Scope ID
};

struct in6_addr {
    unsigned char   s6_addr[16];   // 用 inet_pton() 载入
};


// 承载 socket address 的 structure，要足以承载
// struct sockaddr_in 或 struct sockaddr_in6 data：

struct sockaddr_storage {
    sa_family_t  ss_family;     // address family

    // 这个全部都是填充的内容，依据实现而定，请忽略它：
    char      __ss_pad1[_SS_PAD1SIZE];
    int64_t   __ss_align;
    char      __ss_pad2[_SS_PAD2SIZE];
};
```

## 说明

对于 internet address 全部的 syscalls 及函数都有基本的数据结构，通常你会用 getaddinfo() 填好这些数据结构，然后当你需要时，就可以读取它们。

印象中，struct sockaddr\_in 与 struct sockaddr\_in6 会共用相同的 struct sockaddr 起始数据结构，而你能自由地将一种类型转型为另一种类型，除非你到了宇宙的尽头，不然是不会有任何问题的。

宇宙的尽头这件事只是开个玩笑 ... 若当你将 struct sockaddr\_in _转型为 struct sockaddr_ 时已经到了宇宙的尽头，那我保证这必定纯属巧合，所以你根本不用担心这件事啦。

恩，还要记得一点，如果一个函数允许你代入一个 struct sockaddr _参数时，你就可以放心地将你的 struct sockaddr\_in_、struct sockaddr\_in6 _或 struct sockadd\_storage_ 转型成这个类型。

struct sockaddr\_in 是 IPv4 addresses（例如："192.0.2.10"）在用的数据结构，它承载了一个 address family (AF\_INET)：在 sin\_port 有一个 port，而在 sin\_addr 有一个 IPv4 address in sin\_addr。

还有 struct sockadd\_in 中的 sin\_zero 字段，有些人认为这个一定要设置成零，但有些人认为不用设置任何值（Linux 文件一点也没有提过这件事），而且设置成零似乎没有实际的用途。不过如果你喜欢，还是可以用 memset() 将它设置为零。

目前 struct in\_addr 在不同的系统上是个怪东西，有时候它是疯狂的大总汇（crazy union），有各种 #define 与一堆鬼东西。不过你该做的只是用这个 structure 的 s\_addr 字段，因为多数的系统只会实现这个字段。

struct sockadd\_in6 与 struct in6\_addr 不仅都适用于 IPv6，而且都非常相似。

当你试著写与 IP 版本无关的程序时，struct sockaddr\_storage 是你可以传递给 accept() 或 recvfrom() 的数据结构，而且你不需知道新的 address 是走 IPv4 或 IPv6 协议。数据结构 struct sockaddr\_storage 不像原本小小的 struct sockaddr，而是大到足以承载两种类型。

## 示例

```c
// IPv4:

struct sockaddr_in ip4addr;
int s;

ip4addr.sin_family = AF_INET;
ip4addr.sin_port = htons(3490);
inet_pton(AF_INET, "10.0.0.1", &ip4addr.sin_addr);

s = socket(PF_INET, SOCK_STREAM, 0);
bind(s, (struct sockaddr*)&ip4addr, sizeof ip4addr);
// IPv6:

struct sockaddr_in6 ip6addr;
int s;

ip6addr.sin6_family = AF_INET6;
ip6addr.sin6_port = htons(4950);
inet_pton(AF_INET6, "2001:db8:8714:3a90::12", &ip6addr.sin6_addr);

s = socket(PF_INET6, SOCK_STREAM, 0);
bind(s, (struct sockaddr*)&ip6addr, sizeof ip6addr);
```

## 参考

accept(), bind(), connect(), inet\_aton(), inet\_ntoa()
