# 7.7. 廣播封包：Hello World！

到了這裡，本文已經談了如何將資料從一台主機傳送到另一台主機。但是，我堅持，只要有適當的權限，你就可以*同時*將資料送給多個主機！

用 UDP（只能用 UDP，TCP 不行）與標準 IPv4，可以透過一種叫作*廣播*（broadcasting）的機制達成。IPv6 不支援廣播，所以你必須要採用通常比較優秀的技術－*群播*（multicasting），很遺憾地，我現在不會討論這個，不過別再幻想美好的未來了，我們現在還停留在 32-bit 的世界呢！

可是，請等一下！你不能就這樣跑去隨隨便便地開始廣播。

你必須在將廣播封包送到網路之前，先設定 `SO_BROADCAST` socket 選項。這就像蓋在飛彈發射開關上的那種小塑膠蓋！你手上掌握的力量就是這麼大！

不過認真說來，使用廣播封包是很危險的，因為每個收到廣播封包的系統都要剝開一層層的資料封裝，直到系統知道這筆資料是要送給哪個 port 為止。然後系統會把這筆資料交出去或者丟掉它。無論是哪一種情況，對每部收到廣播封包的機器而言這很費工，而且因為區域網路（local network）上的每台機器都會收到，這樣可能會讓很多電腦做不少多餘的工作。當 Doom 這款遊戲剛出現時，就有人抱怨它的網路程式碼有這個問題。

現在，剝貓皮的方法不只一種……等一下，真的有不只一種剝貓皮的方法嗎？那是什麼說法啊？呃，同樣地，送廣播封包的方法也不只一種。所以重點就是：你該如何指定廣播訊息的目的位址呢？

譯註：「There is more than one way to skin a cat」是英文諺語，意思是「達成目的的方法不只一種」。原著在這裡加了一個註腳：「鄭重聲明，我很愛貓。牠們最棒了。這些年來我有過許多心愛的貓咪夥伴。雖然我知道有些人反對這個病態的比喻，而且它的由來已經不可考，不過我認為這一段還是用它最合適。」

有兩種常見的方法：

1. 將資料送給特定子網路（subnet）的廣播位址，就是將 subnet's network number（子網路網段編號）的 host（主機）那部分全部填 1。舉例來說，我家裡的網路是 `192.168.1.0`，而我的 netmask（網路遮罩）是 `255.255.255.0`，所以位址的最後一個 byte 就是我的 host number（因為依據 netmask，前三個 bytes 是 network number）。所以我的廣播位址就是 `192.168.1.255`。在 Unix 底下，`ifconfig` 指令會給你全部這些資料。（如果你有興趣，取得你廣播位址的位元運算邏輯是 `network_number` OR (NOT `netmask`)。）除了你的區域網路，你也可以將這類型的廣播封包送到遠端網路（remote network），不過風險是封包可能會被目的端的 router（路由器）丟棄。（如果他們沒有將封包丟棄，那麼隨便一個藍色小精靈（smurf）就可以開始用廣播流量灌爆他們的區域網路了。）
2. 將資料送給「global（全域的）」廣播位址，也就是 `255.255.255.255`，又稱為 `INADDR_BROADCAST`。很多機器會自動將它與你的 network number 進行 AND 位元運算，以轉換為網路廣播位址，但是有些機器不會這樣做，情況不一。夠諷刺的是，routers 不會將這類的廣播封包轉送（forward）出你的區域網路。

譯註：這裡的 smurf 是指 smurf attack，一種利用廣播位址放大流量的阻斷服務攻擊。

所以如果你想要將資料送到廣播位址，但是沒有設定 `SO_BROADCAST` socket 選項時會怎樣呢？好，我們把之前的 [`talker` 與 `listener`](../client-server_basic/datagram_sockets.md) 再拿出來執行，然後看看會發生什麼事情。

```
$ talker 192.168.1.2 foo
sent 3 bytes to 192.168.1.2
$ talker 192.168.1.255 foo
sendto: Permission denied
$ talker 255.255.255.255 foo
sendto: Permission denied
```

是的，它很不開心……因為我們沒有設定 `SO_BROADCAST` socket 選項。設定它，然後現在你就可以用 `sendto()` 將資料送到你想送的地方了！

