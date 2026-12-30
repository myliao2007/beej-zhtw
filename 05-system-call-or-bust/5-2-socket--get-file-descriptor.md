# 5.2. socket()－取得 File Descriptor！

我想沒辦法再拖下去了，我一定得講一下 `socket()` system call，它長這樣：

```c
#include <sys/types.h>
#include <sys/socket.h>

int socket(int domain, int type, int protocol);
```

可是這些參數是什麼？

它們可以讓你設定想要的 socket 類型（IPv4 或 IPv6，stream 或 datagram 以及 TCP 或 UDP）。

以前的人會寫死這些值，而你當然還是可以這樣做。（`domain` 是 `PF_INET` 或 `PF_INET6`，`type` 是 `SOCK_STREAM` 或 `SOCK_DGRAM`，而 `protocol` 可以設定為 `0`，用來幫給予的 `type` 選擇適當的協定。或者你可以呼叫 `getprotobyname()` 來查詢你想要的協定，「tcp」或「udp」。）

`PF_INET` 是 `AF_INET` 的親戚，而 `AF_INET` 就是你在初始化 `struct sockaddr_in` 的 `sin_family` 欄位時會用到的。實際上，它們的關係很近，所以其實它們的值也都一樣，而許多程式設計師會呼叫 `socket()`，並以 `AF_INET` 取代 `PF_INET` 來做為第一個參數傳遞。

現在，你可以去拿點牛奶跟餅乾，因為又是說故事時間了。

在很久很久以前，人們認為一個位址家族（address family，就是「`AF_INET`」中「AF」所代表的意思），或許可以支援好幾種協定，而這些協定是以它們的協定家族（protocol family，就是「`PF_INET`」中「PF」所代表的意思）來稱呼。這件事並沒有發生。之後它們都過著幸福快樂的日子，結束。

所以最正確的做法是在你的 `struct sockaddr_in` 中使用 `AF_INET`，而在呼叫 `socket()` 時使用 `PF_INET`。

總之，這樣就夠了。你真正該做的，是使用呼叫 `getaddrinfo()` 得到的值，並將這些值直接餵給 `socket()`，像這樣：

```c
int s;
struct addrinfo hints, *res;

// 進行查詢
// [假設我們已經填好了 "hints" 結構]
getaddrinfo("www.example.com", "http", &hints, &res);

// 再次提醒，你應該對 getaddrinfo() 做錯誤檢查，並且走訪
// "res" 鏈結串列找出可用的節點，而不是直接
// 假設第一個就能用（這裡有許多範例都是這樣做的）。
// 真正的範例請參考 client/server 章節。

s = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
```

`socket()` 單純傳回給你一個之後 system call 可以用的 *socket descriptor*，錯誤時會傳回 `-1`。全域變數 `errno` 會設定為該錯誤的值（細節請見 [`errno`](../man/errno.md) 的 man 使用手冊，以及在多執行緒程式中使用 `errno` 的簡短說明）。

好啦，好啦，可是這個 socket 有什麼用？答案是它本身真的沒什麼用，你需要繼續閱讀並呼叫更多 system call，它才會有意義。
