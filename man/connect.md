# 9.3. connect()

將 socket 連線到 server

## 函式原型

```c
#include <sys/types.h>
#include <sys/socket.h>

int connect(int sockfd, const struct sockaddr *serv_addr,
            socklen_t addrlen);
```

## 說明

一旦你用 `socket()` call 建立了一個 socket descriptor 之後，你就可以使用名副其實的 `connect()` system call，將這個 socket 連線（connect）到遠端 server。你需要做的只有將 socket descriptor 與你想要進一步認識的 server address 傳遞給它。（喔，還有 address 的長度，這個通常會傳給這類的函式。）

通常這項資訊會透過呼叫 `getaddrinfo()` 取得，但是如果你願意，你也可以自行填寫 `struct sockaddr`。

若你尚未對這個 socket descriptor 呼叫 `bind()`，則會自動幫你綁定到你的 IP address 與一個隨機的 local port（本地連接埠）。如果你不是 server，這樣通常就很好了，因為你真的可以不用管你的 local port 是多少；你只要在意遠端的 port 是多少，這樣才能將它填在 `serv_addr` 參數中。如果你真的想要讓 client socket 使用特定的 IP address 與 port，那麼你*可以*呼叫 `bind()`，不過這種情況是很少見的。

一旦 socket 已經用 `connect()` 完成連線，你就可以盡情地用這個 socket 來 `send()` 與 `recv()` 資料。

特別注意：如果你用 `connect()` 將 `SOCK_DGRAM` UDP socket 連線到遠端主機，那麼除了 `sendto()` 與 `recvfrom()` 以外，你也可以使用 `send()` 與 `recv()`。如果你想的話。

## 傳回值

成功時傳回零，或者錯誤時傳回 `-1`（並設定相對應的 `errno`）。

## 範例

```c
// 連線到 www.example.com port 80（http）

struct addrinfo hints, *res;
int sockfd;

// 首先，用 getaddrinfo() 填好位址結構：

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;  // 使用 IPv4 或 IPv6 都可以
hints.ai_socktype = SOCK_STREAM;

// 下一行的 "http" 也可以改成 "80"：
getaddrinfo("www.example.com", "http", &hints, &res);

// 建立一個 socket：

sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);

// 將它連線到我們傳給 getaddrinfo() 的位址與 port：

connect(sockfd, res->ai_addr, res->ai_addrlen);
```

## 參考

[`socket()`](socket.md)、[`bind()`](bind.md)
