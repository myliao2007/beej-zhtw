# 5.1. getaddrinfo()－準備開始！

這是個有很多選項的工作馬（workhorse）函式，但是用起來其實相當簡單。它會幫你設定好之後需要的 `struct`。

談點歷史：以前你會用一個名為 `gethostbyname()` 的函式來做 DNS 查詢，接著手動將查到的資訊填入 `struct sockaddr_in`，再用在你的呼叫中。

感謝老天，現在已經不用了。（如果你想要設計能通用於 IPv4 與 IPv6 的程式，也不該這樣做！）在現代，你有 `getaddrinfo()` 函式，可以幫你做許多事情，包含 DNS 與 service name 查詢，並填好你所需的 `struct`。

讓我們來看看！

```c
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>

int getaddrinfo(const char *node,   // 例如 "www.example.com" 或 IP
                const char *service,  // 例如 "http" 或 port number
                const struct addrinfo *hints,
                struct addrinfo **res);
```

你給這個函式三個輸入參數，它會給你一個指向鏈結串列的指標 `res`，裡面就是查詢結果。

`node` 參數是要連線的主機名稱，或者一個 IP address（位址）。

下一個參數是 `service`，這可以是 port number，像是「80」，或者特定服務的名稱（可以在 [IANA Port List](https://www.iana.org/assignments/port-numbers) 或你 UNIX 系統上的 `/etc/services` 檔案中找到），像是「http」或「ftp」或「telnet」或「smtp」諸如此類的。

最後，`hints` 參數指向一個你已經填好相關資訊的 `struct addrinfo`。

這裡是一個呼叫範例，如果你是一部 server（伺服器），想要在你主機上的 IP address 及 port 3490 執行 listen。要注意的是，這邊實際上沒有做任何的 listen 或網路設定；它只是設定好我們之後要用的資料結構而已。

```c
int status;
struct addrinfo hints;
struct addrinfo *servinfo;  // 將指向結果

memset(&hints, 0, sizeof hints); // 確保結構是空的
hints.ai_family = AF_UNSPEC;     // 不管是 IPv4 還是 IPv6
hints.ai_socktype = SOCK_STREAM; // TCP stream socket
hints.ai_flags = AI_PASSIVE;     // 幫我填好我的 IP

if ((status = getaddrinfo(NULL, "3490", &hints, &servinfo)) != 0) {
    fprintf(stderr, "gai error: %s\n", gai_strerror(status));
    exit(1);
}

// servinfo 現在指向一個鏈結串列，
// 裡面有一個或多個 struct addrinfo

// …… 做完所有的事，直到不再需要 servinfo ……

freeaddrinfo(servinfo); // 釋放這個鏈結串列
```

注意一下，我將 `ai_family` 設定為 `AF_UNSPEC`，這樣代表我不用管我們用的是 IPv4 或 IPv6 address。如果你想要指定的話，你可以將它設定為 `AF_INET` 或 `AF_INET6`。

還有，你會在這裡看到 `AI_PASSIVE` 旗標；這個會告訴 `getaddrinfo()` 要將我本機的位址（address of local host）指定給 socket structure。這樣很棒，因為你就不用把位址寫死了。（或者你可以將特定的位址放在 `getaddrinfo()` 的第一個參數中，也就是我現在寫 `NULL` 的地方。）

然後我們執行呼叫，若有錯誤發生時（`getaddrinfo()` 會傳回非零的值），如你所見，我們可以使用 `gai_strerror()` 函式將錯誤印出來。若每件事情都正常運作，那麼 `servinfo` 就會指向一個 `struct addrinfo` 的鏈結串列，串列中的每個成員都會包含一個我們之後會用到的某種 `struct sockaddr`！真棒！

最後，當我們終於使用 `getaddrinfo()` 配置的鏈結串列完成工作後，我們可以（也應該）呼叫 `freeaddrinfo()` 將鏈結串列全部釋放。

這邊有一個呼叫範例，如果你是一個想要連線到特定 server 的 client（客戶端），比如：「`www.example.net`」的 port 3490。再次強調，這裡並沒有真的進行連線，它只是設定好我們之後要用的資料結構。

```c
int status;
struct addrinfo hints;
struct addrinfo *servinfo;  // 將指向結果

memset(&hints, 0, sizeof hints); // 確保結構是空的
hints.ai_family = AF_UNSPEC;     // 不管是 IPv4 還是 IPv6
hints.ai_socktype = SOCK_STREAM; // TCP stream socket

// 準備連線
status = getaddrinfo("www.example.net", "3490", &hints, &servinfo);

// servinfo 現在指向一個鏈結串列，
// 裡面有一個或多個 struct addrinfo

// 等等。
```

我一直說 `servinfo` 是一個鏈結串列，它有各種的位址資訊。讓我們寫一個能快速 demo 的程式，來呈現這個資訊。[這個小程式](https://beej.us/guide/bgnet/source/examples/showip.c)會印出你在命令列中所指定的主機之 IP address：

```c
/*
** showip.c
**
** 顯示命令列所指定主機的 IP 位址
*/

#include <stdio.h>
#include <string.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>
#include <arpa/inet.h>
#include <netinet/in.h>

int main(int argc, char *argv[])
{
    struct addrinfo hints, *res, *p;
    int status;
    char ipstr[INET6_ADDRSTRLEN];

    if (argc != 2) {
        fprintf(stderr,"usage: showip hostname\n");
        return 1;
    }

    memset(&hints, 0, sizeof hints);
    hints.ai_family = AF_UNSPEC;  // IPv4 或 IPv6 都可以
    hints.ai_socktype = SOCK_STREAM;

    if ((status = getaddrinfo(argv[1], NULL, &hints, &res)) != 0) {
        fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(status));
        return 2;
    }

    printf("IP addresses for %s:\n\n", argv[1]);

    for(p = res;p != NULL; p = p->ai_next) {
        void *addr;
        char *ipver;
        struct sockaddr_in *ipv4;
        struct sockaddr_in6 *ipv6;

        // 取得指向位址本身的指標，
        // IPv4 與 IPv6 的欄位不同：
        if (p->ai_family == AF_INET) { // IPv4
            ipv4 = (struct sockaddr_in *)p->ai_addr;
            addr = &(ipv4->sin_addr);
            ipver = "IPv4";
        } else { // IPv6
            ipv6 = (struct sockaddr_in6 *)p->ai_addr;
            addr = &(ipv6->sin6_addr);
            ipver = "IPv6";
        }

        // 將 IP 轉換為字串並印出來：
        inet_ntop(p->ai_family, addr, ipstr, sizeof ipstr);
        printf("  %s: %s\n", ipver, ipstr);
    }

    freeaddrinfo(res); // 釋放鏈結串列

    return 0;
}
```

如你所見，程式碼使用你在命令列輸入的參數呼叫 `getaddrinfo()`，它會填好 `res` 所指的鏈結串列，接著我們就能走訪這個串列，並印出東西或做任何想做的事。

（那裡有一段有點醜，因為我們必須依照 IP 的版本，深入不同類型的 `struct sockaddr`。真是抱歉！我不確定有沒有更好的方法。）

執行範例來了！大家最喜歡看執行畫面：

```
$ showip www.example.net
IP addresses for www.example.net:

  IPv4: 192.0.2.88

$ showip ipv6.example.com
IP addresses for ipv6.example.com:

  IPv4: 192.0.2.101
  IPv6: 2001:db8:8c00:22::171
```

現在一切都在我們的掌控之下，我們會將 `getaddrinfo()` 傳回的結果送給其它的 socket 函式，而且終於可以建立我們的網路連線了！

讓我們繼續看下去！
