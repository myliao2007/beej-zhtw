# 9.1. accept()

接受從 listening socket 進來的連線

## 函式原型（Prototype）

```c
#include <sys/types.h>
#include <sys/socket.h>

int accept(int s, struct sockaddr *addr, socklen_t *addrlen);
```

## 說明

一旦你費了一番功夫取得 `SOCK_STREAM` socket，並用 `listen()` 將 socket 設定好可以接受進來的連線，接著你就能呼叫 `accept()`，真正取得一個新的 socket descriptor，做為後續與新連線 client 溝通之用。

原本用來 listen 的 socket 仍然還是會留著，當有更多新連線進來時，一樣是用 `accept()` call 來接受新的連線。

* `s`：`listen()` 中的 socket descriptor。
* `addr`：這裡會填入連線到你這裡的那一端的位址。
* `addrlen`：這裡會填入 `addr` 參數中傳回的資料結構的 `sizeof()`。如果你假設收到的是 `struct sockaddr_in`，你可以放心忽略這個值。而你知道一定是，因為這就是你原本傳遞的 `addr` 型別。

`accept()` 通常會 block（阻塞），而你可以使用 `select()` 事先查看 listen 中的 socket descriptor，檢查它是否「就緒可讀（ready to read）」。若為就緒可讀，則表示有新的連線正在等待被 `accept()`！耶！另一個方式是用 `fcntl()` 對 listen 中的 socket 設定 `O_NONBLOCK` 旗標，然後它就永遠不會 block，而是選擇傳回 `-1`，並將 `errno` 設定為 `EWOULDBLOCK`。

由 `accept()` 傳回的 socket descriptor 是如假包換的 socket descriptor，已經開啟並與遠端主機連線。當你用完時，必須用 `close()` 關閉它。

## 傳回值

`accept()` 傳回新連線的 socket descriptor，錯誤時傳回 `-1`，並將 `errno` 設定適當的值。

## 範例

```c
struct sockaddr_storage their_addr;
socklen_t addr_size;
struct addrinfo hints, *res;
int sockfd, new_fd;

// 首先，用 getaddrinfo() 填好位址結構：

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC;  // 使用 IPv4 或 IPv6 都可以
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_PASSIVE;     // 幫我填好我的 IP

getaddrinfo(NULL, MYPORT, &hints, &res);

// 建立 socket，綁定它，然後在上面監聽：

sockfd = socket(res->ai_family, res->ai_socktype, res->ai_protocol);
bind(sockfd, res->ai_addr, res->ai_addrlen);
listen(sockfd, BACKLOG);

// 現在接受一個進來的連線：

addr_size = sizeof their_addr;
new_fd = accept(sockfd, (struct sockaddr *)&their_addr, &addr_size);

// 可以用 socket descriptor new_fd 通訊了！
```

## 參考

[`socket()`](socket.md)、[`getaddrinfo()`](getaddrinfo-_freeaddrinfo-_gaistrerror.md)、[`listen()`](listen.md)、[`struct sockaddr_in`](struct_sockaddr_and_pals.md)
