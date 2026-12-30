# errno

存储上次 system call 的错误码

## 函数原型

```c
#include <errno.h>

int errno;
```

## 说明

这个变量用来存储 system call 的错误信息，比如像：socket() 与 listen() 错误时会返回 -1，并设置 errno 的值，让你可以知道发生了什么样的错误。

头文件 errno.h 列出了许多错误的常数符号，比如：EADDRINUSE、EPIPE、ECONNREFUSED 等。你本机上的 man 手册会告诉你错误时所返回的错误码有哪些，而你可以在执行期时利用这些错误码来分别处理不同的错误。

或者，更普遍的是，你可以调用 perror() 或 strerror() 取得人们方便阅读的错误消息。

对于喜欢用多线程（multithreading）的人，有件事需要注意：就是多数系统上的 errno 会定义为 threadsafe 的方式。（也就是说，它并不是一个全域变量，但是在单线程的环境中，它的行为跟全域变量一样）。

## 返回值

变量值记录最新的错误，如果上次的动作是成功的，这个值就会是 "success"。

## 示例

```c
s = socket(PF_INET, SOCK_STREAM, 0);
if (s == -1) {
    perror("socket"); // 或者使用 strerror()
}

tryagain:
if (select(n, &readfds, NULL, NULL) == -1) {
    // 发生错误！！

    // 如果我们只有被中断，则只需重新启动 select() call:
    if (errno == EINTR) goto tryagain;  // AAAA!  goto!!!

    // 否则，就是个严重的错误：
    perror("select");
    exit(1);
}
```

## 参考

perror(), strerror()
