# 9.4. close()

關閉 socket descriptor

## 函式原型

```c
#include <unistd.h>

int close(int s);
```

## 說明

不論你調配出什麼瘋狂的計畫，在你用完 socket，而且不想再 `send()` 或 `recv()`，或者說，不想再對這個 socket 做*任何事情*時，你可以將它 `close()`，而它就會被釋放，永遠不會再用到。

遠端可以用兩種方法判斷是否發生了這件事。第一種是：若遠端呼叫 `recv()`，它會傳回 `0`。第二種是：若遠端呼叫 `send()`，它會收到 `SIGPIPE` 訊號（signal），且 `send()` 會傳回 `-1`，並將 `errno` 設定為 `EPIPE`。

**Windows 系統的使用者**：你要用的函式是 `closesocket()`，而不是 `close()`。如果你試著對 socket descriptor 使用 `close()`，那麼 Windows 有可能會生氣……而你不會喜歡它生氣的樣子。

## 傳回值

成功時傳回零，或者錯誤時傳回 `-1`（並設定相對應的 `errno`）。

## 範例

```c
s = socket(PF_INET, SOCK_DGRAM, 0);
.
.
.
// 做一大堆事情……*轟隆隆！*
.
.
.
close(s);  // 其實沒什麼特別的。
```

## 參考

[`socket()`](socket.md)、[`shutdown()`](shutdown.md)
