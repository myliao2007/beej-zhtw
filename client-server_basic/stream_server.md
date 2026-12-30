# 6.1. 簡單的 Stream Server

這個 server 所處理的事情就是透過 stream connection（串流連線）送出「`Hello, world!`」字串。你所需要做的就是用一個視窗執行 server，並用另一個視窗來 telnet 到 server：

```shell
$ telnet remotehostname 3490
```

這裡的 `remotehostname` 就是你執行 server 的主機名稱。

[Server 的程式碼](https://beej.us/guide/bgnet/source/examples/server.c)如下：

{% code lineNumbers="true" %}
```c
/*
** server.c -- stream socket server 範例
*/

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <errno.h>
#include <string.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <netdb.h>
#include <arpa/inet.h>
#include <sys/wait.h>
#include <signal.h>

#define PORT "3490"  // 使用者將連線的 port

#define BACKLOG 10   // 佇列中可以容納多少個擱置中的連線（pending connections）

void sigchld_handler(int s)
{
    (void)s; // 消除「變數未使用」的警告

    // waitpid() 可能會覆蓋 errno，所以我們先儲存再還原：
    int saved_errno = errno;

    while(waitpid(-1, NULL, WNOHANG) > 0);

    errno = saved_errno;
}

// 取得 sockaddr，IPv4 或 IPv6：
void *get_in_addr(struct sockaddr *sa)
{
    if (sa->sa_family == AF_INET) {
        return &(((struct sockaddr_in*)sa)->sin_addr);
    }

    return &(((struct sockaddr_in6*)sa)->sin6_addr);
}

int main(void)
{
    // 在 sockfd 進行 listen，new_fd 是新的連線
    int sockfd, new_fd;
    struct addrinfo hints, *servinfo, *p;
    struct sockaddr_storage their_addr; // 連線方的位址資訊
    socklen_t sin_size;
    struct sigaction sa;
    int yes=1;
    char s[INET6_ADDRSTRLEN];
    int rv;

    memset(&hints, 0, sizeof hints);
    hints.ai_family = AF_INET;
    hints.ai_socktype = SOCK_STREAM;
    hints.ai_flags = AI_PASSIVE; // 使用我的 IP

    if ((rv = getaddrinfo(NULL, PORT, &hints, &servinfo)) != 0) {
        fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(rv));
        return 1;
    }

    // 用迴圈走訪全部的結果，並綁定（bind）到第一個能用的
    for(p = servinfo; p != NULL; p = p->ai_next) {
        if ((sockfd = socket(p->ai_family, p->ai_socktype,
                p->ai_protocol)) == -1) {
            perror("server: socket");
            continue;
        }

        if (setsockopt(sockfd, SOL_SOCKET, SO_REUSEADDR, &yes,
                sizeof(int)) == -1) {
            perror("setsockopt");
            exit(1);
        }

        if (bind(sockfd, p->ai_addr, p->ai_addrlen) == -1) {
            close(sockfd);
            perror("server: bind");
            continue;
        }

        break;
    }

    freeaddrinfo(servinfo); // 這個 structure 已經用完了

    if (p == NULL)  {
        fprintf(stderr, "server: failed to bind\n");
        exit(1);
    }

    if (listen(sockfd, BACKLOG) == -1) {
        perror("listen");
        exit(1);
    }

    sa.sa_handler = sigchld_handler; // 收拾全部死掉的 processes
    sigemptyset(&sa.sa_mask);
    sa.sa_flags = SA_RESTART;
    if (sigaction(SIGCHLD, &sa, NULL) == -1) {
        perror("sigaction");
        exit(1);
    }

    printf("server: waiting for connections...\n");

    while(1) {  // 主要的 accept() 迴圈
        sin_size = sizeof their_addr;
        new_fd = accept(sockfd, (struct sockaddr *)&their_addr,
            &sin_size);
        if (new_fd == -1) {
            perror("accept");
            continue;
        }

        inet_ntop(their_addr.ss_family,
            get_in_addr((struct sockaddr *)&their_addr),
            s, sizeof s);
        printf("server: got connection from %s\n", s);

        if (!fork()) { // 這是 child process
            close(sockfd); // child 不需要 listener
            if (send(new_fd, "Hello, world!", 13, 0) == -1)
                perror("send");
            close(new_fd);
            exit(0);
        }
        close(new_fd);  // parent 不需要這個
    }

    return 0;
}
```
{% endcode %}

如果你會好奇的話，我為了讓語法比較清楚（我個人覺得），所以將程式碼放在一個大的 `main()` 函式中，如果你覺得將它分成幾個小一點的函式會比較好的話，可以儘管去做。

（還有，`sigaction()` 這整個東西對你而言可能是新的，沒有關係。這段程式碼是用來收拾 zombie process（殭屍行程）的，`fork()` 出來的 child process 結束時就會出現。如果你製造了許多 zombie 卻沒有收拾它們，你的系統管理員就會開始焦慮不安了。）

譯註：當 child process 已經結束，而 parent process 還沒有取得它的離開狀態（exit status）時，這個 child process 就會變成 zombie process。

你可以利用下一節所列出的 client，來取得 server 的資料。
