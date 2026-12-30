# 7.4. 不完整傳送的後續處理

還記得前面的 [`send()` 章節](../05-system-call-or-bust/5send.md)嗎？當時我不是提過 `send()` 可能不會將你所要求的資料全部送出嗎？也就是說，雖然你想要送出 512 bytes，但是 `send()` 只傳回 412。那剩下的 100 個 bytes 到哪去了呢？

好的，其實它們還在你的小緩衝區裡，等著被送出去。因為你無法控制的因素，kernel 決定不要用一個 chunk（區塊）將全部的資料送出，而現在，我的朋友，要不要把資料送出去就看你了。

你可以寫一個像這樣的函式：

```c
#include <sys/types.h>
#include <sys/socket.h>

int sendall(int s, char *buf, int *len)
{
    int total = 0;        // 我們已經送出多少位元組
    int bytesleft = *len; // 我們還剩下多少要送出
    int n;

    while(total < *len) {
        n = send(s, buf+total, bytesleft, 0);
        if (n == -1) { break; }
        total += n;
        bytesleft -= n;
    }

    *len = total; // 在這裡傳回實際送出的數量

    return n==-1?-1:0; // 失敗傳回 -1，成功傳回 0
}
```

在這個例子裡，`s` 是你想要傳送資料的 socket，`buf` 是儲存資料的緩衝區，而 `len` 是一個指標，指向一個 `int` 型別的變數，記錄了緩衝區中的 byte 數目。

函式在錯誤時傳回 `-1`（而 `errno` 仍然是呼叫 `send()` 時所設定的值）。還有，實際送出的 byte 數目會透過 `len` 傳回，除非有錯誤發生，不然這會跟你所要求要傳送的數目相同。`sendall()` 會氣喘吁吁地盡力將資料送出，不過如果有錯誤發生，它就會立刻返回。

為了完整性，這邊有一個呼叫函式的範例：

```c
char buf[10] = "Beej!";
int len;

len = strlen(buf);
if (sendall(s, buf, &len) == -1) {
    perror("sendall");
    printf("We only sent %d bytes because of the error!\n", len);
}
```

當封包的一部分抵達接收端（receiver end）時會發生什麼事情呢？如果封包的長度是會變動的（variable），接收端要如何知道一個封包何時結束、下一個封包何時開始呢？沒錯，真實世界的情況真的很麻煩。

你或許必須進行*封裝*（encapsulate）（還記得最前面的[資料封裝（data encapsulation）](../02-what-is-socket/2-2-base-and-network-theory.md)那節嗎？）。繼續讀下去就有細節！
