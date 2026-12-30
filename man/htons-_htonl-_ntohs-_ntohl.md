# htons(), htonl(), ntohs(), ntohl()

将多字节整数类型（multi-byte integer types）由 host byte order 转换为 network byte order

## 函数原型

```c
#include <netinet/in.h>

uint32_t htonl(uint32_t hostlong);
uint16_t htons(uint16_t hostshort);
uint32_t ntohl(uint32_t netlong);
uint16_t ntohs(uint16_t netshort);
```

## 说明

这真的只是来乱的，不同的电脑在多字节整数（比如：任何比字符长的整数）都用不同的 byte orderings（字节顺序）。结果变成，如果你从 Intel 主机用 send() 送出一个两 bytes 的 short int 给 Mac 主机（我是指在它们都成为 Intel 架构以前的事了），在一台电脑上认为是 1 的数值，到了另一台电脑上却可能是 256，反之亦然。

避免这个问题的方法是请大家抛开这些差异，并同意 Motorola 与 IBM 才是正道，而 Intel 的方法是旁门左道。所以我们应该在送出数据以前，先将我们的 byte ordering 转换为 "big-endian"，因为 Intel 是 "little-endian" 的电脑。我们将偏好的 byte order 称为 "Network Byte Order" 是很正确的，所以这些函数会将你电脑的 byte order 转换为 network byte order，然后对方再转回来。

（这表示在 Intel 电脑上，这些函数旋转了全部的 bytes 顺序，而在 PowerPC 上，它们什么都不用做，因为 PowerPC 就是以 Network Byte Order 的方式存储数据。但无论如何你的代码应该每次都要用这些函数，因为有人可能会想在 Intel 电脑上执行你的程序，而你的程序还是得正常运作。）

注意，相关的类型是 32-bit（4 byte，可能是 int）与 16-bit（2 byte，很有可能是 short）的数值。64-bit 的电脑可能有一个 htonll() 来转换 64-bit 的整数，但是我还没看过，你可以自己写一个。

不管怎样，这些函数运作的方式就是，你要先决定是从（你电脑的）host byte order 转换，还是从 network byte order 转换。如果是从 "host"，那你要调用的函数开头就是 "h"，否则就是 network 的 "n"。中间的函数名称永远都是 "to"，因为你是从某一种顺序转换到（"to"）另一种，而倒数第二个字母表示你要转换的目的格式。最后的字母就是数据的大小，"s" 表示 short、"l" 表示 long，如下所示：

```c
htons()   host to network short
htonl()   host to network long
ntohs()   network to host short
ntohl()   network to host long
```

## 返回值

每个函数返回转换过的值

## 示例

```
uint32_t some_long = 10;
uint16_t some_short = 20;

uint32_t network_byte_order;

// 转换与传送
network_byte_order = htonl(some_long);
send(s, &network_byte_order, sizeof(uint32_t), 0);

some_short == ntohs(htons(some_short)); // 这行判断式为真
```
