# 5.9. close() 与 shutdown()——从我面前消失吧！

呼！你已经整天都在 `send()` 与 `recv()` 数据，你受够了，准备要关闭 socket 描述符上的连接。这很简单，你只要使用一般的 Unix 文件描述符 `close()` 函数：

```c
close(sockfd);
```

这会让 socket 无法再进行任何读写。远程那一端任何试图读写这个 socket 的人，都会收到错误。

如果你想要对 socket 的关闭方式多一点控制，可以使用 `shutdown()` 函数。它让你可以切断某个方向的通信，或者双向都切断（就像 `close()` 那样）。函数原型：

```c
int shutdown(int sockfd, int how);
```

`sockfd` 是你想要关闭的 socket 文件描述符，而 `how` 是下列其中一个值：

| `how` | 效果                    |
| :---: | --------------------- |
|  `0`  | 不允许再接收数据              |
|  `1`  | 不允许再送出数据              |
|  `2`  | 不允许再送出与接收数据（跟 `close()` 一样） |

`shutdown()` 成功时返回 `0`，错误时返回 `-1`（并设置相应的 `errno`）。

若你屈尊在未连接的 datagram socket 上使用 `shutdown()`，它只会让 socket 无法再进行后续的 `send()` 与 `recv()` 调用（要记住，如果你对 datagram socket 调用过 `connect()`，就可以使用这两个函数）。

重要的是，`shutdown()` 实际上没有关闭文件描述符，它只是改变了它的可用性。如果要释放 socket 描述符，你还是需要使用 `close()`。

没了。

（除了要记得，如果你用的是 Windows 与 Winsock，你应该调用 `closesocket()` 而不是 `close()`。）
