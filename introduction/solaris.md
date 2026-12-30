# 1.4. Solaris/SunOS/illumos 程式設計師該注意的事

在 Solaris 的各種變體或 SunOS 上編譯時，你需要指定一些額外的命令列參數，以連結（link）正確的函式庫（library）。為了達到這個目的，可以在編譯指令後面簡單加上「`-lnsl -lsocket -lresolv`」，類似這樣：

```shell
$ cc -o server server.c -lnsl -lsocket -lresolv
```

如果還是有錯誤訊息，你可以再試著加上一個 `-lxnet` 到命令列的尾端。我不太清楚這樣做了什麼事，不過有些人似乎需要它。

你可能會遇到問題的另一個地方，是呼叫 `setsockopt()`。它的原型與我 Linux 系統上的不一樣，所以不要用：

```c
int yes=1;
```

而是改成這樣：

```c
char yes='1';
```

因為我沒有 Sun 系統，所以我沒有測試過上面的資訊，這些只是別人用 email 跟我說的。
