# 1.4. Solaris/SunOS/illumos 程序员要注意的事情

在 Solaris 的各种变体或 SunOS 上编译时，你需要指定一些额外的命令行参数，以链接（link）正确的库（library）。做法很简单，只要在编译命令的末尾加上“`-lnsl -lsocket -lresolv`”，像这样：

```
$ cc -o server server.c -lnsl -lsocket -lresolv
```

如果还是有错误，你可以再试着在命令行的末尾加上 `-lxnet`。我不太清楚它到底做了什么，不过有些人似乎需要它。

你可能会遇到问题的另一个地方，是对 `setsockopt()` 的调用。它的原型与我的 Linux 系统上的不同，所以不要用：

```c
int yes=1;
```

而是改成这样：

```c
char yes='1';
```

因为我没有 Sun 的机器，所以上面的信息我都没有测试过，只是别人通过 email 告诉我的。
