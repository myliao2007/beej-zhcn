# 7.4. 不完整传送的后续处理

还记得在前面的 [`send()` 一节](../system_call/send_yu_recv__bao_bei_ff0c_wo_men_lai_liao_tian_ff01.md)中，我说过 `send()` 可能不会送出你要求的全部字节吗？也就是说，你想要它送出 512 字节，但是它返回 412。剩下的 100 字节到哪去了呢？

嗯，它们还在你的小小缓冲区里，等着被送出去。由于你无法控制的情况，内核决定不要一次就将全部的数据送出，而现在，我的朋友，要不要把数据送出去就看你了。

你也可以写一个像这样的函数来做这件事：

```c
#include <sys/types.h>
#include <sys/socket.h>

int sendall(int s, char *buf, int *len)
{
    int total = 0;        // 我们已经送出多少字节
    int bytesleft = *len; // 我们还剩下多少要送出
    int n;

    while(total < *len) {
        n = send(s, buf+total, bytesleft, 0);
        if (n == -1) { break; }
        total += n;
        bytesleft -= n;
    }

    *len = total; // 在这里返回实际送出的数量

    return n==-1?-1:0; // 失败返回 -1，成功返回 0
}
```

在这个例子里，`s` 是你想要传送数据的 socket，`buf` 是存放数据的缓冲区，而 `len` 是一个指向 `int` 的指针，该 `int` 存放了缓冲区中的字节数。

函数在错误时返回 `-1`（而 `errno` 仍然是调用 `send()` 所设置的）。还有，实际送出的字节数会通过 `len` 返回。除非有错误发生，不然这会跟你要求送出的字节数相同。`sendall()` 会气喘吁吁地尽力将数据送出，不过如果有错误发生，它就会立刻返回。

为了完整起见，这里有一个调用此函数的示例：

```c
char buf[10] = "Beej!";
int len;

len = strlen(buf);
if (sendall(s, buf, &len) == -1) {
    perror("sendall");
    printf("We only sent %d bytes because of the error!\n", len);
}
```

当数据包的一部分抵达时，接收端会发生什么事情呢？如果数据包的长度是可变的，接收端要如何知道一个数据包何时结束、下一个何时开始呢？没错，真实世界的情况就是这么让人头痛。你或许必须进行*封装*（还记得很前面的[数据封装一节](../whatissocket/di_ceng_man_tan_yu_wang_lu_li_lun.md)吗？）。继续读下去以了解细节！
