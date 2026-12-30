# 7.1. Blocking（阻塞）

你聽過 blocking，不過它到底是什麼鬼東西呢？簡而言之，「block」就是「sleep（休眠）」的技術術語。你在前面執行 `listener` 時可能有注意到，它只是一直在那邊等待，直到有封包抵達。實際的情況是，它呼叫了 `recvfrom()`，可是沒有資料，所以 `recvfrom()` 就「block」了（也就是在那裡睡覺），直到有資料抵達為止。

很多函式都會 block，`accept()` 會 block，全部的 `recv()` 函式都會 block。它們之所以能這麼做，是因為它們被允許這麼做。

當你一開始用 `socket()` 建立 socket descriptor 時，kernel（核心）會將它設定為 blocking。若你不想要 blocking socket，你必須呼叫 `fcntl()`：

```c
#include <unistd.h>
#include <fcntl.h>
.
.
.
sockfd = socket(PF_INET, SOCK_STREAM, 0);
fcntl(sockfd, F_SETFL, O_NONBLOCK);
.
.
.
```

將 socket 設定為 non-blocking（非阻塞），你就能有效地「poll（輪詢）」socket 以取得資訊。如果你試著讀取 non-blocking socket，而 socket 沒有資料時，函式不能 block，而是傳回 `-1`，並將 `errno` 設定為 `EAGAIN` 或 `EWOULDBLOCK`。

（等等，它會傳回 `EAGAIN` *或* `EWOULDBLOCK`？那你該檢查哪一個呢？規格其實並沒有指定你的系統會傳回哪一個，所以為了可移植性，兩個都要檢查。）

然而，一般來說，這樣 polling 是不好的想法。如果你讓程式一直忙著查 socket 上是否有資料，就會瘋狂地吃掉 CPU 的時間。要檢查 socket 是否有資料等著讀取，比較漂亮的解法是下一節的 [`poll()`](poll.md)。
