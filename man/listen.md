# 9.15. listen()

告訴 socket 要監聽（listen）進來的連線

## 函式原型

```c
#include <sys/socket.h>

int listen(int s, int backlog);
```

## 說明

你可以用你的 socket descriptor（利用 `socket()` system call 建立的），並告訴它要監聽進來的連線。各位，這就是 server 與 client 的差異。

`backlog` 參數的意義依你所用的系統而有所不同，不過大致上，它代表在 kernel 開始拒絕新連線以前，你可以有多少個等待中的連線。所以當新的連線進來時，你應該盡快用 `accept()` 接受它們，讓 backlog 不會滿出來。試著將它設定成 10 左右，然後在高負載時，若你的 clients 開始出現「Connection refused」（拒絕連線），就將這個值提高。

在呼叫 `listen()` 以前，你的 server 應該要先呼叫 `bind()`，將自己綁定到一個特定的 port number。這個（在 server 的 IP address 上的）port number 就是 clients 要連線的 port。

## 傳回值

成功時傳回零，或者錯誤時傳回 `-1`（並設定相對應的 `errno`）。

## 範例

```c
struct addrinfo hints, *res;
int sockfd;

// 首先，用 getaddrinfo() 填好位址結構：

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;  // 使用 IPv4 或 IPv6 都可以
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_PASSIVE;     // 幫我填好我的 IP

getaddrinfo(NULL, "3490", &hints, &res);

// 建立一個 socket：

sockfd = socket(res->ai_family, res->ai_socktype,
    res->ai_protocol);

// 將它綁定到我們傳給 getaddrinfo() 的 port：

bind(sockfd, res->ai_addr, res->ai_addrlen);

listen(sockfd, 10); // 將 sockfd 設定為 server 的 socket

// 然後在下面某處放一個 accept() 迴圈
```

## 參考

[`accept()`](accept.md)、[`bind()`](bind.md)、[`socket()`](socket.md)
