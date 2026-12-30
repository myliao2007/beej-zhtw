# 7.3. select()－同步 I/O 多工，老派作法

這個函式有點特別，不過它很好用。看看下面這個情況：如果你是一個 server，而你想要 listen 進來的連線，同時也要不斷從已建立的連線讀取資料。

你說：沒問題，只要用 `accept()` 及幾個 `recv()` 就好了。

慢點，老兄！如果你在 `accept()` call 時發生了 blocking 該怎麼辦呢？你要如何同時進行 `recv()` 呢？

「那就使用 non-blocking socket！」

不行！你不會想成為浪費 CPU 資源的罪人吧。

嗯，那有什麼好方法嗎？

`select()` 授予你同時監視多個 sockets 的權力，它會告訴你哪些 sockets 已經有資料可以讀取、哪些 sockets 已經可以寫入，如果你真的想知道，還可以告訴你哪些 sockets 觸發了例外。

> *警告：`select()` 雖然有非常好的可移植性，不過當連線數量非常龐大時，它會慢得可怕。在這種情況下，使用像 [libevent](https://libevent.org/) 這樣的 event library（事件函式庫）會有比較好的效能，它會試著使用你系統上可用的最快方法。*

好了，不囉唆，下面我提供了 `select()` 的原型：

```c
#include <sys/time.h>
#include <sys/types.h>
#include <unistd.h>

int select(int numfds, fd_set *readfds, fd_set *writefds,
           fd_set *exceptfds, struct timeval *timeout);
```

這個函式以 `readfds`、`writefds` 及 `exceptfds` 分別表示要監視的那一組 file descriptor set（檔案描述符集合）。

如果你想要知道你是否能讀取 standard input（標準輸入）及某個 `sockfd` socket descriptor，只要將 file descriptor `0` 與 `sockfd` 新增到 `readfds` set 中。`numfds` 參數應該要設定為 file descriptor 的最高值加 1。在這個例子中，應該要將 `numfds` 設定為 `sockfd+1`，因為它必定大於 standard input（`0`）。

當 `select()` 返回時，`readfds` 會被修改，用來反映你所選取的 file descriptors 中，哪些已經可以讀取，你可以用下列的 `FD_ISSET()` macro（巨集）來檢查它們。

在繼續談下去以前，我想要說說該如何控制這些 sets。

每個 sets 的型別都是 `fd_set`，下列是用來控制這個型別的 macro：

| 函式                             | 說明                                    |
| -------------------------------- | --------------------------------------- |
| `FD_SET(int fd, fd_set *set);`   | 將 `fd` 新增到 `set`。                  |
| `FD_CLR(int fd, fd_set *set);`   | 從 `set` 移除 `fd`。                    |
| `FD_ISSET(int fd, fd_set *set);` | 若 `fd` 在 `set` 中，傳回 true。        |
| `FD_ZERO(fd_set *set);`          | 將 `set` 整個清為零。                   |

最後，這個令人困惑的 `struct timeval` 是什麼東西呢？

好，有時你不想要一直花時間在等人家送資料給你，或許即使什麼事都沒有發生，你還是想要每 96 秒印出「還在執行……」到終端機（terminal）。這個 time structure 讓你可以設定 timeout 的週期。

如果時間超過了，而 `select()` 還沒有找到任何就緒的 file descriptor 時，它就會返回，讓你可以繼續做其它事情。

`struct timeval` 的欄位如下：

```c
struct timeval {
    int tv_sec;     // 秒
    int tv_usec;    // 微秒
};
```

只要將 `tv_sec` 設定為要等待的秒數，並將 `tv_usec` 設定為要等待的微秒數。是的，就是微秒，不是毫秒。一毫秒有 1,000 微秒，而一秒有 1,000 毫秒。所以，一秒就有 1,000,000 微秒。

為什麼要用「usec（微秒）」呢？

「u」看起來很像我們用來表示「micro（微）」的希臘字母 μ（Mu）。還有，當函式返回時，*可能*會更新 `timeout`，用以表示還剩下多少時間。這個行為取決於你所使用的 Unix 而定。

譯註：因為有些系統平台的 `select()` 會修改 `timeout` 的值，而有些系統不會，所以如果要重複呼叫 `select()` 的話，每次呼叫之前都應該要重新指定 `timeout` 的值，以確保程式在各平台都有符合預期的行為。

哇！我們有微秒精度的計時器了！

是的，不過別依賴它。無論你將 `struct timeval` 設定得多小，你可能還要等待一小段的 standard Unix timeslice（標準 Unix 時間片段）。

另一件有趣的事：如果你將 `struct timeval` 的欄位設定為 `0`，`select()` 會馬上 timeout，等於輪詢過 sets 中的每個 file descriptors 一次。如果你將 `timeout` 參數設定為 NULL，它就永遠不會 timeout，會一直等待到第一個 file descriptor 就緒（ready）為止。最後，如果你不在乎某個 set，就在呼叫 `select()` 時將它設定為 NULL。

[下列的程式碼片段](https://beej.us/guide/bgnet/source/examples/select.c)會等待 2.5 秒，等候 standard input（標準輸入）出現輸入的東西：

```c
/*
** select.c -- select() 範例
*/

#include <stdio.h>
#include <sys/time.h>
#include <sys/types.h>
#include <unistd.h>

#define STDIN 0  // 標準輸入的 file descriptor

int main(void)
{
    struct timeval tv;
    fd_set readfds;

    tv.tv_sec = 2;
    tv.tv_usec = 500000;

    FD_ZERO(&readfds);
    FD_SET(STDIN, &readfds);

    // 不用管 writefds 與 exceptfds：
    select(STDIN+1, &readfds, NULL, NULL, &tv);

    if (FD_ISSET(STDIN, &readfds))
        printf("A key was pressed!\n");
    else
        printf("Timed out.\n");

    return 0;
}
```

如果你用的是 line buffered（以行為單位緩衝）的終端機，你按的鍵應該要是 RETURN（Enter），否則程式還是會 timeout。

你現在可能在想，這個方法用在需要等待資料的 datagram socket 上很棒，而且你是對的：它*可能*是不錯的方法。

有些 Unix 系統可以用這種方式來使用 `select()`，而有些不行。如果你想要這樣用，你應該要看看你系統上的 man 使用手冊怎麼說。

有些系統會更新 `struct timeval` 的時間，用來反映 `select()` 原本還剩下多少時間 timeout；不過有些卻不會。如果你想要程式是可移植的，那就不要倚賴這個特性。（如果你需要追蹤經過的時間，可以使用 `gettimeofday()`，我知道這很令人失望，不過事實就是這樣。）

如果在 read set 中的 socket 關閉連線，會怎樣嗎？

好的，這個例子的 `select()` 返回時，會將這個 socket descriptor 標示為「ready to read（可以讀取）」。而當你真的用 `recv()` 去讀取這個 socket 時，`recv()` 則會傳回 `0` 給你。這樣你就能知道是 client 關閉連線了。

再說一個 `select()` 有趣的地方：如果你正在 `listen()` 一個 socket，你可以將這個 socket 的 file descriptor 放在 `readfds` set 中，用來檢查是不是有新的連線。

朋友啊，這就是萬能 `select()` 函式的速成說明。

不過，應觀眾要求，這裡提供個有深度的範例，毫無疑問地，以前的簡單範例和這個範例的難易度會有顯著差距。不過你可以先看看，然後讀後面的解釋。

[這個程式](https://beej.us/guide/bgnet/source/examples/selectserver.c)的行為是簡單的多使用者聊天室 server，在一個視窗中執行 server，然後在其它多個視窗使用 `telnet` 連線到 server（「`telnet hostname 9034`」）。當你在其中一個 `telnet` session 中輸入某些文字時，這些文字應該會在其它每個視窗上出現。

{% code lineNumbers="true" %}
```c
/*
** selectserver.c -- 簡陋的多人聊天 server
*/

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <netdb.h>

#define PORT "9034"   // 我們監聽的 port

/*
 * 將 socket 位址轉換為 IP 位址字串。
 * addr: struct sockaddr_in 或 struct sockaddr_in6
 */
const char *inet_ntop2(void *addr, char *buf, size_t size)
{
    struct sockaddr_storage *sas = addr;
    struct sockaddr_in *sa4;
    struct sockaddr_in6 *sa6;
    void *src;

    switch (sas->ss_family) {
        case AF_INET:
            sa4 = addr;
            src = &(sa4->sin_addr);
            break;
        case AF_INET6:
            sa6 = addr;
            src = &(sa6->sin6_addr);
            break;
        default:
            return NULL;
    }

    return inet_ntop(sas->ss_family, src, buf, size);
}

/*
 * 傳回一個監聽用的 socket
 */
int get_listener_socket(void)
{
    struct addrinfo hints, *ai, *p;
    int yes=1;    // 供下面的 setsockopt() SO_REUSEADDR 使用
    int rv;
    int listener;

    // 取得一個 socket 並綁定它
    memset(&hints, 0, sizeof hints);
    hints.ai_family = AF_UNSPEC;
    hints.ai_socktype = SOCK_STREAM;
    hints.ai_flags = AI_PASSIVE;
    if ((rv = getaddrinfo(NULL, PORT, &hints, &ai)) != 0) {
        fprintf(stderr, "selectserver: %s\n", gai_strerror(rv));
        exit(1);
    }

    for(p = ai; p != NULL; p = p->ai_next) {
        listener = socket(p->ai_family, p->ai_socktype,
                p->ai_protocol);
        if (listener < 0) {
            continue;
        }

        // 避開煩人的「address already in use」錯誤訊息
        setsockopt(listener, SOL_SOCKET, SO_REUSEADDR, &yes,
                sizeof(int));

        if (bind(listener, p->ai_addr, p->ai_addrlen) < 0) {
            close(listener);
            continue;
        }

        break;
    }

    // 如果執行到這裡，表示我們沒有綁定成功
    if (p == NULL) {
        fprintf(stderr, "selectserver: failed to bind\n");
        exit(2);
    }

    freeaddrinfo(ai); // 不再需要這個了

    // 開始監聽
    if (listen(listener, 10) == -1) {
        perror("listen");
        exit(3);
    }

    return listener;
}

/*
 * 將新進來的連線加入適當的集合
 */
void handle_new_connection(int listener, fd_set *master, int *fdmax)
{
    socklen_t addrlen;
    int newfd;        // 新 accept() 的 socket descriptor
    struct sockaddr_storage remoteaddr; // client 位址
    char remoteIP[INET6_ADDRSTRLEN];

    addrlen = sizeof remoteaddr;
    newfd = accept(listener,
        (struct sockaddr *)&remoteaddr,
        &addrlen);

    if (newfd == -1) {
        perror("accept");
    } else {
        FD_SET(newfd, master); // 加入 master 集合
        if (newfd > *fdmax) {  // 記錄最大值
            *fdmax = newfd;
        }
        printf("selectserver: new connection from %s on "
            "socket %d\n",
            inet_ntop2(&remoteaddr, remoteIP, sizeof remoteIP),
            newfd);
    }
}

/*
 * 將訊息廣播給所有 client
 */
void broadcast(char *buf, int nbytes, int listener, int s,
               fd_set *master, int fdmax)
{
    for(int j = 0; j <= fdmax; j++) {
        // 傳送給每個人！
        if (FD_ISSET(j, master)) {
            // 除了監聽 socket 與我們自己
            if (j != listener && j != s) {
                if (send(j, buf, nbytes, 0) == -1) {
                    perror("send");
                }
            }
        }
    }
}

/*
 * 處理 client 的資料與斷線
 */
void handle_client_data(int s, int listener, fd_set *master,
                        int fdmax)
{
    char buf[256];    // 存放 client 資料的緩衝區
    int nbytes;

    // 處理來自 client 的資料
    if ((nbytes = recv(s, buf, sizeof buf, 0)) <= 0) {
        // 出錯，或 client 關閉了連線
        if (nbytes == 0) {
            // 連線已關閉
            printf("selectserver: socket %d hung up\n", s);
        } else {
            perror("recv");
        }
        close(s); // 再見！
        FD_CLR(s, master); // 從 master 集合中移除
    } else {
        // 我們從 client 收到了一些資料
        broadcast(buf, nbytes, listener, s, master, fdmax);
    }
}

/*
 * 主程式
 */
int main(void)
{
    fd_set master;    // 主要的（master）file descriptor 清單
    fd_set read_fds;  // 供 select() 使用的臨時 file descriptor 清單
    int fdmax;        // 最大的 file descriptor 編號

    int listener;     // 監聽用的 socket descriptor

    FD_ZERO(&master);    // 清空 master 與臨時集合
    FD_ZERO(&read_fds);

    listener = get_listener_socket();

    // 將監聽 socket 加入 master 集合
    FD_SET(listener, &master);

    // 記錄最大的 file descriptor
    fdmax = listener; // 目前就是這一個

    // 主迴圈
    for(;;) {
        read_fds = master; // 複製一份
        if (select(fdmax+1, &read_fds, NULL, NULL, NULL) == -1) {
            perror("select");
            exit(4);
        }

        // 走訪現有的連線，尋找可以
        // 讀取的資料
        for(int i = 0; i <= fdmax; i++) {
            if (FD_ISSET(i, &read_fds)) { // 找到一個！！
                if (i == listener)
                    handle_new_connection(i, &master, &fdmax);
                else
                    handle_client_data(i, listener, &master, fdmax);
            }
        }
    }

    return 0;
}
```
{% endcode %}

注意到我在程式碼中有兩個 file descriptor set：`master` 與 `read_fds`。前面的 `master` 記錄全部現有連線的 socket descriptor，以及正在 listen 新連線的 socket descriptor。

我用 `master` 的理由是因為 `select()` 實際上會改變你傳送過去的 set，用來反映目前可以讀取（ready to read）的 socket。因為我必須在兩次的 `select()` calls 期間也能夠持續追蹤連線，所以我必須將這些資料安全地儲存在某個地方。最後，我再將 `master` 複製到 `read_fds`，並接著呼叫 `select()`。

可是這不就代表每當有新連線時，我就要將它新增到 `master` set 嗎？是的！

而每次連線結束時，我們也要將它從 `master` set 中移除嗎？是的，沒有錯。

注意到我會檢查 `listener` socket 是否可以讀取，如果可以，這代表我有一個待處理的連線，而且我要 `accept()` 這個連線，並將它新增到 `master` set。同樣地，當 client 連線可以讀取且 `recv()` 傳回 `0` 時，我們就能知道 client 關閉了連線，而我必須將這個 socket descriptor 從 `master` set 中移除。

不過，若 client 的 `recv()` 傳回非零的值，我就知道已經收到了一些資料。所以我收下這些資料，接著走訪 `master` 清單，將資料送給其它已連線的每個 clients。

我的朋友們，以上是萬能 `select()` 函式的概述，這真是一件不簡單的事情。

給全部的 Linux 粉絲一個小提醒：在極少數的情況下，Linux 的 `select()` 可能會回報「可以讀取」，但實際上卻還不能讀取！這表示在 `select()` 說不會 block 之後，它還是會在 `read()` 時 block！你這個小壞蛋－！總之，變通的方法是在接收端的 socket 設定 `O_NONBLOCK` 旗標，這樣它就會以 `EWOULDBLOCK` 錯誤返回（發生的話，放心忽略就好）。將 socket 設定為 non-blocking 的細節，請見 [`fcntl()` 的參考頁面](../man/fcntl.md)。

另外，這有個福利：一個名為 `poll()` 的函式，它的行為與 `select()` 很像，但是在管理 file descriptor set 時是用不一樣的系統，[去看看吧！](../man/poll.md)

譯者註：在 [The Linux Programming Interface](http://man7.org/tlpi/) 的第 63 章有更深入的說明。
