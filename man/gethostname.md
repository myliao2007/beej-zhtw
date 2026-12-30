# 9.6. gethostname()

傳回系統的主機名稱（host name）

## 函式原型

```c
#include <sys/unistd.h>

int gethostname(char *name, size_t len);
```

## 說明

你的系統有一個名字，大家都有的。跟我們一直在談的其它網路相關的東西比起來，這是比較偏向 Unix 的東西，只是它仍有其用途。

例如：你可以取得你的主機名稱，接著呼叫 `gethostbyname()` 找出你電腦的 IP address。

`name` 參數應該指向一個用來存放主機名稱的緩衝區，而 `len` 是該緩衝區的大小（單位是 byte）。`gethostname()` 不會覆寫到緩衝區結尾之後的地方（它可能會傳回錯誤，或者只是停止寫入），而且如果緩衝區還有空間，它會在字串結尾加上 `NUL`。

## 傳回值

成功時傳回零，或者錯誤時傳回 `-1`（並設定相對應的 `errno`）。

## 範例

```c
char hostname[128];

gethostname(hostname, sizeof hostname);
printf("My hostname: %s\n", hostname);
```

## 參考

[`gethostbyname()`](gethostbyname-_gethostbyaddr.md)
