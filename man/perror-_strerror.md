# perror(), strerror()

输出易读的错误消息字符串

## 函数原型

```c
#include <stdio.h>
#include <string.h>   // strerror() 需要

void perror(const char *s);
char *strerror(int errnum);
```

## 说明

因为大多的函数错误都是返回 -1，并设置 errno 变量值为某个数，如果你还可以很简单地印出适合你的格式，这样就更完美了。

感谢上天，perror() 可以。如果你想要在错误消息前加上一些叙述，你可以将消息通过 s 参数传递（或你可以将 s 参数设置为 NULL，这样就不会印出额外的消息）。

简单说，这个函数通过 errno 值，比如：ECONNRESET，然后印出比较有意义的消息，像是 "Connection reset by peer"（对方重置连接）。

函数 strerror() 类似 perror()，不同之处是 strerror() 会依据所给的值，返回一个指向错误消息的指针（通常你会传 errno 变量）。

## 返回值

strerror() 返回指向错误消息字符串的指针。

## 示例

```c
int s;

s = socket(PF_INET, SOCK_STREAM, 0);

if (s == -1) { // some error has occurred
    // 印出 "socket error： " + 错误消息：
    perror("socket error");
}

// 类似的
if (listen(s, 10) == -1) {
    // 这会印出 "一个错误： " + errno 的错误消息：
    printf("an error: %s\n", strerror(errno));
}
```

## 参考

errno
