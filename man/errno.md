# 9.10. errno

存放上一次系统调用的错误码

## 函数原型

```c
#include <errno.h>

int errno;
```

## 说明

这个变量存放了许多系统调用的错误信息。如果你还记得，像 `socket()` 与 `listen()` 这样的函数在错误时会返回 `-1`，并设置 `errno` 的确切值，让你明确知道发生了哪个错误。

头文件 `errno.h` 列出了一堆表示错误的符号常量，例如 `EADDRINUSE`、`EPIPE`、`ECONNREFUSED` 等。你本地的 man 手册会告诉你可能返回哪些错误码，而你可以在运行时使用它们，以不同的方式处理不同的错误。

或者，更常见的是，你可以调用 `perror()` 或 `strerror()`，取得人类可读的错误信息。

对于多线程的爱好者，有件事要注意：在大多数系统上，`errno` 是以线程安全（threadsafe）的方式定义的。（也就是说，它其实不是一个全局变量，不过它的行为就跟单线程环境中的全局变量一样。）

## 返回值

该变量的值是最近发生的错误，如果上一个动作成功了，它可能会是表示“成功”的代码。

## 示例

```c
s = socket(PF_INET, SOCK_STREAM, 0);
if (s == -1) {
    perror("socket"); // 或使用 strerror()
}

tryagain:
if (select(n, &readfds, NULL, NULL) == -1) {
    // 发生错误了！！

    // 如果只是被中断，就重新启动 select() 调用：
    if (errno == EINTR) goto tryagain;  // 啊啊啊！goto！！！

    // 否则就是更严重的错误：
    perror("select");
    exit(1);
}
```

## 参考

[`perror()`](perror-_strerror.md)、[`strerror()`](perror-_strerror.md)
