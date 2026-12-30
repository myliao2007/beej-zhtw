# 9.22. shutdown()

停止對 socket 繼續傳送與接收

## 函式原型

```c
#include <sys/socket.h>

int shutdown(int s, int how);
```

## 說明

夠了！我受夠了！不准再對這個 socket 進行 `send()`，但是我仍然想要用它 `recv()` 資料！或者反過來！那我該怎麼做呢？

當你使用 `close()` 關閉 socket descriptor 時，它會將 socket 的讀取與寫入兩端都關閉，並且釋放 socket descriptor。若你只想要關閉其中一端，你就可以使用這個 `shutdown()` call。

在這些參數中，`s` 顯然是你想要進行動作的 socket，而要進行什麼樣的動作，則由 `how` 參數指定。`how` 可以是 `SHUT_RD` 以禁止後續的 `recv()`，`SHUT_WR` 以禁止後續的 `send()`，或者 `SHUT_RDWR` 將兩者都禁止。

要注意 `shutdown()` 並不會釋放 socket descriptor，所以即使 socket 已經整個 shutdown 了，最終仍然得透過 `close()` 關閉 socket。

這是蠻少用的 system call。

## 傳回值

成功時傳回零，或者錯誤時傳回 `-1`（並設定相對應的 `errno`）。

## 範例

```c
int s = socket(PF_INET, SOCK_STREAM, 0);

// ……在這裡做一些 send() 之類的事情……

// 既然我們已經完成了，就不再允許任何 send()：
shutdown(s, SHUT_WR);
```

## 參考

[`close()`](close.md)
