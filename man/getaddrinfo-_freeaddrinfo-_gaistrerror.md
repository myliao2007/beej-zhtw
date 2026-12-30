# 9.5. getaddrinfo(), freeaddrinfo(), gai\_strerror()

取得主機名稱及／或服務的資訊，並將結果載入 `struct sockaddr`。

## 函式原型

```c
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>

int getaddrinfo(const char *nodename, const char *servname,
                const struct addrinfo *hints,
                struct addrinfo **res);

void freeaddrinfo(struct addrinfo *ai);

const char *gai_strerror(int ecode);

struct addrinfo {
  int     ai_flags;          // AI_PASSIVE、AI_CANONNAME……
  int     ai_family;         // AF_xxx
  int     ai_socktype;       // SOCK_xxx
  int     ai_protocol;       // 0（自動）或 IPPROTO_TCP、IPPROTO_UDP

  socklen_t  ai_addrlen;     // ai_addr 的長度
  char   *ai_canonname;      // nodename 的正式（canonical）名稱
  struct sockaddr  *ai_addr; // 二進位位址
  struct addrinfo  *ai_next; // 鏈結串列中的下一個結構
};
```

## 說明

`getaddrinfo()` 是很優秀的函式，可以傳回特定主機名稱的資訊（比如它的 IP address），並為你載入 `struct sockaddr`，幫你處理一些瑣碎的細節（像是 IPv4 或 IPv6）。它取代了舊有的 `gethostbyname()` 及 `getservbyname()` 函式。下列的說明包含許多資訊，可能看起來有點嚇人，但實際上用起來相當簡單。先看看範例是值得的。

你感興趣的 host name 要放在 `nodename` 參數中，address 可以是個 host name，像「`www.example.com`」，或者是 IPv4 或 IPv6 位址（以字串傳遞）。如果你使用 `AI_PASSIVE` 旗標，那這個參數也可以是 `NULL`（參考下面）。

`servname` 參數基本上就是 port number，它可以是個 port number（以字串傳遞，如「80」），或者是個 service name，像是「http」、「tftp」、「smtp」或「pop」等。眾所皆知的 service name 可以在 [IANA Port List](https://www.iana.org/assignments/port-numbers) 或你的 `/etc/services` 檔案中找到。

最後的輸入參數是 `hints`，這就是你要定義 `getaddrinfo()` 函式要做什麼事的地方。使用以前先用 `memset()` 將整個資料結構清為零。我們來看一下在用它之前需要設定的欄位。

`ai_flags` 可以設定成各種東西，但是這邊有幾個重要的。（可以用 `|` 運算子進行 OR 位元運算，以指定多個旗標。）完整的旗標清單請參考你的 man 使用手冊。

`AI_CANONNAME` 會讓結果的 `ai_canonname` 填上主機的 canonical（真正的）name。`AI_PASSIVE` 會讓結果的 IP address 填上 `INADDR_ANY`（IPv4）或 `in6addr_any`（IPv6）；這讓之後在呼叫 `bind()` 時，可以自動用目前主機的 address 來填上 `struct sockaddr` 的 IP address。這在設定 server 且你不想要寫死 address 時非常好用。

如果你使用 `AI_PASSIVE` 旗標，那麼你可以在 `nodename` 中傳遞 `NULL`（因為 `bind()` 在之後會幫你填上）。

繼續談輸入的參數，你應該會想要將 `ai_family` 設定為 `AF_UNSPEC`，這樣可以讓 `getaddrinfo()` 知道 IPv4 與 IPv6 addresses 都需要查詢。你也能用 `AF_INET` 或 `AF_INET6` 限定自己只使用其中一種。

再來，`socktype` 欄位應該要設定為 `SOCK_STREAM` 或 `SOCK_DGRAM`，取決於你需要哪種類型的 socket。

最後，只要將 `ai_protocol` 保留為 `0`，就會自動選擇你的 protocol type。

在你將全部的東西都填好之後，你*終於*可以呼叫 `getaddrinfo()` 了！

當然，這個地方開始有趣了。`res` 現在會指向一個由 `struct addrinfo` 組成的鏈結串列，而你可以走訪這個串列，取得符合你在 `hints` 中所指定條件的全部 addresses。

現在，可能會取得一些因為某些理由無法正常運作的 addresses，所以 Linux man 使用手冊的做法是用迴圈走訪串列，逐一呼叫 `socket()` 與 `connect()`（如果你用 `AI_PASSIVE` 旗標設定 server，則是 `bind()`），直到成功為止。

最後，當你處理完鏈結串列之後，你需要呼叫 `freeaddrinfo()` 來釋放記憶體（否則會發生 memory leak，這會讓某些人不高興）。

## 傳回值

成功時傳回零，或錯誤時傳回非零值。若傳回非零值，你可以使用 `gai_strerror()` 函式，取得這個傳回值所代表的錯誤碼的文字版訊息。

## 範例

```c
// client 連線到 server 的程式碼
// 也就是連線到 www.example.com port 80（http）的 stream socket
// IPv4 或 IPv6 都可以

int sockfd;
struct addrinfo hints, *servinfo, *p;
int rv;

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC; // 用 AF_INET6 可以強制使用 IPv6
hints.ai_socktype = SOCK_STREAM;

rv = getaddrinfo("www.example.com", "http", &hints, &servinfo);
if (rv != 0) {
    fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(rv));
    exit(1);
}

// 用迴圈走訪全部的結果，並連線到第一個能用的
for(p = servinfo; p != NULL; p = p->ai_next) {
    if ((sockfd = socket(p->ai_family, p->ai_socktype,
            p->ai_protocol)) == -1) {
        perror("socket");
        continue;
    }

    if (connect(sockfd, p->ai_addr, p->ai_addrlen) == -1) {
        perror("connect");
        close(sockfd);
        continue;
    }

    break; // 如果執行到這裡，就表示已經連線成功
}

if (p == NULL) {
    // 走訪完整個鏈結串列都沒有連線成功
    fprintf(stderr, "failed to connect\n");
    exit(2);
}

freeaddrinfo(servinfo); // 這個 structure 已經用完了
```

```c
// server 等待連線的程式碼
// 也就是在本主機 IP、port 3490 上的 stream socket
// IPv4 或 IPv6 都可以。

int sockfd;
struct addrinfo hints, *servinfo, *p;
int rv;

memset(&hints, 0, sizeof hints);
hints.ai_family = AF_UNSPEC; // 用 AF_INET6 可以強制使用 IPv6
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_PASSIVE; // 使用我的 IP 位址

if ((rv = getaddrinfo(NULL, "3490", &hints, &servinfo)) != 0) {
    fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(rv));
    exit(1);
}

// 用迴圈走訪全部的結果，並綁定（bind）到第一個能用的
for(p = servinfo; p != NULL; p = p->ai_next) {
    if ((sockfd = socket(p->ai_family, p->ai_socktype,
            p->ai_protocol)) == -1) {
        perror("socket");
        continue;
    }

    if (bind(sockfd, p->ai_addr, p->ai_addrlen) == -1) {
        close(sockfd);
        perror("bind");
        continue;
    }

    break; // 如果執行到這裡，就表示已經連線成功
}

if (p == NULL) {
    // 走訪完整個鏈結串列都沒有綁定成功
    fprintf(stderr, "failed to bind socket\n");
    exit(2);
}

freeaddrinfo(servinfo); // 這個 structure 已經用完了
```

## 參考

[`gethostbyname()`](gethostbyname-_gethostbyaddr.md)、[`getnameinfo()`](getnameinfo.md)
