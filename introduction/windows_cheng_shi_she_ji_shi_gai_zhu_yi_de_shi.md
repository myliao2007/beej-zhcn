# 1.5. Windows 程序员要注意的事情

本教程以往写到这里时，我都会稍微数落一下 Windows，纯粹是因为我不太喜欢它。不过后来 Windows 和微软（这家公司）进步了很多。Windows 10 搭配 WSL（见下文）其实是个挺不错的操作系统，没有太多好抱怨的。

好吧，还是有一点。举例来说，我（在 2025 年）写这段话时，用的是一台 2015 年的笔记本电脑，它原本运行的是 Windows 10。后来它变得太慢，我就装了 Linux，从那时起一直用到现在。

可是现在我们有了 Windows 11，它需要的硬件显然比 Windows 10 更强。我不喜欢这样。操作系统应该尽可能不打扰人，也不该逼你花更多的钱。多出来的 CPU 性能应该留给应用程序，而不是操作系统！此外，微软知道你想要什么，而你想要的就是更多的广告！对吧？就放在你的操作系统里！你是不是一直觉得少了这个？现在 Windows 11 给你了。

所以…… 我还是鼓励你试试 [Linux](https://www.linux.com/)、[BSD](https://bsd.org/)、[illumos](https://www.illumos.org/) 或其它任何一种 Unix，而不是 Windows。

咦，我怎么站到演讲台上了？

不过人们各有所好，Windows 的用户应该会很高兴知道，这份教程的内容大致上都能用在 Windows，只需要一点小改动。

有一样东西你应该认真考虑，那就是[适用于 Linux 的 Windows 子系统（WSL）](https://learn.microsoft.com/en-us/windows/wsl/)。它基本上可以让你在 Windows 10 上安装一个类似 Linux 虚拟机的东西。这样你的环境就绝对没问题了，而且可以原封不动地编译并运行这些程序。

你也可以安装 [Cygwin](https://cygwin.com/)，这是给 Windows 用的 Unix 工具集。我听小道消息说，装了它就能让这些程序不经修改直接编译，不过我从来没有试过。

有些人可能想要用纯 Windows 的方法来做。你真有勇气，而你所要做的事就是：立刻去弄一台 Unix！喔，不是，我开玩笑的。这些日子以来，大家可是认为我对 Windows 比较友善了……

好啦好啦，我继续讲正事。

你所要做的事情是：首先，忽略我在本教程中提到的几乎所有系统头文件，改成引用（include）：

```c
#include <winsock2.h>
#include <ws2tcpip.h>
```

`winsock2` 是“新”版（大约 1994 年）的 Windows socket 库。

不幸的是，如果你引用了 `windows.h`，它会自动把旧的 `winsock.h`（第 1 版）头文件也拉进来，而它与 `winsock2.h` 会互相冲突！真好玩。

所以如果你必须引用 `windows.h`，就需要定义一个宏，让它*不要*引用旧的头文件：

```c
#define WIN32_LEAN_AND_MEAN  // 先写上这一行……

#include <windows.h>         // 现在就可以引用它了。
#include <winsock2.h>        // 还有这个。
```

等等！在用 socket 库做任何事情之前，你还必须先调用 `WSAStartup()`。你要把想用的 Winsock 版本（例如 2.2 版）传给这个函数，然后检查结果，确认该版本可以使用。

代码看起来像这样：

```c
#include <winsock2.h>

{
    WSADATA wsaData;

    if (WSAStartup(MAKEWORD(2, 2), &wsaData) != 0) {
        fprintf(stderr, "WSAStartup failed.\n");
        exit(1);
    }

    if (LOBYTE(wsaData.wVersion) != 2 ||
        HIBYTE(wsaData.wVersion) != 2)
    {
        fprintf(stderr,"Version 2.2 of Winsock not available.\n");
        WSACleanup();
        exit(2);
    }
```

注意到里面调用了 `WSACleanup()`。当你用完 Winsock 库时，就需要调用它。

你也必须告诉编译器要链接（link）Winsock 库，Winsock 2 的库叫做 `ws2_32.lib`。在 VC++ 中，可以通过 `Project`（项目）菜单的 `Settings...`（设置）来做。点击 `Link` 标签页，找到标题为“Object/library modules”的输入框，将“ws2_32.lib”（或者你想要用的库）加到列表中。

至少我是这么听说的。

只要你做好这些，本教程其余的示例应该大致上都能适用，只有少数例外。首先，你不能用 `close()` 关闭 socket，要改用 `closesocket()`。还有，`select()` 只能用在 socket 描述符（socket descriptor）上，不能用在文件描述符（file descriptor，例如代表 `stdin` 的 `0`）。

还有一个可以使用的 socket 类，叫做 [`CSocket`](https://learn.microsoft.com/en-us/cpp/mfc/reference/csocket-class?view=msvc-170)，细节请查询你的编译器帮助手册。

想获得更多关于 Winsock 的信息，[请看微软的官方页面](https://learn.microsoft.com/en-us/windows/win32/winsock/windows-sockets-start-page-2)。

最后，我听说 Windows 没有 `fork()` 系统调用，不巧的是，我的一些示例会用到它。也许你需要链接 POSIX 库之类的东西才能让它运作，或者你也可以用 `CreateProcess()` 来取代。`fork()` 不需要参数，但是 `CreateProcess()` 却需要大约 480 亿个参数。如果你应付不来，`CreateThread()` 会稍微容易消化一点…… 可惜多线程（multithreading）的讨论不在本教程的范围内。我能讲的就只有这么多，你明白的！

最后的最后，Steven Mitchell 已经将其中[一些示例移植](https://www.tallyhawk.net/WinsockExamples/)到 Winsock 了，去看看吧。

译注：作者说 480 亿个参数只是想表达 `CreateProcess()` 需要的参数很多。
