# 9.19. select()

檢查 socket descriptors 是否就緒可讀或可寫

## 函式原型

```c
#include <sys/select.h>

int select(int n, fd_set *readfds, fd_set *writefds,
           fd_set *exceptfds, struct timeval *timeout);

FD_SET(int fd, fd_set *set);
FD_CLR(int fd, fd_set *set);
FD_ISSET(int fd, fd_set *set);
FD_ZERO(fd_set *set);
```

## 說明

`select()` 函式讓你可以同時檢查多個 sockets，檢查它們是否有資料等著要 `recv()`，或者是否你可以 `send()` 資料給它們而不會發生 blocking，或者是否有例外發生。

你可以使用如上述的 `FD_SET()` 等 macros（巨集）來填入你的 socket descriptors set。一旦有了 set，就可以透過下列的參數傳遞給這個函式：

* 如果你想要知道 set 上的哪些 sockets 有資料可以 `recv()`（就緒可讀），則將這個 set 放在 `readfds` 參數。
* 如果你想要知道 set 上的哪些 sockets 可以 `send()` 資料（就緒可寫），則將這個 set 放在 `writefds` 參數。
* 若你想知道哪些 sockets 有例外（錯誤）發生，則可以將 set 擺在 `exceptfds` 參數。

如果你對某些類型的事件沒有興趣，可以將相對應的參數設定為 `NULL`，全部都設定為 `NULL` 也可以。在 `select()` 返回之後，這些 sets 的值會改變，用以標示哪些 sockets 是就緒可讀、可寫，以及哪些有例外發生。

第一個參數 `n` 的值，是最大的那個 socket descriptor 數值（它們只是 `int`，還記得嗎？）再加上 1。

最後面的 `struct timeval` 型別參數 `timeout`，用來告訴 `select()` 要檢查這些 sets 多久。它會在 timeout 或有事件發生時返回，看哪個先發生。`struct timeval` 有兩個欄位：`tv_sec` 是秒（second）數，再加上 `tv_usec` 的微秒（microsecond）數（一秒鐘有 1,000,000 微秒）。

用到的 macros 功能如下：

* `FD_SET(int fd, fd_set *set);`：將 `fd` 新增至 `set`。
* `FD_CLR(int fd, fd_set *set);`：從 `set` 中移除 `fd`。
* `FD_ISSET(int fd, fd_set *set);`：若 `fd` 在 `set` 中則傳回 true。
* `FD_ZERO(fd_set *set);`：清除 `set` 中的全部項目。

給 Linux 使用者的提醒：Linux 的 `select()` 可能會傳回「就緒可讀」，但實際上並未就緒可讀，因而造成後續的 `read()` call 發生 block。你可以避開這個 bug，方法是對接收的 socket 設定 `O_NONBLOCK` 旗標，讓它改為回報 `EWOULDBLOCK` 錯誤，然後在發生這個錯誤時忽略它。將 socket 設定為 non-blocking 的細節，請參考 [`fcntl()` 使用手冊](fcntl.md)。

## 傳回值

成功時傳回 set 中的 descriptors 數量，若發生 timeout 時傳回 `0`，錯誤時傳回 `-1`（並設定相對應的 `errno`）。還有，sets 會被改過，用以表示哪幾個 sockets 是已經就緒的。

## 範例

```c
int s1, s2, n, rv;
fd_set readfds;
struct timeval tv;
char buf1[256], buf2[256];

// 假設此時我們已經將兩者都連線到 server
//s1 = socket(...);
//s2 = socket(...);
//connect(s1, ...)...
//connect(s2, ...)...

// 事先清空集合
FD_ZERO(&readfds);

// 將我們的 descriptor 加入集合
FD_SET(s1, &readfds);
FD_SET(s2, &readfds);

// 因為 s2 是第二個取得的，所以它「比較大」，我們用它
// 作為 select() 的 n 參數
n = s2 + 1;

// 等到任一個 socket 有資料可以 recv()
// （10.5 秒逾時）
tv.tv_sec = 10;
tv.tv_usec = 500000;
rv = select(n, &readfds, NULL, NULL, &tv);

if (rv == -1) {
    perror("select"); // select() 發生錯誤
} else if (rv == 0) {
    printf("Timeout occurred! No data after 10.5 seconds.\n");
} else {
    // 其中一個或兩個 descriptor 有資料
    if (FD_ISSET(s1, &readfds)) {
        recv(s1, buf1, sizeof buf1, 0);
    }
    if (FD_ISSET(s2, &readfds)) {
        recv(s2, buf2, sizeof buf2, 0);
    }
}
```

## 參考

[`poll()`](poll.md)
