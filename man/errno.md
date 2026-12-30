# 9.10. errno

儲存上次 system call 的錯誤碼

## 函式原型

```c
#include <errno.h>

int errno;
```

## 說明

這個變數用來儲存許多 system call 的錯誤資訊。你應該還記得，像是 `socket()` 與 `listen()` 這類的東西，在錯誤時會傳回 `-1`，並設定 `errno` 的確切值，讓你可以知道發生了什麼樣的錯誤。

標頭檔 `errno.h` 列出了許多錯誤的常數符號名稱，比如：`EADDRINUSE`、`EPIPE`、`ECONNREFUSED` 等。你本機上的 man 使用手冊會告訴你錯誤時所傳回的錯誤碼有哪些，而你可以在執行期利用這些錯誤碼，用不同的方式來處理不同的錯誤。

或者，更常見的是，你可以呼叫 `perror()` 或 `strerror()`，取得人們方便閱讀的錯誤訊息。

對於喜歡用多執行緒（multithreading）的人，有件事需要注意：就是多數系統會以 threadsafe（執行緒安全）的方式來定義 `errno`。（也就是說，它實際上並不是一個全域變數，但是它的行為就跟單執行緒環境中的全域變數一樣。）

## 傳回值

這個變數的值是最近發生的錯誤，如果上次的動作是成功的，這個值可能會是代表「成功」的代碼。

## 範例

```c
s = socket(PF_INET, SOCK_STREAM, 0);
if (s == -1) {
    perror("socket"); // 或使用 strerror()
}

tryagain:
if (select(n, &readfds, NULL, NULL, NULL) == -1) {
    // 發生錯誤了！！

    // 如果只是被中斷，就重新啟動 select() 呼叫：
    if (errno == EINTR) goto tryagain;  // 啊啊啊！goto！！！

    // 否則就是更嚴重的錯誤：
    perror("select");
    exit(1);
}
```

## 參考

[`perror()`](perror-_strerror.md)、[`strerror()`](perror-_strerror.md)
