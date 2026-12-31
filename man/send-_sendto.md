# 9.21. send(), sendto()

透過 socket 送出資料

## 函式原型

```c
#include <sys/types.h>
#include <sys/socket.h>

ssize_t send(int s, const void *buf, size_t len, int flags);
ssize_t sendto(int s, const void *buf, size_t len,
               int flags, const struct sockaddr *to,
               socklen_t tolen);
```

## 說明

這些函式透過 socket 傳送資料，一般而言，`send()` 用在已連線的 TCP `SOCK_STREAM` socket，而 `sendto()` 用在免連線的 UDP `SOCK_DGRAM` socket。對於免連線的 sockets，你每次送出封包時都必須指定目的地，而這就是為什麼 `sendto()` 的最後幾個參數要定義封包的目的地。

在 `send()` 與 `sendto()` 中，`s` 參數是 socket、`buf` 是指向要傳送資料的指標、`len` 是你想要傳送的 bytes 數量、而 `flags` 讓你可以指定更多資訊，決定要如何傳送資料。如果你只是想要送「一般」的資料，可以將 `flags` 設定為零。這裡有些常用的旗標，細節可以參考你電腦上的 `send()` man 使用手冊：

* `MSG_OOB`：以「out of band」（頻外）資料送出。TCP 支援這項功能，而這個方法可以用來告訴接收端的系統，這筆資料的優先權比一般資料高。接收端會收到 `SIGURG` 訊號，並且可以直接接收這筆資料，而不需要先接收完佇列中其它的一般資料。
* `MSG_DONTROUTE`：不要透過 router 送出這筆資料，只將它留在本地端。
* `MSG_DONTWAIT`：若 `send()` 會因為外送流量堵塞而導致 block，讓它傳回 `EAGAIN`。這類似「只針對這次的 `send()` 啟用 non-blocking」，細節請參考 [blocking（阻塞）](../advanced_tech/blocking.md)章節。
* `MSG_NOSIGNAL`：若你 `send()` 的遠端主機不再 `recv()` 資料了，一般你會收到 `SIGPIPE` 訊號，加上這個旗標可以避免觸發這個訊號。

## 傳回值

傳回實際送出的 bytes 數量，錯誤時傳回 `-1`（並設定相對應的 `errno`）。注意，實際上送出的 bytes 數量有可能會少於你要求傳送的數量！請參考[不完整傳送的後續處理](../advanced_tech/7incomplete.md)章節，那裡有個輔助函式可以處理這個問題。

還有，若 socket 已經被任何一方關閉，則呼叫 `send()` 的 process 會收到 `SIGPIPE` 訊號。（除非在呼叫 `send()` 時有搭配 `MSG_NOSIGNAL` 旗標。）

譯註：如果是你自己先用 `close()` 關閉了這個 socket descriptor，再呼叫 `send()` 時會得到 `EBADF` 錯誤，而不是 `SIGPIPE`；用 `shutdown()` 關閉傳送方向之後再 `send()`，才會收到 `SIGPIPE`。

## 範例

```c
int spatula_count = 3490;
char *secret_message = "The Cheese is in The Toaster";

int stream_socket, dgram_socket;
struct sockaddr_in dest;
int temp;

// 首先是 TCP stream sockets：

// 假設 sockets 已經建立並連線
//stream_socket = socket(...
//connect(stream_socket, ...

// 轉換為 Network Byte Order
temp = htonl(spatula_count);
// 以一般方式送出資料：
send(stream_socket, &temp, sizeof temp, 0);

// 以 out-of-band 方式送出秘密訊息：
send(stream_socket, secret_message, strlen(secret_message)+1,
        MSG_OOB);

// 現在是 UDP datagram sockets：
//getaddrinfo(...
//dest = ... // 假設 "dest" 存放了目的位址
//dgram_socket = socket(...

// 以一般方式送出秘密訊息：
sendto(dgram_socket, secret_message, strlen(secret_message)+1, 0,
       (struct sockaddr*)&dest, sizeof dest);
```

## 參考

[`recv()`](recv-_recvfrom.md)、[`recvfrom()`](recv-_recvfrom.md)
