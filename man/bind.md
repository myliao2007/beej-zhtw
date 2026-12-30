# 9.2. bind()

將一個 socket 關聯到一個 IP address 及 port number

## 函式原型

```c
#include <sys/types.h>
#include <sys/socket.h>

int bind(int sockfd, struct sockaddr *my_addr, socklen_t addrlen);
```

## 說明

當遠端機器想要連線到你的 server 程式時，它需要兩項資訊：IP address 及 port number。而 `bind()` call 可以讓你做這件事。

首先你要呼叫 `getaddrinfo()`，將 destination address（目的位址）與 port 的資訊載入 `struct sockaddr`。然後你呼叫 `socket()` 以取得一個 socket descriptor，接著將這個 socket 與 address 傳遞給 `bind()`，然後 IP address 跟 port 就會很神奇地（使用真的魔法）跟 socket 綁在一起了！

如果你不知道你電腦的 IP address、或你知道你的電腦只有一個 IP address、或你不在意要用電腦上的哪個 IP address 時，你可以單純地在 `getaddrinfo()` 的 `hints` 參數中設定 `AI_PASSIVE` 旗標，這裡所做的事情就是將特別的值填入 `struct sockaddr` 的 IP address 欄位，以告訴 `bind()` 說它應該要自動填入這個主機的 IP address。

什麼？什麼？將什麼特別的值填入 `struct sockaddr` 的 IP address 欄位，就可以讓它自動填上目前主機的 address 呢？我會告訴你的，但是請記住這只適用於你手動填寫 `struct sockaddr` 時，如果不是，請依據上述方式，使用 `getaddrinfo()` 傳回的結果。在 IPv4 中，`struct sockaddr_in` 結構的 `sin_addr.s_addr` 欄位會設定為 `INADDR_ANY`；而在 IPv6 中，`struct sockaddr_in6` 結構的 `sin6_addr` 欄位會從全域變數 `in6addr_any` 載入。或者，若你正宣告一個新的 `struct in6_addr`，你可以將它初始化為 `IN6ADDR_ANY_INIT`。

最後，`addrlen` 參數應該設定為 `sizeof my_addr`。

譯註：這裡的 `my_addr` 是指位址結構本身（例如 `struct sockaddr_in`），不是函式原型中的那個指標。若使用 `getaddrinfo()`，直接傳入結果中的 `ai_addrlen` 即可。

## 傳回值

成功時傳回零，或者錯誤時傳回 `-1`（並設定相對應的 `errno`）。

## 範例

```c
// 使用 getaddrinfo() 的現代做法

struct addrinfo hints, *res;
int sockfd;

// 首先，用 getaddrinfo() 填好位址結構：

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;  // 使用 IPv4 或 IPv6 都可以
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_PASSIVE;     // 幫我填好我的 IP

getaddrinfo(NULL, "3490", &hints, &res);

// 建立一個 socket：
// （你其實應該走訪 "res" 鏈結串列，並進行錯誤檢查！）

sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);

// 將它綁定到我們傳給 getaddrinfo() 的 port：

bind(sockfd, res->ai_addr, res->ai_addrlen);
```

```c
// 手動填寫結構的範例，IPv4

struct sockaddr_in myaddr;
int s;

myaddr.sin_family = AF_INET;
myaddr.sin_port = htons(3490);

// 你可以指定一個 IP 位址：
inet_pton(AF_INET, "63.161.169.137", &(myaddr.sin_addr));

// 或者你可以讓它自動選擇一個：
myaddr.sin_addr.s_addr = INADDR_ANY;

s = socket(PF_INET, SOCK_STREAM, 0);
bind(s, (struct sockaddr*)&myaddr, sizeof myaddr);
```

## 參考

[`getaddrinfo()`](getaddrinfo-_freeaddrinfo-_gaistrerror.md)、[`socket()`](socket.md)、[`struct sockaddr_in`](struct_sockaddr_and_pals.md)、[`struct in_addr`](struct_sockaddr_and_pals.md)
