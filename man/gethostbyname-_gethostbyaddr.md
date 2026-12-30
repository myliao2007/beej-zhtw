# 9.7. gethostbyname(), gethostbyaddr()

取得 hostname 的 IP address，反之亦然

## 函式原型

```c
#include <sys/socket.h>
#include <netdb.h>

struct hostent *gethostbyname(const char *name); // 已經過時！
struct hostent *gethostbyaddr(const char *addr, int len, int type);
```

## 說明

*請注意：這兩個函式已經由 `getaddrinfo()` 與 `getnameinfo()` 取而代之*！尤其是 `gethostbyname()`，它在 IPv6 的環境中運作得不太好。

這些函式可以在 host names 與 IP addresses 之間互相轉換。例如：如果你有「`www.example.com`」，你可以用 `gethostbyname()` 取得它的 IP address，並儲存在 `struct in_addr`。

反之，如果你有一個 `struct in_addr` 或 `struct in6_addr`，你可以用 `gethostbyaddr()` 取回 hostname。`gethostbyaddr()` *確實*與 IPv6 相容，但是你應該使用更新更閃亮的 `getnameinfo()` 取代之。

（如果你有一個字串，內容是句點與數字格式的 IP address，而你想要查詢它的 hostname，你最好使用 `getaddrinfo()` 搭配 `AI_CANONNAME` 旗標。）

`gethostbyname()` 接收一個類似「`www.yahoo.com`」的字串，然後傳回一個 `struct hostent`，裡面包含一大堆資訊，包括了 IP address。（其它的資訊是官方的 host name、一連串的別名、位址型別、位址長度、以及位址清單。這是個通用的資料結構，只要你看懂了方法，要用在我們特定的用途上也很容易。）

`gethostbyaddr()` 接收一個 `struct in_addr` 或 `struct in6_addr`，然後提供你一個相對應的 host name（如果有），因此，它算是 `gethostbyname()` 的相反。至於參數，雖然 `addr` 是一個 `char*`，但你實際上要傳遞的是一個指向 `struct in_addr` 的指標；`len` 應是 `sizeof(struct in_addr)`，而 `type` 應為 `AF_INET`。

所以這個傳回的 `struct hostent` 是什麼呢？它有許多欄位，包含該主機的相關資訊。

* `char *h_name`：真正的 canonical host name。
* `char **h_aliases`：一連串的別名，可以用陣列存取，最後一個元素（element）是 `NULL`。
* `int h_addrtype`：結果的 address type，在我們的用途上應該是 `AF_INET`。
* `int length`：address 的長度（以 byte 為單位），在 IP（version 4）address 是 4。
* `char **h_addr_list`：這個主機的 IP addresses 清單。雖然這是個 `char**`，不過實際上是由 `struct in_addr*` 所組成的陣列偽裝的，最後一個元素是 `NULL`。
* `h_addr`：`h_addr_list[0]` 的常用別名。如果你只是想要這個主機隨便哪一個 IP address（是的，它們可以不只有一個），就用這個欄位吧。

## 傳回值

成功時傳回指向 `struct hostent` 結果的指標，錯誤時傳回 `NULL`。

這些函式不使用你平常用來回報錯誤的 `perror()` 那一套，而是將對應的結果放在 `h_errno` 變數中，可以使用 `herror()` 或 `hstrerror()` 函式印出來，這些函式運作的方式就跟你慣用的 `errno`、`perror()` 及 `strerror()` 一樣。

## 範例

```c
// 這是過時的主機名稱查詢方法
// 請改用 getaddrinfo()！

#include <stdio.h>
#include <errno.h>
#include <netdb.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>

int main(int argc, char *argv[])
{
    int i;
    struct hostent *he;
    struct in_addr **addr_list;

    if (argc != 2) {
        fprintf(stderr,"usage: ghbn hostname\n");
        return 1;
    }

    if ((he = gethostbyname(argv[1])) == NULL) {  // 取得主機資訊
        herror("gethostbyname");
        return 2;
    }

    // 印出關於這台主機的資訊：
    printf("Official name is: %s\n", he->h_name);
    printf("    IP addresses: ");
    addr_list = (struct in_addr **)he->h_addr_list;
    for(i = 0; addr_list[i] != NULL; i++) {
        printf("%s ", inet_ntoa(*addr_list[i]));
    }
    printf("\n");

    return 0;
}
```

```c
// 這個方法已被取代
// 請改用 getnameinfo()！

struct hostent *he;
struct in_addr ipv4addr;
struct in6_addr ipv6addr;

inet_pton(AF_INET, "192.0.2.34", &ipv4addr);
he = gethostbyaddr(&ipv4addr, sizeof ipv4addr, AF_INET);
printf("Host name: %s\n", he->h_name);

inet_pton(AF_INET6, "2001:db8:63b3:1::beef", &ipv6addr);
he = gethostbyaddr(&ipv6addr, sizeof ipv6addr, AF_INET6);
printf("Host name: %s\n", he->h_name);
```

## 參考

[`getaddrinfo()`](getaddrinfo-_freeaddrinfo-_gaistrerror.md)、[`getnameinfo()`](getnameinfo.md)、[`gethostname()`](gethostname.md)、[`errno`](errno.md)、[`perror()`](perror-_strerror.md)、[`strerror()`](perror-_strerror.md)、[`struct in_addr`](struct_sockaddr_and_pals.md)
