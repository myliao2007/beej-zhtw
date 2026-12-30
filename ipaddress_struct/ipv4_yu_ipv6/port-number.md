# 3.1.2. Port Number（連接埠號碼）

如果你還記得我之前跟你說過的[分層網路模型（Layered Network Model）](../../02-what-is-socket/2-2-base-and-network-theory.md)，它將網際網路層（IP）與主機到主機間的傳輸層（TCP 與 UDP）分開。

請先把那部分弄懂，再往下讀。

結果是，除了 IP address（由 IP 層使用）之外，還有另一個位址，TCP（stream socket）會用到，剛好 UDP（datagram socket）也會用到，就是 *port number*。這是一個 16-bit 的數字，就像是連線的本地端位址一樣。

將 IP address 想成飯店的地址，而 port number 就是飯店的房間號碼。這個比喻還不錯；或許以後我會想出一個跟汽車工業有關的比喻。

假設你想要有一台電腦能同時處理收到的電子郵件*與*網頁服務－在一台只有一個 IP address 的電腦上，你要如何分辨這兩者呢？

好，Internet 上不同的服務都有已知的（well-known）port numbers。你可以在 [Big IANA Port 清單](https://www.iana.org/assignments/port-numbers) 中找到全部的 port，如果你用的是 Unix 系統，也可以參考檔案 `/etc/services`。HTTP（網站）是 port 80、telnet 是 port 23、SMTP 是 port 25，而 [DOOM](https://en.wikipedia.org/wiki/Doom_%281993_video_game%29) 這款遊戲使用 port 666，諸如此類。Port 1024 以下通常被視為是特殊的，而且一般需要作業系統的特殊權限才能使用。

嗯，port number 大概就是這樣！
