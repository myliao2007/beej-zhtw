# 7.2. poll()－同步 I/O 多工

你真正想要做的，是能夠用某種方式同時監視*一堆* socket，然後處理那些已經有資料的 socket。這樣你就不用一直輪詢（poll）全部的 socket，看看哪些可以讀取了。

> *警告：當連線數量非常龐大時，`poll()` 會慢得可怕。在這種情況下，使用像 [libevent](https://libevent.org/) 這樣的 event library（事件函式庫）會有比較好的效能，它會試著使用你系統上可用的最快方法。*

那麼你要如何避免輪詢呢？有點諷刺的是，你可以使用 `poll()` system call 來避免輪詢。簡而言之，我們會請作業系統幫我們做完全部的苦工，只要在某些 socket 有資料可以讀取時通知我們就好。在這段期間，我們的 process 可以去睡覺，節省系統資源。

大致的計畫是，準備一個由 `struct pollfd` 組成的陣列，記錄我們想要監視哪些 socket descriptor，以及想要監視哪一種事件（event）。作業系統會在 `poll()` 呼叫上 block，直到其中一個事件發生（例如「socket 可以讀取了！」），或是超過使用者指定的 timeout（逾時）時間為止。

很好用的一點是，當有新進來的連線可以 `accept()` 時，正在 `listen()` 的 socket 會回報「可以讀取」。

閒聊夠了，我們要怎麼使用它呢？

```c
#include <poll.h>

int poll(struct pollfd fds[], nfds_t nfds, int timeout);
```

`fds` 是我們的資訊陣列（要監視哪些 socket 的什麼事件），`nfds` 是陣列中的元素數量，而 `timeout` 是以毫秒為單位的逾時時間。它會傳回陣列中有事件發生的元素數量。

我們來看看這個 `struct`：

```c
struct pollfd {
    int fd;         // socket descriptor
    short events;   // 我們感興趣的事件 bitmap
    short revents;  // 傳回時，已發生的事件 bitmap
};
```

所以我們會有一個由它們組成的陣列，並將每個元素的 `fd` 欄位設定為我們想要監視的 socket descriptor，接著設定 `events` 欄位，表示我們感興趣的事件類型。

`events` 欄位是下列值進行 OR 位元運算的結果：

| Macro（巨集） | 說明                                                         |
| ------------- | ------------------------------------------------------------ |
| `POLLIN`      | 當這個 socket 有資料可以 `recv()` 時通知我。                 |
| `POLLOUT`     | 當我可以對這個 socket `send()` 資料，而且不會 block 時通知我。 |
| `POLLHUP`     | 當遠端關閉連線時通知我。                                     |

準備好 `struct pollfd` 陣列之後，你就可以將它傳給 `poll()`，同時傳遞陣列的大小，以及以毫秒為單位的逾時時間。（你可以將 timeout 指定為負數，表示永遠等待。）

在 `poll()` 返回之後，你可以檢查 `revents` 欄位，看看 `POLLIN` 或 `POLLOUT` 有沒有被設定，有的話就表示發生了那個事件。

（其實你還可以用 `poll()` 做更多事情，細節請見後面的 [`poll()` man 使用手冊](../man/poll.md)。）

這裡有[一個範例](https://beej.us/guide/bgnet/source/examples/poll.c)，我們會等待 2.5 秒，看看 standard input（標準輸入）有沒有資料可以讀取，也就是你有沒有按下 `RETURN`（Enter）：

```c
#include <stdio.h>
#include <poll.h>

int main(void)
{
    struct pollfd pfds[1]; // 想要監視更多就加大

    pfds[0].fd = 0;          // 標準輸入
    pfds[0].events = POLLIN; // 可以讀取時通知我

    // 如果你還需要監視其它東西：
    //pfds[1].fd = some_socket; // 某個 socket descriptor
    //pfds[1].events = POLLIN;  // 可以讀取時通知我

    printf("Hit RETURN or wait 2.5 seconds for timeout\n");

    int num_events = poll(pfds, 1, 2500); // 2.5 秒逾時

    if (num_events == 0) {
        printf("Poll timed out!\n");
    } else {
        int pollin_happened = pfds[0].revents & POLLIN;

        if (pollin_happened) {
            printf("File descriptor %d is ready to read\n",
                    pfds[0].fd);
        } else {
            printf("Unexpected event occurred: %d\n",
                    pfds[0].revents);
        }
    }

    return 0;
}
```

再次注意，`poll()` 會傳回 `pfds` 陣列中有事件發生的元素數量。它不會告訴你是陣列中的*哪些*元素（你還是得自己掃描），不過它會告訴你有幾個項目的 `revents` 欄位是非零的值（所以你找到那麼多個之後，就可以停止掃描了）。

這裡可能會有幾個問題：要如何將新的 file descriptor 新增到我傳給 `poll()` 的集合呢？只要確定陣列有足夠的空間可以放下你需要的全部項目就好，或者有需要時用 `realloc()` 增加空間。

那要如何從集合中刪除項目呢？你可以將陣列的最後一個元素複製過來，蓋掉你要刪除的那一個，然後在傳給 `poll()` 時，將數量減少一個。另一個選擇是將任何一個 `fd` 欄位設定為負數，`poll()` 就會忽略它。

我們要如何將這些全部組合起來，做成一個你可以 `telnet` 上去的聊天室 server 呢？

我們要做的是建立一個 listener socket，並將它新增到要傳給 `poll()` 的 file descriptor 集合。（當有連線進來時，它會顯示為可以讀取。）

接著我們會將新的連線新增到我們的 `struct pollfd` 陣列。如果空間不夠，我們就動態地擴大它。

當連線關閉時，我們會將它從陣列中移除。

而當某個連線可以讀取時，我們會從它讀取資料，並將資料送給全部的其它連線，這樣他們就能看到其他使用者輸入了什麼。

所以試試看[這個 poll server](https://beej.us/guide/bgnet/source/examples/pollserver.c) 吧。在一個視窗中執行它，然後在其它幾個終端機視窗執行 `telnet localhost 9034`。你應該可以在其它視窗看到你在某個視窗中輸入的東西（在你按下 RETURN 之後）。

不只如此，如果你按下 `CTRL-]` 並輸入 `quit` 來離開 `telnet`，server 應該會偵測到斷線，並將你從 file descriptor 陣列中移除。

{% code lineNumbers="true" %}
```c
/*
** pollserver.c -- 簡陋的多人聊天 server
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
#include <poll.h>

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
 * 傳回一個監聽用的 socket。
 */
int get_listener_socket(void)
{
    int listener;     // 監聽用的 socket descriptor
    int yes=1;        // 供下面的 setsockopt() SO_REUSEADDR 使用
    int rv;

    struct addrinfo hints, *ai, *p;

    // 取得一個 socket 並綁定它
    memset(&hints, 0, sizeof hints);
    hints.ai_family = AF_INET;
    hints.ai_socktype = SOCK_STREAM;
    hints.ai_flags = AI_PASSIVE;
    if ((rv = getaddrinfo(NULL, PORT, &hints, &ai)) != 0) {
        fprintf(stderr, "pollserver: %s\n", gai_strerror(rv));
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
        return -1;
    }

    freeaddrinfo(ai); // 不再需要這個了

    // 開始監聽
    if (listen(listener, 10) == -1) {
        return -1;
    }

    return listener;
}

/*
 * 將新的 file descriptor 加入集合。
 */
void add_to_pfds(struct pollfd **pfds, int newfd, int *fd_count,
        int *fd_size)
{
    // 如果空間不夠，就擴大 pfds 陣列
    if (*fd_count == *fd_size) {
        *fd_size *= 2; // 加倍
        *pfds = realloc(*pfds, sizeof(**pfds) * (*fd_size));
    }

    (*pfds)[*fd_count].fd = newfd;
    (*pfds)[*fd_count].events = POLLIN; // 檢查是否可以讀取
    (*pfds)[*fd_count].revents = 0;

    (*fd_count)++;
}

/*
 * 從集合中移除指定索引的 file descriptor。
 */
void del_from_pfds(struct pollfd pfds[], int i, int *fd_count)
{
    // 將最後一個複製過來蓋掉這一個
    pfds[i] = pfds[*fd_count-1];

    (*fd_count)--;
}

/*
 * 處理進來的連線。
 */
void handle_new_connection(int listener, int *fd_count,
        int *fd_size, struct pollfd **pfds)
{
    struct sockaddr_storage remoteaddr; // client 位址
    socklen_t addrlen;
    int newfd;  // 新 accept() 的 socket descriptor
    char remoteIP[INET6_ADDRSTRLEN];

    addrlen = sizeof remoteaddr;
    newfd = accept(listener, (struct sockaddr *)&remoteaddr,
            &addrlen);

    if (newfd == -1) {
        perror("accept");
    } else {
        add_to_pfds(pfds, newfd, fd_count, fd_size);

        printf("pollserver: new connection from %s on socket %d\n",
                inet_ntop2(&remoteaddr, remoteIP, sizeof remoteIP),
                newfd);
    }
}

/*
 * 處理 client 的一般資料或斷線。
 */
void handle_client_data(int listener, int *fd_count,
        struct pollfd *pfds, int *pfd_i)
{
    char buf[256];    // 存放 client 資料的緩衝區

    int nbytes = recv(pfds[*pfd_i].fd, buf, sizeof buf, 0);

    int sender_fd = pfds[*pfd_i].fd;

    if (nbytes <= 0) { // 出錯，或 client 關閉了連線
        if (nbytes == 0) {
            // 連線已關閉
            printf("pollserver: socket %d hung up\n", sender_fd);
        } else {
            perror("recv");
        }

        close(pfds[*pfd_i].fd); // 再見！

        del_from_pfds(pfds, *pfd_i, fd_count);

        // 重新檢查剛才刪除的位置
        (*pfd_i)--;

    } else { // 我們從 client 收到了一些有效資料
        printf("pollserver: recv from fd %d: %.*s", sender_fd,
                nbytes, buf);
        // 傳送給每個人！
        for(int j = 0; j < *fd_count; j++) {
            int dest_fd = pfds[j].fd;

            // 除了監聽 socket 與我們自己
            if (dest_fd != listener && dest_fd != sender_fd) {
                if (send(dest_fd, buf, nbytes, 0) == -1) {
                    perror("send");
                }
            }
        }
    }
}

/*
 * 處理所有現有的連線。
 */
void process_connections(int listener, int *fd_count, int *fd_size,
        struct pollfd **pfds)
{
    for(int i = 0; i < *fd_count; i++) {

        // 檢查是否有人可以讀取
        if ((*pfds)[i].revents & (POLLIN | POLLHUP)) {
            // 找到一個！！

            if ((*pfds)[i].fd == listener) {
                // 如果是監聽 socket，就表示有新的連線
                handle_new_connection(listener, fd_count, fd_size,
                        pfds);
            } else {
                // 否則就只是一般的 client
                handle_client_data(listener, fd_count, *pfds, &i);
            }
        }
    }
}

/*
 * 主程式：建立監聽 socket 與連線集合，無限迴圈
 * 處理連線。
 */
int main(void)
{
    int listener;     // 監聽用的 socket descriptor

    // 一開始先預留 5 個連線的空間
    // （有需要時會再 realloc）
    int fd_size = 5;
    int fd_count = 0;
    struct pollfd *pfds = malloc(sizeof *pfds * fd_size);

    // 設定並取得一個監聽用的 socket
    listener = get_listener_socket();

    if (listener == -1) {
        fprintf(stderr, "error getting listening socket\n");
        exit(1);
    }

    // 將監聽 socket 加入集合；
    // 有連線進來時回報可以讀取
    pfds[0].fd = listener;
    pfds[0].events = POLLIN;

    fd_count = 1; // 監聽 socket 佔一個

    puts("pollserver: waiting for connections...");

    // 主迴圈
    for(;;) {
        int poll_count = poll(pfds, fd_count, -1);

        if (poll_count == -1) {
            perror("poll");
            exit(1);
        }

        // 走訪所有連線，尋找可以讀取的資料
        process_connections(listener, &fd_count, &fd_size, &pfds);
    }

    free(pfds);
}
```
{% endcode %}

在下一節，我們會看看一個類似但比較舊的函式，叫做 `select()`。`select()` 與 `poll()` 都提供類似的功能與效能，真正的差別只在使用方式。`select()` 的可移植性可能稍微好一點，不過用起來或許有點笨重。只要你的系統有支援，就選你最喜歡的那個吧。