事實上，這就是能廣播與不能廣播的 UDP 應用程式之間*唯一的差別*。所以我們拿舊的 `talker` 應用程式，加入一段設定 `SO_BROADCAST` socket 選項的程式碼。我們將這個程式稱為 [`broadcaster.c`](https://beej.us/guide/bgnet/source/examples/broadcaster.c)：

```c
/*
** broadcaster.c -- 類似 talker.c 的 datagram「client」，
**                  差別在於這個可以廣播
*/

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <errno.h>
#include <string.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <netdb.h>

#define SERVERPORT 4950    // 使用者將連線的 port

int main(int argc, char *argv[])
{
    int sockfd;
    struct sockaddr_in their_addr; // 連線方的位址資訊
    struct hostent *he;
    int numbytes;
    int broadcast = 1;
    //char broadcast = '1'; // 如果上面那行不能用，改用這行

    if (argc != 3) {
        fprintf(stderr,"usage: broadcaster hostname message\n");
        exit(1);
    }

    if ((he=gethostbyname(argv[1])) == NULL) {  // 取得主機資訊
        perror("gethostbyname");
        exit(1);
    }

    if ((sockfd = socket(PF_INET, SOCK_DGRAM, 0)) == -1) {
        perror("socket");
        exit(1);
    }

    // 就是這個呼叫讓我們可以送出廣播封包：
    if (setsockopt(sockfd, SOL_SOCKET, SO_BROADCAST, &broadcast,
        sizeof broadcast) == -1) {
        perror("setsockopt (SO_BROADCAST)");
        exit(1);
    }

    their_addr.sin_family = AF_INET;     // Host Byte Order
    their_addr.sin_port = htons(SERVERPORT); // Network Byte Order
    their_addr.sin_addr = *((struct in_addr *)he->h_addr);
    memset(their_addr.sin_zero, '\0', sizeof their_addr.sin_zero);

    numbytes = sendto(sockfd, argv[2], strlen(argv[2]), 0,
             (struct sockaddr *)&their_addr, sizeof their_addr);

    if (numbytes == -1) {
        perror("sendto");
        exit(1);
    }

    printf("sent %d bytes to %s\n", numbytes,
        inet_ntoa(their_addr.sin_addr));

    close(sockfd);

    return 0;
}
```

這個跟「一般的」UDP client/server 有什麼不同呢？

沒有！（除了 client 可以送出廣播封包）

所以，就在其中一個視窗執行舊的 UDP [`listener`](../client-server_basic/datagram_sockets.md) 程式，然後在另一個視窗執行 `broadcaster`，上面那些失敗的傳送，你現在應該都可以成功了。

```
$ broadcaster 192.168.1.2 foo
sent 3 bytes to 192.168.1.2
$ broadcaster 192.168.1.255 foo
sent 3 bytes to 192.168.1.255
$ broadcaster 255.255.255.255 foo
sent 3 bytes to 255.255.255.255
```

而你應該會看到 `listener` 回應說它已經收到封包。（如果 `listener` 沒有回應，可能是因為它綁到 IPv6 位址了，試著將 `listener.c` 中的 `AF_INET6` 改成 `AF_INET`，強制使用 IPv4。）

好，真令人興奮，不過，現在請在你旁邊、同一個網路上的另一台電腦執行 `listener`，所以你會有兩個複本正在執行，每個機器上各有一個，然後再次用你的廣播位址來執行 `broadcaster`……嘿！你只有呼叫一次 `sendto()`，但是兩個 listeners 都收到了你的封包。酷喔！

如果 `listener` 收到你直接送給它的資料，但沒有收到送到廣播位址的資料，可能是因為你本機（local machine）上有防火牆（firewall）封鎖了這些封包。（是的，Pat 與 Bapper，謝謝你們比我先發現，這就是我的範例程式無法運作的原因。我跟你們說過我會在文件中提到你們，就是這裡了。*嘿嘿*。）

再次提醒，使用廣播封包一定要小心，因為 LAN 上面的每台電腦都會被迫處理這類封包，無論它們有沒有用 `recvfrom()` 接收，這類封包會造成整個電腦網路相當大的負擔，所以一定要謹慎、適當地使用廣播。
