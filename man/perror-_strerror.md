# 9.16. perror(), strerror()

輸出易讀的錯誤訊息字串

## 函式原型

```c
#include <stdio.h>
#include <string.h>   // 供 strerror() 使用

void perror(const char *s);
char *strerror(int errnum);
```

## 說明

因為有這麼多函式在錯誤時都是傳回 `-1`，並將 `errno` 變數的值設定為某個數字，如果你可以很簡單地用看得懂的格式將它印出來，這樣就更完美了。

感謝上天，`perror()` 可以。如果你想要在錯誤訊息前加上一些敘述，你可以將 `s` 參數指向它（或你可以將 `s` 設定為 `NULL`，這樣就不會印出額外的訊息）。

簡單說，這個函式會取得 `errno` 的值，比如 `ECONNRESET`，然後漂亮地印出來，像是「Connection reset by peer.」（對方重置連線）。

函式 `strerror()` 非常類似 `perror()`，不同之處是它會依據所給的值，傳回一個指向錯誤訊息字串的指標（通常你會傳 `errno` 變數）。

## 傳回值

`strerror()` 傳回指向錯誤訊息字串的指標。

## 範例

```c
int s;

s = socket(PF_INET, SOCK_STREAM, 0);

if (s == -1) { // 發生了某個錯誤
    // 印出 "socket error: " + 錯誤訊息：
    perror("socket error");
}

// 同樣地：
if (listen(s, 10) == -1) {
    // 這會印出 "an error: " + 來自 errno 的錯誤訊息：
    printf("an error: %s\n", strerror(errno));
}
```

## 參考

[`errno`](errno.md)
