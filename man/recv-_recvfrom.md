# 9.18. recv(), recvfrom()

接收 socket 的資料

## 函式原型

```c
#include <sys/types.h>
#include <sys/socket.h>

ssize_t recv(int s, void *buf, size_t len, int flags);
ssize_t recvfrom(int s, void *buf, size_t len, int flags,
                 struct sockaddr *from, socklen_t *fromlen);
```

## 說明

一旦你設定好 socket 並建立了連線，你就可以開始讀取遠端送來的資料（TCP `SOCK_STREAM` socket 使用 `recv()`，UDP `SOCK_DGRAM` socket 使用 `recvfrom()`）。

這兩個函式都會用到 socket descriptor `s`、指向緩衝區的指標 `buf`、緩衝區的大小 `len`（單位是 byte）、以及一組控制函式運作方式的 `flags`。

此外，`recvfrom()` 會需要一個 `struct sockaddr*` 型別的 `from`，這可以讓你知道資料來自何處，並會將 `struct sockaddr` 的大小填入 `fromlen`。（你也必須將 `fromlen` 初始化為 `from` 或 `struct sockaddr` 的大小。）

所以你可以傳遞哪些奇妙的旗標給這個函式呢？這裡列出一部分，但是更多資訊以及你系統實際支援的功能，你應該要自行查看你的 man 使用手冊。你可以用 OR 位元運算來同時使用這些旗標，如果你只是想要使用一般香草口味的 `recv()`，那只要將 `flags` 設定為 `0` 就可以了。

* `MSG_OOB`：接收 Out of Band（頻外）資料。這就是接收對方用 `send()` 搭配 `MSG_OOB` 旗標送給你的資料的方式。身為接收端，會有 `SIGURG` 訊號來告訴你有緊急資料（urgent data）。你可以在這個訊號的處理常式（handler）中，搭配 `MSG_OOB` 旗標來呼叫 `recv()`。
* `MSG_PEEK`：如果你想要「假裝」呼叫 `recv()`，你可以搭配這個旗標來呼叫。這會告訴你，當你「真的」呼叫 `recv()`（也就是*沒有*搭配 `MSG_PEEK` 旗標）時，緩衝區中有哪些資料在等著你。這就像是下一次 `recv()` call 的搶先預覽。
* `MSG_WAITALL`：告訴 `recv()`，在收到你在 `len` 參數所指定的全部資料以前別想返回。不過在極端的情況下，它還是會無視你的期望，比如遇到訊號中斷了 call、發生了一些錯誤、或者遠端關閉連線之類的情況。這就別跟它計較了。

當你呼叫 `recv()` 時，它會 block，直到有一些資料可以讀取。如果你希望它不會 block，那麼可以將 socket 設定為 non-blocking，或者是在呼叫 `recv()` 或 `recvfrom()` 以前，使用 `select()` 或 `poll()` 檢查是否有進來的資料。

## 傳回值

傳回實際接收的 bytes 數量（可能會比你在 `len` 參數中要求的還要少），錯誤時傳回 `-1`（並設定相對應的 `errno`）。

若遠端關閉了連線，則 `recv()` 會傳回 `0`，這是一般用來判斷遠端是否關閉連線的方式。正常一點是好事，叛逆份子！

## 範例

```c
// stream sockets 與 recv()

struct addrinfo hints, *res;
int sockfd;
char buf[512];
int byte_count;

// 取得主機資訊，建立 socket，並連線它
memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;  // 使用 IPv4 或 IPv6 都可以
hints.ai_socktype = SOCK_STREAM;
getaddrinfo("www.example.com", "3490", &hints, &res);
sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
connect(sockfd, res->ai_addr, res->ai_addrlen);

// 好的！既然已經連線了，我們可以接收一些資料！
byte_count = recv(sockfd, buf, sizeof buf, 0);
printf("recv()'d %d bytes of data in buf\n", byte_count);
```

```c
// datagram sockets 與 recvfrom()

struct addrinfo hints, *res;
int sockfd;
int byte_count;
socklen_t fromlen;
struct sockaddr_storage addr;
char buf[512];
char ipstr[INET6_ADDRSTRLEN];

// 取得主機資訊，建立 socket，綁定到 port 4950
memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;  // 使用 IPv4 或 IPv6 都可以
hints.ai_socktype = SOCK_DGRAM;
hints.ai_flags = AI_PASSIVE;
getaddrinfo(NULL, "4950", &hints, &res);
sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
bind(sockfd, res->ai_addr, res->ai_addrlen);

// 不需要 accept()，只要 recvfrom()：

fromlen = sizeof addr;
byte_count = recvfrom(sockfd, buf, sizeof buf, 0,
                      (struct sockaddr *)&addr, &fromlen);

printf("recv()'d %d bytes of data in buf\n", byte_count);
printf("from IP address %s\n",
    inet_ntop(addr.ss_family,
        addr.ss_family == AF_INET?
            (void *)&((struct sockaddr_in *)&addr)->sin_addr:
            (void *)&((struct sockaddr_in6 *)&addr)->sin6_addr,
        ipstr, sizeof ipstr));
```

## 參考

[`send()`](send-_sendto.md)、[`sendto()`](send-_sendto.md)、[`select()`](select.md)、[`poll()`](poll.md)、[Blocking（阻塞）](../advanced_tech/blocking.md)
