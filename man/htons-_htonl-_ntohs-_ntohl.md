# 9.12. htons(), htonl(), ntohs(), ntohl()

將多位元組整數型別（multi-byte integer types）由 host byte order 轉換為 network byte order

## 函式原型

```c
#include <netinet/in.h>

uint32_t htonl(uint32_t hostlong);
uint16_t htons(uint16_t hostshort);
uint32_t ntohl(uint32_t netlong);
uint16_t ntohs(uint16_t netshort);
```

## 說明

純粹是為了讓你很不開心，不同的電腦在內部對多位元組整數（也就是任何大於 `char` 的整數）使用不同的 byte orderings（位元組順序）。結果就是，如果你從 Intel 主機用 `send()` 送出一個兩 bytes 的 `short int` 給 Mac 主機（我是指在它們也都成為 Intel 架構以前），在一台電腦上認為是 `1` 的數值，到了另一台電腦上卻會認為是 `256`，反之亦然。

解決這個問題的方法是請大家拋開這些歧見，並同意 Motorola 與 IBM 才是對的，而 Intel 的做法比較怪，所以我們都在送出資料以前，先將我們的 byte ordering 轉換為「big-endian」。因為 Intel 是「little-endian」的電腦，所以將我們偏好的 byte order 稱為「Network Byte Order」，在政治上會正確得多。所以這些函式會將你電腦原生的 byte order 轉換為 Network Byte Order，也可以再轉換回來。

（這表示在 Intel 電腦上，這些函式會調換全部的 bytes 順序，而在 PowerPC 上，它們什麼都不用做，因為這些 bytes 已經是 Network Byte Order 了。但無論如何你的程式碼應該每次都要用這些函式，因為有人可能會想在 Intel 電腦上編譯你的程式，而且還是得正常運作。）

注意，相關的型別是 32-bit（4 bytes，可能是 `int`）與 16-bit（2 bytes，很有可能是 `short`）的數值。

在許多系統上都有 64-bit 的版本。如果你的系統有的話，請查看 `<endian.h>` 中的 [`htobe64()`](https://man.archlinux.org/man/htobe64) 函式與它的親戚們（MacOS 顯然沒有）。而 GCC 也有[調換 byte 順序的內建函式](https://gcc.gnu.org/onlinedocs/gcc/Byte-Swapping-Builtins.html)，甚至可以支援到 128 bits。[或者你可以自己寫一個](https://beej.us/guide/bgnet/source/examples/htonll.c)，不過只有在 little-endian 的電腦上才需要真的進行調換！

不管怎樣，這些函式運作的方式就是，你要先決定是*從*（你電腦的）host byte order 轉換，還是從 network byte order 轉換。如果是從「host」，那你要呼叫的函式開頭就是「h」，否則就是代表「network」的「n」。函式名稱的中間永遠都是「to」，因為你是從某一種順序轉換到（to）另一種，而倒數第二個字母表示你要轉換*成*什麼。最後的字母就是資料的大小，「s」表示 short、「l」表示 long，如下所示：

| 函式 | 說明 |
| --- | --- |
| `htons()` | `h`ost `to` `n`etwork `s`hort |
| `htonl()` | `h`ost `to` `n`etwork `l`ong |
| `ntohs()` | `n`etwork `to` `h`ost `s`hort |
| `ntohl()` | `n`etwork `to` `h`ost `l`ong |

## 傳回值

每個函式都會傳回轉換過的值。

## 範例

```c
uint32_t some_long = 10;
uint16_t some_short = 20;

uint32_t network_byte_order;

// 轉換並送出
network_byte_order = htonl(some_long);
send(s, &network_byte_order, sizeof(uint32_t), 0);

some_short == ntohs(htons(some_short)); // 這個運算式為真
```
