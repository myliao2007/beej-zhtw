# 5.11. gethostname()－我是誰？

比 `getpeername()` 更簡單的函式是 `gethostname()`，它會傳回你執行程式的電腦名稱，這個名稱之後可以用在前面的 [`getaddrinfo()`](5-1-getaddrinfo-start.md)，用來查出你本機電腦的 IP address。

有什麼更有趣的嗎？

我可以想到一些事情，不過都跟 socket 程式設計無關。總之，它長這樣：

```c
#include <unistd.h>

int gethostname(char *hostname, size_t size);
```

參數很簡單：`hostname` 是指向字元陣列（array of chars）的指標，函式傳回時，裡面會存放主機名稱（hostname），而 `size` 是以 byte 為單位的 `hostname` 陣列長度。

函式在成功執行時傳回 `0`，在錯誤時傳回 `-1`，並一樣設定 `errno`。
