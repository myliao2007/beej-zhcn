# 9.12. htons(), htonl(), ntohs(), ntohl()

将多字节整数类型从主机字节序转换为网络字节序

## 函数原型

```c
#include <netinet/in.h>

uint32_t htonl(uint32_t hostlong);
uint16_t htons(uint16_t hostshort);
uint32_t ntohl(uint32_t netlong);
uint16_t ntohs(uint16_t netshort);
```

## 说明

为了让你非常不开心，不同的电脑在内部使用不同的字节序来存储它们的多字节整数（也就是任何大于 `char` 的整数）。结果就是，如果你将一个两字节的 `short int` 从 Intel 机器 `send()` 到 Mac（我是说在它们也变成 Intel 机器之前），一台电脑认为是数字 `1` 的东西，另一台会认为是数字 `256`，反之亦然。

解决这个问题的方法，是大家把歧见放在一边，同意 Motorola 与 IBM 的做法是对的，而 Intel 的做法比较奇怪，所以我们在送出数据之前，都会将字节序转换为“大端序”。因为 Intel 是“小端序”的机器，所以将我们偏好的字节序称为“网络字节序”，在政治上要正确得多。所以这些函数会将你本机的字节序转换为网络字节序，也可以再转换回来。

（这表示在 Intel 上，这些函数会交换所有的字节，而在 PowerPC 上它们什么都不做，因为字节已经是网络字节序了。不过你还是应该一律在代码中使用它们，因为可能有人会想要在 Intel 机器上编译它，并且仍然能正常运作。）

要注意的是，这里涉及的类型是 32 位（4 字节，大概是 `int`）与 16 位（2 字节，很可能是 `short`）的数字。

在各种系统上有 64 位的版本。如果你的系统有的话，请查看 `<endian.h>` 中的 [`htobe64()`](https://man.archlinux.org/man/htobe64) 函数以及它的亲戚们（MacOS 显然没有）。而 GCC 有[交换字节的内建函数](https://gcc.gnu.org/onlinedocs/gcc/Byte-Swapping-Builtins.html)，甚至可以支持到 128 位。[或者你可以自己写](https://beej.us/guide/bgnet/source/examples/htonll.c)，不过只有在小端序的机器上才需要真的进行交换！

总之，这些函数的运作方式是，你首先要决定，是要*从*主机（你机器的）字节序转换，还是从网络字节序转换。如果是“主机”，你要调用的函数的第一个字母就是“h”，否则就是代表“network”的“n”。函数名称的中间总是“to”，因为你是从一个转换“到”另一个，而倒数第二个字母表示你要转换*成*什么。最后一个字母是数据的大小，“s”代表 short，或“l”代表 long。因此：

| 函数        | 说明                                          |
| --------- | ------------------------------------------- |
| `htons()` | `h`ost `to` `n`etwork `s`hort（主机到网络，short） |
| `htonl()` | `h`ost `to` `n`etwork `l`ong（主机到网络，long）   |
| `ntohs()` | `n`etwork `to` `h`ost `s`hort（网络到主机，short） |
| `ntohl()` | `n`etwork `to` `h`ost `l`ong（网络到主机，long）   |

## 返回值

每个函数都会返回转换后的值。

## 示例

```c
uint32_t some_long = 10;
uint16_t some_short = 20;

uint32_t network_byte_order;

// 转换并送出
network_byte_order = htonl(some_long);
send(s, &network_byte_order, sizeof(uint32_t), 0);

some_short == ntohs(htons(some_short)); // 这个表达式为真
```
