# 9.4. close()

关闭 socket 描述符

## 函数原型

```c
#include <unistd.h>

int close(int s);
```

## 说明

不管你策划了什么疯狂的计划，当你用完 socket，而且不想要再 `send()` 或 `recv()`，或者对该 socket 做*任何其它事情*时，你可以 `close()` 它，它就会被释放，永远不会再被使用。

远程那边可以用两种方式之一得知这件事。第一种：如果远程那边调用 `recv()`，它会返回 `0`。第二种：如果远程那边调用 `send()`，它会收到 `SIGPIPE` 信号，而 `send()` 会返回 `-1`，并将 `errno` 设置为 `EPIPE`。

**Windows 用户**：你需要使用的函数叫做 `closesocket()`，而不是 `close()`。如果你试着在 socket 描述符上使用 `close()`，Windows 有可能会生气…… 而你不会喜欢它生气的样子。

## 返回值

成功时返回零，错误时返回 `-1`（并设置相应的 `errno`）。

## 示例

```c
s = socket(PF_INET, SOCK_DGRAM, 0);
.
.
.
// 做一大堆事情……*轰隆隆！*
.
.
.
close(s);  // 其实没什么特别的。
```

## 参考

[`socket()`](socket.md)、[`shutdown()`](shutdown.md)
