# 4. 从 IPv4 移植为 IPv6

“可是我只想知道要改代码的哪些地方才能支持 IPv6！快点告诉我！”

OK！OK！

这里的内容几乎都是我在前面讲过的，不过这是给没耐心的读者看的精简版。（当然，要做的事情不止这些，不过这些是跟本教程有关的部分。）

1. 首先，请尽量用 [`getaddrinfo()`](ipaddress_struct/zi_liao_jie_gou.md) 来取得所有的 `struct sockaddr` 信息，而不要手动填写这些结构体。这样你就可以不用管 IP 的版本，而且能省略后面许多步骤。

2. 如果你发现任何地方写死了与 IP 版本相关的东西，试着用一个辅助函数（helper function）将它包起来。

3. 将 `AF_INET` 更改为 `AF_INET6`。

4. 将 `PF_INET` 更改为 `PF_INET6`。

5. 将赋值为 `INADDR_ANY` 的地方更改为 `in6addr_any`，写法有点不太一样：

   ```c
   struct sockaddr_in sa;
   struct sockaddr_in6 sa6;

   sa.sin_addr.s_addr = INADDR_ANY;  // 使用我的 IPv4 地址
   sa6.sin6_addr = in6addr_any; // 使用我的 IPv6 地址
   ```

   还有，在声明 `struct in6_addr` 时，可以用 `IN6ADDR_ANY_INIT` 的值作为初始值，像这样：

   ```c
   struct in6_addr ia6 = IN6ADDR_ANY_INIT;
   ```

6. 使用 `struct sockaddr_in6` 取代 `struct sockaddr_in`，记得在适当的字段加上“6”（参考前面的[结构体](ipaddress_struct/zi_liao_jie_gou.md)一节）。没有 `sin6_zero` 这个字段。

7. 使用 `struct in6_addr` 取代 `struct in_addr`，记得在适当的字段加上“6”（参考前面的[结构体](ipaddress_struct/zi_liao_jie_gou.md)一节）。

8. 使用 `inet_pton()` 取代 `inet_aton()` 或 `inet_addr()`。

9. 使用 `inet_ntop()` 取代 `inet_ntoa()`。

10. 使用更优秀的 `getaddrinfo()` 取代 `gethostbyname()`。

11. 使用更优秀的 `getnameinfo()` 取代 `gethostbyaddr()`（虽然 `gethostbyaddr()` 在 IPv6 中也还能用）。

12. `INADDR_BROADCAST` 已经不能用了，请改用 IPv6 多播（multicast）。

*就这样，完成了*！

译注：

IPv6 可参考萩野纯一郎, IPv6 网路编程, 博硕, 2004.
