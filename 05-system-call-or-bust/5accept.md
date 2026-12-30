# 5.6. accept()－「謝謝你 call 3490 port」

準備好，`accept()` call 有點奇妙！會發生的事情就是：很遠的人會試著 `connect()` 到你的電腦正在 `listen()` 的 port。他們的連線會排隊等待被 `accept()`。你呼叫 `accept()`，告訴它要取得擱置中的（pending）連線。它會傳回給你一個專屬這個連線的*全新 socket file descriptor*！沒錯，你突然用一個的價錢買到了*兩個 socket file descriptor*！原本的 socket file descriptor 仍然正在 listen 後續的連線，而新建立的 socket file descriptor 終於可以用來 `send()` 與 `recv()` 了。我們到了！

呼叫如下：

```c
#include <sys/types.h>
#include <sys/socket.h>

int accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen);
```

`sockfd` 是正在進行 `listen()` 的 socket descriptor。很簡單。`addr` 通常是一個指向 local `struct sockaddr_storage` 的指標，這是存放進來的連線相關資訊的地方（而你可以用它來得知是哪一台主機從哪一個 port 呼叫你的）。`addrlen` 是一個 local 的整數變數，應該在將它的位址傳遞給 `accept()` 以前，將它設定為 `sizeof(struct sockaddr_storage)`。`accept()` 不會存放更多的 bytes（位元組）到 `addr`。若它存放了較少的 bytes 進去，它會改變 `addrlen` 的值來反映。

你猜怎麼著？`accept()` 在錯誤發生時會傳回 `-1` 並設定 `errno`。我敢說你一定沒想到。

跟前面一樣，一次要吸收這些有點多，所以這裡有一段範例程式供你細讀：

```c
#include <string.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>

#define MYPORT "3490"  // 使用者將連線的 port
#define BACKLOG 10     // 佇列中可以容納多少個擱置中的連線（pending connections）

int main(void)
{
    struct sockaddr_storage their_addr;
    socklen_t addr_size;
    struct addrinfo hints, *res;
    int sockfd, new_fd;

    // !! 不要忘了幫這些呼叫做錯誤檢查 !!

    // 首先，用 getaddrinfo() 填好位址結構：

    memset(&hints, 0, sizeof hints);
    hints.ai_family = AF_UNSPEC;  // 使用 IPv4 或 IPv6 都可以
    hints.ai_socktype = SOCK_STREAM;
    hints.ai_flags = AI_PASSIVE;     // 幫我填好我的 IP

    getaddrinfo(NULL, MYPORT, &hints, &res);

    // 建立 socket，綁定它，然後在上面監聽：

    sockfd = socket(res->ai_family, res->ai_socktype,
                                                 res->ai_protocol);
    bind(sockfd, res->ai_addr, res->ai_addrlen);
    listen(sockfd, BACKLOG);

    // 現在接受一個進來的連線：

    addr_size = sizeof their_addr;
    new_fd = accept(sockfd, (struct sockaddr *)&their_addr,
                                                       &addr_size);

    // 可以用 socket descriptor new_fd 通訊了！
    .
    .
    .
```

一樣，我們會將 socket descriptor `new_fd` 用於全部的 `send()` 與 `recv()` 呼叫。若你從頭到尾只需要一個連線，而且你想要的話，可以用 `close()` 關閉正在 listen 的 `sockfd`，以避免有更多的連線進入同樣的 port。
