# 9.16. perror(), strerror()

将错误打印为人类可读的字符串

## 函数原型

```c
#include <stdio.h>
#include <string.h>   // 供 strerror() 使用

void perror(const char *s);
char *strerror(int errnum);
```

## 说明

因为有这么多函数在错误时返回 `-1`，并将变量 `errno` 的值设置为某个数字，如果你可以轻松地将它以看得懂的形式打印出来，那就太好了。

谢天谢地，`perror()` 就是做这件事的。如果你想要在错误之前打印更多的说明，可以将 `s` 参数指向它（或者你可以让 `s` 为 `NULL`，这样就不会打印任何额外的东西）。

简而言之，这个函数会取得 `errno` 的值，例如 `ECONNRESET`，然后将它们漂亮地打印出来，像是“Connection reset by peer.”。

`strerror()` 函数与 `perror()` 非常类似，只是它会返回一个指针，指向给定值的错误信息字符串（你通常会传入变量 `errno`）。

## 返回值

`strerror()` 会返回一个指向错误信息字符串的指针。

## 示例

```c
int s;

s = socket(PF_INET, SOCK_STREAM, 0);

if (s == -1) { // 发生了某个错误
    // 打印出 "socket error: " + 错误信息：
    perror("socket error");
}

// 类似地：
if (listen(s, 10) == -1) {
    // 这会打印出 "an error: " + 来自 errno 的错误信息：
    printf("an error: %s\n", strerror(errno));
}
```

## 参考

[`errno`](errno.md)
