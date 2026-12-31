# 7.5. Serialization（序列化）：如何打包数据

你已经发现，要通过网络传送文字数据很简单，不过如果你想要送一些“二进制”的数据，如 `int` 或 `float`，会怎么样呢？你有几个选择。

1. 使用如 `sprintf()` 的函数，将数字转换为文字，然后送出文字。接收者会使用如 `strtol()` 的函数，将文字解析回数字。

2. 直接以原始数据传送，将指向数据的指针传给 `send()`。

3. 将数字编码（encode）为可移植的二进制格式，接收者会将它解码（decode）。

先睹为快！只在今晚！

\[*序幕*]

Beej 说：“我偏好上面的第三个方法！”

\[*剧终*]

（在我认真开始本节之前，我应该要告诉你，有现成的库可以做这件事情，而要自己动手写，又要保持可移植及没有错误，是相当大的挑战。所以在决定要自己实现之前，请先四处找找，做好功课。我在这里提供这些信息，是给那些好奇它如何运作的人。）

实际上，上面全部的方法都有它们的缺点与优点，但是如我所说，一般来说我偏好第三个方法。不过首先，让我们先谈谈另外两个方法的缺点与优点。

第一个方法，在传送以前先将数字编码为文字，优点是你可以很容易打印出及读取网络上传来的数据。在不耗费大量带宽的情况下，人类可读的协议有时非常好用，例如 [Internet Relay Chat（IRC）](https://en.wikipedia.org/wiki/Internet_Relay_Chat)。然而，它的缺点是转换缓慢，而且结果几乎总是比原本的数字占用更多空间！

第二个方法：传送原始数据（raw data）。这个方法相当简单（但是危险！）：只要取得一个指向要送出的数据的指针，然后用它来调用 send。

```c
double d = 3490.15926535;

send(s, &d, sizeof d, 0);  /* 危险——不可移植！ */
```

接收者像这样接收它：

```c
double d;

recv(s, &d, sizeof d, 0);  /* 危险——不可移植！ */
```

快速又简单，有什么不好的呢？嗯，事实证明，不是所有的架构都用相同的位表示法来表示 `double`（或者 `int` 也一样），甚至连字节序都不一定相同！这段代码绝对是不可移植的。（嘿，或许你不需要可移植性，在这样的情况下，这个方法又好又快。）

在打包整数类型时，我们已经看过 `htons()` 这类的函数，如何通过将数字转换为网络字节序来保持可移植性，以及为什么这样做才是对的。不幸的是，没有类似的函数可以供 `float` 类型使用。全部的希望都落空了吗？

别怕！（你刚才有担心一下吗？没有吗？一点都没有吗？）我们可以做件事情：我们可以将数据打包（pack，或称“marshal”、“serialize”，或者其它千百种名称）为一种已知的二进制格式，让接收者可以在远程将它解包（unpack）。

我说的“已知的二进制格式”是什么意思呢？嗯，我们已经看过 `htons()` 的例子了，对吧？它将数字从主机的格式改变（或者“编码”，如果你想要这么看的话）为网络字节序。要反转（解码）这个数字，接收者会调用 `ntohs()`。

可是我不是才刚说过，没有这样的函数可以供其它非整数的类型使用吗？是的，我说过。而且因为 C 语言中没有标准的方法可以做到，所以这有点像掉进酸黄瓜坛子里（a bit of a pickle，这是免费送给 Python 粉丝的双关语）。

译注：“in a pickle”是陷入困境的意思，而 pickle 是 Python 内建的序列化模块。

该做的事情，是将数据打包为已知的格式，然后将它送到网络上进行解码。例如，要打包 `float`，这里有[一个快速而粗糙、有很大改进空间的做法](https://beej.us/guide/bgnet/source/examples/pack.c)：

```c
#include <stdint.h>

uint32_t htonf(float f)
{
    uint32_t p;
    uint32_t sign;

    if (f < 0) { sign = 1; f = -f; }
    else { sign = 0; }

    // 整数部分与正负号
    p = ((((uint32_t)f)&0x7fff)<<16) | (sign<<31);

    // 小数部分
    p |= (uint32_t)(((f - (int)f) * 65536.0f))&0xffff;

    return p;
}

float ntohf(uint32_t p)
{
    float f = ((p>>16)&0x7fff); // 整数部分
    f += (p&0xffff) / 65536.0f; // 小数部分

    if (((p>>31)&0x1) == 0x1) { f = -f; } // 设置符号位

    return f;
}
```

上面的代码是一种比较天真的实现，将 `float` 存储在一个 32 位的数字中。最高位（31）用来存储数字的正负号（“1”表示负数），接下来的十五位（30-16）用来存储 `float` 的整数部分。最后，剩下的十六位（15-0）用来存储数字的小数部分。

使用方式相当直觉：

```c
#include <stdio.h>

int main(void)
{
    float f = 3.1415926, f2;
    uint32_t netf;

    netf = htonf(f);  // 转换为“网络”格式
    f2 = ntohf(netf); // 转换回来做测试

    printf("Original: %f\n", f);        // 3.141593
    printf(" Network: 0x%08X\n", netf); // 0x0003243F
    printf("Unpacked: %f\n", f2);       // 3.141586

    return 0;
}
```

好处是，它很小、简单、快速。缺点是，它在空间的使用上没有效率，而且范围有严格的限制，试着在里面存储一个大于 32767 的数字，它就会不高兴！你也可以在上面的例子看到，最后几位小数没有正确保留。

我们可以改怎么做呢？嗯，存储浮点数（floating point number）的标准是 [IEEE-754](https://en.wikipedia.org/wiki/IEEE_754)。大多数的电脑内部都使用这个格式进行浮点运算，所以在那些情况下，严格说来，并不需要进行转换。不过如果你想要你的源代码可以移植，你就不一定能做这个假设。

还是可以？你的系统非常有可能就是 IEEE-754，就像它们的整数很可能是用二的补码（2's complement）一样。所以如果你知道自己的系统是这样，你可以直接将数据送到网络上（不过你需要用 `htonl()` 或适当的函数修正字节序，`float` 也有字节序）。而这就是 `htons()` 之类的函数，在不需要转换的大端序系统上所做的事情。

不过万一你的系统不是 IEEE-754，[这里有一些将 `float` 与 `double` 编码为 IEEE-754 格式的代码](https://beej.us/guide/bgnet/source/examples/ieee754.c)。（大部分啦，它不会编码 NaN 或无穷大，不过可以修改成能够做到。）

```c
#include <stdint.h>

#define pack754_32(f) (pack754((f), 32, 8))
#define pack754_64(f) (pack754((f), 64, 11))
#define unpack754_32(i) (unpack754((i), 32, 8))
#define unpack754_64(i) (unpack754((i), 64, 11))

uint64_t pack754(long double f, unsigned bits, unsigned expbits)
{
    long double fnorm;
    int shift;
    long long sign, exp, significand;

    // -1 是扣掉符号位
    unsigned significandbits = bits - expbits - 1;

    if (f == 0.0) return 0; // 先处理掉这个特殊情况

    // 检查正负号并开始规格化
    if (f < 0) { sign = 1; fnorm = -f; }
    else { sign = 0; fnorm = f; }

    // 取得 f 的规格化形式，并记录指数
    shift = 0;
    while(fnorm >= 2.0) { fnorm /= 2.0; shift++; }
    while(fnorm < 1.0) { fnorm *= 2.0; shift--; }
    fnorm = fnorm - 1.0;

    // 计算有效数字（significand）的二进制形式（非浮点数）
    significand = fnorm * ((1LL<<significandbits) + 0.5f);

    // 取得带偏移量的指数
    exp = shift + ((1<<(expbits-1)) - 1); // shift + 偏移量

    // 返回最后的答案
    return (sign<<(bits-1)) | (exp<<(bits-expbits-1)) | significand;
}

long double unpack754(uint64_t i, unsigned bits, unsigned expbits)
{
    long double result;
    long long shift;
    unsigned bias;

    // -1 是扣掉符号位
    unsigned significandbits = bits - expbits - 1;

    if (i == 0) return 0.0;

    // 取出有效数字
    result = (i&((1LL<<significandbits)-1)); // 掩码
    result /= (1LL<<significandbits); // 转换回浮点数
    result += 1.0f; // 把 1 加回来

    // 处理指数
    bias = (1<<(expbits-1)) - 1;
    shift = ((i>>significandbits)&((1LL<<expbits)-1)) - bias;
    while(shift > 0) { result *= 2.0; shift--; }
    while(shift < 0) { result /= 2.0; shift++; }

    // 加上正负号
    result *= (i>>(bits-1))&1? -1.0: 1.0;

    return result;
}
```

我在最上面放了一些方便的宏，用来打包与解包 32 位（大概是 `float`）与 64 位（大概是 `double`）的数字，不过也可以直接调用 `pack754()` 函数，并告诉它要编码 `bits` 位的数据（其中 `expbits` 位保留给规格化数字的指数）。

这里是使用示例：

```c
#include <stdio.h>
#include <stdint.h> // 定义 uintN_t 类型
#include <inttypes.h> // 定义 PRIx 宏

int main(void)
{
    float f = 3.1415926, f2;
    double d = 3.14159265358979323, d2;
    uint32_t fi;
    uint64_t di;

    fi = pack754_32(f);
    f2 = unpack754_32(fi);

    di = pack754_64(d);
    d2 = unpack754_64(di);

    printf("float before : %.7f\n", f);
    printf("float encoded: 0x%08" PRIx32 "\n", fi);
    printf("float after  : %.7f\n\n", f2);

    printf("double before : %.20lf\n", d);
    printf("double encoded: 0x%016" PRIx64 "\n", di);
    printf("double after  : %.20lf\n", d2);

    return 0;
}
```

上面的代码会产生这样的输出：

```
float before : 3.1415925
float encoded: 0x40490FDA
float after  : 3.1415925

double before : 3.14159265358979311600
double encoded: 0x400921FB54442D18
double after  : 3.14159265358979311600
```

你可能会有的另一个问题是，要如何打包 `struct` 呢？不幸的是，编译器可以自由地在 `struct` 中到处加入填充（padding），这表示你无法以可移植的方式，将整个东西一次送到网络上。（你是不是已经听腻了“不能做这个”、“不能做那个”？抱歉！引述一个朋友的话：“每当有任何事情出错，我都怪微软。”我承认，这次可能不是微软的错，不过我朋友的话完全正确。）

回到正题：在网络上传送 `struct` 的最好方式，是将每个字段独立打包，然后在它们抵达另一端时，将它们解包到 `struct` 中。

你在想，这样要做很多工作。是的，没错。你可以做的一件事，是写一个辅助函数来帮你打包数据。这会很好玩！真的！

在 Kernighan 与 Pike 著作的 [*The Practice of Programming*](https://beej.us/guide/url/tpop) 这本书中，他们实现了类似 `printf()` 的函数，叫做 `pack()` 与 `unpack()`，就是用来做这件事的。我很想提供链接，不过这些函数显然没有跟书中其它的源代码一起放在网络上。

（*The Practice of Programming* 是一本绝佳的读物。我每推荐它一次，宙斯就会拯救一只小猫。）

在这里，我要提供一个指向 [C 语言的 Protocol Buffers 实现](https://github.com/protobuf-c/protobuf-c)的指针，我从来没有用过它，不过看起来相当值得信赖。Python 与 Perl 的程序员可以查看他们语言的 `pack()` 与 `unpack()` 函数，来完成同样的事情。而 Java 有一个很大的 Serializable 接口，可以用类似的方式使用。

不过如果你想要用 C 写自己的打包工具，K\&P 的技巧是使用可变参数列表（variable argument list），做出类似 `printf()` 的函数来打造数据包。[这里是我自己依此编造的版本](https://beej.us/guide/bgnet/source/examples/pack2.c)，希望它足以让你了解这样的东西是如何运作的。

（这段代码会用到前面的 `pack754()` 函数。`packi*()` 函数的运作方式类似我们熟悉的 `htons()` 家族，只是它们会打包到一个 `char` 数组中，而不是另一个整数。）

```c
#include <stdio.h>
#include <ctype.h>
#include <stdarg.h>
#include <string.h>

#define pack754_16(f) (pack754((f), 16, 5))
#define unpack754_16(i) (unpack754((i), 16, 5))

/*
** packi16() -- 将 16 位的 int 存入 char 缓冲区（类似 htons()）
*/
void packi16(unsigned char *buf, unsigned int i)
{
    *buf++ = i>>8; *buf++ = i;
}

/*
** packi32() -- 将 32 位的 int 存入 char 缓冲区（类似 htonl()）
*/
void packi32(unsigned char *buf, unsigned long int i)
{
    *buf++ = i>>24; *buf++ = i>>16;
    *buf++ = i>>8;  *buf++ = i;
}

/*
** packi64() -- 将 64 位的 int 存入 char 缓冲区（类似 htonl()）
*/
void packi64(unsigned char *buf, unsigned long long int i)
{
    *buf++ = i>>56; *buf++ = i>>48;
    *buf++ = i>>40; *buf++ = i>>32;
    *buf++ = i>>24; *buf++ = i>>16;
    *buf++ = i>>8;  *buf++ = i;
}

/*
** unpacki16() -- 从 char 缓冲区解包 16 位的 int（类似
**                ntohs()）
*/
int unpacki16(unsigned char *buf)
{
    unsigned int i2 = ((unsigned int)buf[0]<<8) | buf[1];
    int i;

    // 将无符号数转换为有符号数
    if (i2 <= 0x7fffu) { i = i2; }
    else { i = -1 - (unsigned int)(0xffffu - i2); }

    return i;
}

/*
** unpacku16() -- 从 char 缓冲区解包 16 位的 unsigned（类似
**                ntohs()）
*/
unsigned int unpacku16(unsigned char *buf)
{
    return ((unsigned int)buf[0]<<8) | buf[1];
}

/*
** unpacki32() -- 从 char 缓冲区解包 32 位的 int（类似
**                ntohl()）
*/
long int unpacki32(unsigned char *buf)
{
    unsigned long int i2 = ((unsigned long int)buf[0]<<24) |
                           ((unsigned long int)buf[1]<<16) |
                           ((unsigned long int)buf[2]<<8)  |
                           buf[3];
    long int i;

    // 将无符号数转换为有符号数
    if (i2 <= 0x7fffffffu) { i = i2; }
    else { i = -1 - (long int)(0xffffffffu - i2); }

    return i;
}

/*
** unpacku32() -- 从 char 缓冲区解包 32 位的 unsigned（类似
**                ntohl()）
*/
unsigned long int unpacku32(unsigned char *buf)
{
    return ((unsigned long int)buf[0]<<24) |
           ((unsigned long int)buf[1]<<16) |
           ((unsigned long int)buf[2]<<8)  |
           buf[3];
}

/*
** unpacki64() -- 从 char 缓冲区解包 64 位的 int（类似
**                ntohl()）
*/
long long int unpacki64(unsigned char *buf)
{
    unsigned long long int i2 =
        ((unsigned long long int)buf[0]<<56) |
        ((unsigned long long int)buf[1]<<48) |
        ((unsigned long long int)buf[2]<<40) |
        ((unsigned long long int)buf[3]<<32) |
        ((unsigned long long int)buf[4]<<24) |
        ((unsigned long long int)buf[5]<<16) |
        ((unsigned long long int)buf[6]<<8)  |
        buf[7];
    long long int i;

    // 将无符号数转换为有符号数
    if (i2 <= 0x7fffffffffffffffu) { i = i2; }
    else { i = -1 -(long long int)(0xffffffffffffffffu - i2); }

    return i;
}

/*
** unpacku64() -- 从 char 缓冲区解包 64 位的 unsigned（类似
**                ntohl()）
*/
unsigned long long int unpacku64(unsigned char *buf)
{
    return ((unsigned long long int)buf[0]<<56) |
           ((unsigned long long int)buf[1]<<48) |
           ((unsigned long long int)buf[2]<<40) |
           ((unsigned long long int)buf[3]<<32) |
           ((unsigned long long int)buf[4]<<24) |
           ((unsigned long long int)buf[5]<<16) |
           ((unsigned long long int)buf[6]<<8)  |
           buf[7];
}

/*
** pack() -- 依照格式字符串，将数据存入缓冲区
**
**   位数 |有符号   无符号     浮点   字符串
**   -----+----------------------------------
**      8 |   c        C
**     16 |   h        H         f
**     32 |   l        L         d
**     64 |   q        Q         g
**      - |                               s
**
**  （字符串前面会自动加上 16 位的无符号长度）
*/

unsigned int pack(unsigned char *buf, char *format, ...)
{
    va_list ap;

    signed char c;              // 8 位
    unsigned char C;

    int h;                      // 16 位
    unsigned int H;

    long int l;                 // 32 位
    unsigned long int L;

    long long int q;            // 64 位
    unsigned long long int Q;

    float f;                    // 浮点数
    double d;
    long double g;
    unsigned long long int fhold;

    char *s;                    // 字符串
    unsigned int len;

    unsigned int size = 0;

    va_start(ap, format);

    for(; *format != '\0'; format++) {
        switch(*format) {
        case 'c': // 8 位
            size += 1;
            c = (signed char)va_arg(ap, int); // 已被提升（promoted）
            *buf++ = c;
            break;

        case 'C': // 8 位无符号
            size += 1;
            C = (unsigned char)va_arg(ap, unsigned int); // 已被提升（promoted）
            *buf++ = C;
            break;

        case 'h': // 16 位
            size += 2;
            h = va_arg(ap, int);
            packi16(buf, h);
            buf += 2;
            break;

        case 'H': // 16 位无符号
            size += 2;
            H = va_arg(ap, unsigned int);
            packi16(buf, H);
            buf += 2;
            break;

        case 'l': // 32 位
            size += 4;
            l = va_arg(ap, long int);
            packi32(buf, l);
            buf += 4;
            break;

        case 'L': // 32 位无符号
            size += 4;
            L = va_arg(ap, unsigned long int);
            packi32(buf, L);
            buf += 4;
            break;

        case 'q': // 64 位
            size += 8;
            q = va_arg(ap, long long int);
            packi64(buf, q);
            buf += 8;
            break;

        case 'Q': // 64 位无符号
            size += 8;
            Q = va_arg(ap, unsigned long long int);
            packi64(buf, Q);
            buf += 8;
            break;

        case 'f': // 16 位浮点数
            size += 2;
            f = (float)va_arg(ap, double); // 已被提升（promoted）
            fhold = pack754_16(f); // 转换为 IEEE 754
            packi16(buf, fhold);
            buf += 2;
            break;

        case 'd': // 32 位浮点数
            size += 4;
            d = va_arg(ap, double);
            fhold = pack754_32(d); // 转换为 IEEE 754
            packi32(buf, fhold);
            buf += 4;
            break;

        case 'g': // 64 位浮点数
            size += 8;
            g = va_arg(ap, long double);
            fhold = pack754_64(g); // 转换为 IEEE 754
            packi64(buf, fhold);
            buf += 8;
            break;

        case 's': // 字符串
            s = va_arg(ap, char*);
            len = strlen(s);
            size += len + 2;
            packi16(buf, len);
            buf += 2;
            memcpy(buf, s, len);
            buf += len;
            break;
        }
    }

    va_end(ap);

    return size;
}

/*
** unpack() -- 依照格式字符串，将数据从
**             缓冲区解包出来
**
**   位数 |有符号   无符号     浮点   字符串
**   -----+----------------------------------
**      8 |   c        C
**     16 |   h        H         f
**     32 |   l        L         d
**     64 |   q        Q         g
**      - |                               s
**
**  （字符串会依照存储的长度取出，不过可以在 's' 前面
**  加上最大长度）
*/
void unpack(unsigned char *buf, char *format, ...)
{
    va_list ap;

    signed char *c;              // 8 位
    unsigned char *C;

    int *h;                      // 16 位
    unsigned int *H;

    long int *l;                 // 32 位
    unsigned long int *L;

    long long int *q;            // 64 位
    unsigned long long int *Q;

    float *f;                    // 浮点数
    double *d;
    long double *g;
    unsigned long long int fhold;

    char *s;
    unsigned int len, maxstrlen=0, count;

    va_start(ap, format);

    for(; *format != '\0'; format++) {
        switch(*format) {
        case 'c': // 8 位
            c = va_arg(ap, signed char*);
            if (*buf <= 0x7f) { *c = *buf;} // 恢复正负号
            else { *c = -1 - (unsigned char)(0xffu - *buf); }
            buf++;
            break;

        case 'C': // 8 位无符号
            C = va_arg(ap, unsigned char*);
            *C = *buf++;
            break;

        case 'h': // 16 位
            h = va_arg(ap, int*);
            *h = unpacki16(buf);
            buf += 2;
            break;

        case 'H': // 16 位无符号
            H = va_arg(ap, unsigned int*);
            *H = unpacku16(buf);
            buf += 2;
            break;

        case 'l': // 32 位
            l = va_arg(ap, long int*);
            *l = unpacki32(buf);
            buf += 4;
            break;

        case 'L': // 32 位无符号
            L = va_arg(ap, unsigned long int*);
            *L = unpacku32(buf);
            buf += 4;
            break;

        case 'q': // 64 位
            q = va_arg(ap, long long int*);
            *q = unpacki64(buf);
            buf += 8;
            break;

        case 'Q': // 64 位无符号
            Q = va_arg(ap, unsigned long long int*);
            *Q = unpacku64(buf);
            buf += 8;
            break;

        case 'f': // 浮点数
            f = va_arg(ap, float*);
            fhold = unpacku16(buf);
            *f = unpack754_16(fhold);
            buf += 2;
            break;

        case 'd': // 32 位浮点数
            d = va_arg(ap, double*);
            fhold = unpacku32(buf);
            *d = unpack754_32(fhold);
            buf += 4;
            break;

        case 'g': // 64 位浮点数
            g = va_arg(ap, long double*);
            fhold = unpacku64(buf);
            *g = unpack754_64(fhold);
            buf += 8;
            break;

        case 's': // 字符串
            s = va_arg(ap, char*);
            len = unpacku16(buf);
            buf += 2;
            if (maxstrlen > 0 && len > maxstrlen)
                count = maxstrlen - 1;
            else
                count = len;
            memcpy(s, buf, count);
            s[count] = '\0';
            buf += len;
            break;

        default:
            if (isdigit(*format)) { // 记录字符串的最大长度
                maxstrlen = maxstrlen * 10 + (*format-'0');
            }
        }

        if (!isdigit(*format)) maxstrlen = 0;
    }

    va_end(ap);
}
```

而[这里是一个示例程序](https://beej.us/guide/bgnet/source/examples/pack2.c)，用上面的代码将一些数据打包到 `buf`，然后再解包到变量中。要注意的是，当你用字符串参数（格式符“`s`”）调用 `unpack()` 时，明智的做法是在它前面加上最大长度，以避免缓冲区溢出（buffer overrun），例如“`96s`”。在解包从网络上收到的数据时要特别小心，恶意的用户可能会送出刻意构造的错误数据包，试图攻击你的系统！

```c
#include <stdio.h>

int main(void)
{
    unsigned char buf[1024];
    signed char magic;
    int monkeycount;
    long int altitude;
    float absurdityfactor;
    char *s = "Great unmitigated Zot!  You've found the Runestaff!";
    char s2[96];
    unsigned int packetsize;
    int ps2;

    packetsize = pack(buf, "chhlsf", 'B', 0, 37, -5L, s, -3490.6677);
    packi16(buf+1, packetsize); // 存入数据包大小，当作好玩

    printf("packet is %u bytes\n", packetsize);

    unpack(buf, "chhl96sf", &magic, &ps2, &monkeycount, &altitude,
            s2, &absurdityfactor);

    printf("'%c' %d %d %ld \"%s\" %f\n", magic, ps2, monkeycount,
            altitude, s2, absurdityfactor);
}
```

译注：原文这个示例传给 `unpack()` 的变量类型，与 `unpack()` 实际写入的类型不同（例如把 `int16_t` 的地址当成 `int*` 使用），会写到变量以外的内存，所以这里改成一致的类型。另外也补上了原文漏印的 `pack754_16()`、`unpack754_16()` 两个宏与 `<stdint.h>`，并拿掉 `<stdfloat.h>`，因为 C 语言标准中没有这个头文件。

不管你是自己写代码，还是使用别人的，拥有一套通用的数据打包函数都是个好主意，这样可以控制 bug 的数量，而不用每次都手动打包每一个位。

在打包数据时，使用哪种格式比较好呢？好问题。幸运的是，[RFC 4506](https://tools.ietf.org/html/rfc4506)，也就是外部数据表示标准（External Data Representation Standard），已经为许多不同的类型定义了二进制格式，如浮点数类型、整数类型、数组、原始数据等。如果你打算自己打包数据，我建议遵循它。不过你没有义务这么做。数据包警察并没有守在你家门外。至少，我不*认为*他们在。

不管怎样，在送出数据之前，以某种方式将它编码，才是正确的做法！
