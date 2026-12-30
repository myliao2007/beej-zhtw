# 5.7. send() 與 recv()－寶貝，我們來聊天！

這兩個函式是用來透過 stream socket 或 connected datagram socket 進行通信的。若你想要使用一般的 unconnected datagram socket，你會需要參考底下的 [`sendto()` 與 `recvfrom()`](5sendto.md) 章節。

> 這裡有件事對你來說可能是（也可能不是）新東西：這兩個都是 *blocking*（阻塞）的呼叫。也就是說，`recv()` 會*阻塞*，直到有資料可以接收為止。「可是，『阻塞』到底是什麼意思啊？！」意思是你的程式會停在那個 system call 上，直到有人傳東西給你為止。（在作業系統的技術行話中，那句話裡的「停」其實叫做 *sleep*（睡眠），所以我可能會交替使用這兩個詞。）如果你要傳送的東西因為某種原因塞住了，`send()` 也會阻塞，不過比較少見。我們[之後會再回來談這個概念](../advanced_tech/blocking.md)，並討論需要時要如何避免。

`send()` call：

```c
int send(int sockfd, const void *msg, int len, int flags);
```

`sockfd` 是你想要送資料過去的 socket descriptor（無論它是不是 `socket()` 傳回的，或是你用 `accept()` 取得的）。`msg` 是一個指向你想要傳送之資料的指標，而 `len` 是以 byte 為單位的資料長度。將 `flags` 設定為 `0` 就好。（更多相關的旗標資訊請見 `send()` 的 man 使用手冊。）

一些範例程式如下：

```c
char *msg = "Beej was here!";
int len, bytes_sent;
.
.
.
len = strlen(msg);
bytes_sent = send(sockfd, msg, len, 0);
.
.
.
```

`send()` 會傳回實際有送出的 byte 數目－*這可能會少於你所要傳送的數目*！有時候你告訴 `send()` 要送整筆的資料，而它就是無法處理這麼多資料。它只會盡量將資料送出，並相信你之後會再送出剩下的部分。

要記住，如果 `send()` 傳回的值與 `len` 的值不符合的話，你就需要再送出字串剩下的部分。好消息是：如果封包很小（比 1K 還要小這類的），它*大概*會一次就送出全部的東西。

一樣，錯誤時會傳回 `-1`，並將 `errno` 設定為錯誤碼（error number）。

`recv()` 呼叫在許多地方都是類似的：

```c
int recv(int sockfd, void *buf, int len, int flags);
```

`sockfd` 是要讀取的 socket descriptor，`buf` 是要記錄讀到資訊的緩衝區（buffer），`len` 是緩衝區的最大長度，而 `flags` 一樣可以設定為 `0`。（關於旗標資訊的細節請參考 `recv()` 的 man 使用手冊。）

`recv()` 傳回實際讀到並寫入到緩衝區的 byte 數，而錯誤時傳回 `-1`（並設定相對的 `errno`）。

等等！`recv()` 可能會傳回 `0`，這只能表示一件事情：遠端那邊已經關閉了你的連線！`recv()` 傳回 `0` 就是要讓你知道這件事情。

這樣很簡單，不是嗎？你現在可以在 stream sockets 上來回傳送資料了！嘻嘻！你是 UNIX 網路程式設計師了。
