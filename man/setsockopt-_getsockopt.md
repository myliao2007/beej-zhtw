# 9.20. setsockopt(), getsockopt()

為 socket 設定多個選項

## 函式原型

```c
#include <sys/types.h>
#include <sys/socket.h>

int getsockopt(int s, int level, int optname, void *optval,
               socklen_t *optlen);
int setsockopt(int s, int level, int optname, const void *optval,
               socklen_t optlen);
```

## 說明

Sockets 是可以高度設定的野獸。事實上，它們可以設定的東西多到我甚至不打算在這裡全部介紹。反正這大概也跟系統有關。但是我會講些基礎的部分。

很明顯地，這些函式是用來取得與設定 socket 的某些選項。在 Linux 系統上，全部的 socket 資訊都在 man 使用手冊第 7 節的 socket 頁面（輸入「`man 7 socket`」就可以取得這些好東西）。

至於參數，`s` 是你想要設定的 socket，`level` 應該要設定為 `SOL_SOCKET`，然後你可以將 `optname` 設定為你有興趣的名稱。同樣地，完整的選項請參考你的 man 使用手冊，這邊只介紹比較好玩的那一部分：

* `SO_BINDTODEVICE`：將這個 socket 綁定到類似 `eth0` 的 symbolic device（裝置名稱），而不是用 `bind()` 將它綁定到一個 IP address。在 Unix 底下輸入 `ifconfig` 指令可以查看裝置名稱。
* `SO_REUSEADDR`：除非已經有 listening socket 綁定到這個 port，不然可以允許其它的 sockets `bind()` 這個 port。這樣可以讓你在 server 當機之後，重新啟動 server 時不會遇到「Address already in use」（位址已經在使用中）這個錯誤訊息。
* `SO_BROADCAST`：讓 UDP datagram（`SOCK_DGRAM`）sockets 可以傳送封包到廣播位址（broadcast address），以及接收來自廣播位址的封包。這對 TCP stream sockets 毫無作用，*完全沒有*！！哈哈哈！

至於 `optval` 參數，通常是個指向 `int` 的指標，用來表示設定的值。若是 booleans，零為 false（假），而非零為 true（真）。除非在你的系統上不一樣，不然這是不爭的事實。如果沒有參數要傳遞，可以將 `optval` 設定為 `NULL`。

最後一個參數 `optlen` 應該設定為 `optval` 的長度，大概是 `sizeof(int)`，但是會依據選項而有所不同。注意，在 `getsockopt()` 的情況下，這是一個指向 `socklen_t` 的指標，它指定了 `optval` 中可以儲存的物件最大的大小（以防止緩衝區溢位）。而 `getsockopt()` 會修改 `optlen` 的值，用以反映實際設定的 bytes 數量。

**警告**：在一些系統上（特別是 Sun 與 Windows），這個選項會是個 `char`，而不是 `int`，比如：會設定為 `'1'` 的字元值，而不是 `1` 的 `int` 值。同樣地，細節請用「`man setsockopt`」以及「`man 7 socket`」參考你自己的 man 使用手冊！

## 傳回值

成功時傳回零，或者錯誤時傳回 `-1`（並設定相對應的 `errno`）。

## 範例

```c
int optval;
socklen_t optlen = sizeof optval;
char *optval2;

// 將 socket 的 SO_REUSEADDR 設定為 true（1）：
optval = 1;
setsockopt(s1, SOL_SOCKET, SO_REUSEADDR, &optval, sizeof optval);

// 將 socket 綁定到裝置名稱（不一定能在所有系統上運作）：
optval2 = "eth1"; // 長度為 4 位元組，所以下面是 4：
setsockopt(s2, SOL_SOCKET, SO_BINDTODEVICE, optval2, 4);

// 看看 SO_BROADCAST 旗標是否已設定：
getsockopt(s3, SOL_SOCKET, SO_BROADCAST, &optval, &optlen);
if (optval != 0) {
    printf("SO_BROADCAST enabled on s3!\n");
}
```

## 參考

[`fcntl()`](fcntl.md)
