# 3.4. IP 位址，續集

還好你運氣不錯，有一堆函式讓你能夠控制 IP address，而不需要自己手動算出來，再用 `<<` 運算子塞進 `long` 裡面。

首先，假設你有一個 `struct sockaddr_in ina`，而且你有一個「`10.12.110.57`」或「`2001:db8:63b3:1::3490`」這樣的 IP address 要儲存進去。你要用的函式是 `inet_pton()`，它會將「數字與句點」格式的 IP address，依照你指定的是 `AF_INET` 或 `AF_INET6`，轉換為 `struct in_addr` 或 `struct in6_addr`。

（「`pton`」的意思是「presentation to network」，你可以稱之為「printable to network」，如果這樣會比較好記的話。）

IPv4 與 IPv6 的轉換方式如下：

```c
struct sockaddr_in sa;   // IPv4
struct sockaddr_in6 sa6; // IPv6

inet_pton(AF_INET, "10.12.110.57", &(sa.sin_addr));
inet_pton(AF_INET6, "2001:db8:63b3:1::3490", &(sa6.sin6_addr));
```

（小記：原本的老方法是使用名為 `inet_addr()` 或是 `inet_aton()` 的函式；這些都過時了，而且不能用在 IPv6。）

目前上述的程式碼片段還不是很可靠，因為沒有錯誤檢查。`inet_pton()` 在錯誤時會傳回 `-1`，而若位址亂七八糟，則會傳回 0。所以在使用之前，要檢查並確認結果大於 0！

好了，現在你可以將 IP address 字串轉換為它們的二進位表示。

那反過來呢？

如果你有一個 `struct in_addr` 且你想要以「數字與句點」格式印出來的話呢？

（或者你有一個 `struct in6_addr`，想要以，呃，「十六進位與冒號」格式印出來。）在這個例子中，你會想要使用 `inet_ntop()` 函式（「ntop」的意思是「network to presentation」－如果比較好記的話，你可以稱它為「network to printable」），像是這樣：

```c
// IPv4：

char ip4[INET_ADDRSTRLEN];  // 存放 IPv4 字串的空間
struct sockaddr_in sa;      // 假設這裡已經填好了內容

inet_ntop(AF_INET, &(sa.sin_addr), ip4, INET_ADDRSTRLEN);

printf("The IPv4 address is: %s\n", ip4);

// IPv6：

char ip6[INET6_ADDRSTRLEN]; // 存放 IPv6 字串的空間
struct sockaddr_in6 sa6;    // 假設這裡已經填好了內容

inet_ntop(AF_INET6, &(sa6.sin6_addr), ip6, INET6_ADDRSTRLEN);

printf("The address is: %s\n", ip6);
```

當你呼叫它時，你會傳遞位址的型別（IPv4 或 IPv6）、該位址、一個指向儲存結果之字串的指標，與該字串的最大長度。（有兩個 macro（巨集）可以很方便地表示儲存最大的 IPv4 或 IPv6 位址所需的字串大小：`INET_ADDRSTRLEN` 與 `INET6_ADDRSTRLEN`。）

（另一個要再次注意的是以前的方法：以前做這類轉換的函式名為 `inet_ntoa()`，它也過時了，而且不能用在 IPv6。）

最後，這些函式只能用在數值的 IP address 上，它們不會用 DNS nameserver 來查詢主機名稱，如「`www.example.com`」。你可以使用 `getaddrinfo()` 來做這件事情，如同你稍後會看到的。
