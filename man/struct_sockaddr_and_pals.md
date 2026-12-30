# 9.24. struct sockaddr 與夥伴們（struct sockaddr and pals）

處理 internet addresses 的資料結構

## 函式原型

```c
#include <netinet/in.h>

// 所有指向 socket 位址結構的指標，在用於各種函式
// 與 system calls 之前，通常都會先轉型為
// 指向這個型別的指標：

struct sockaddr {
    unsigned short    sa_family;    // 位址家族，AF_xxx
    char              sa_data[14];  // 14 位元組的協定位址
};

// IPv4 AF_INET sockets：

struct sockaddr_in {
    short            sin_family;   // 例如 AF_INET、AF_INET6
    unsigned short   sin_port;     // 例如 htons(3490)
    struct in_addr   sin_addr;     // 見下面的 struct in_addr
    char             sin_zero[8];  // 如果你想要，可以將它清為零
};

struct in_addr {
    unsigned long s_addr;          // 用 inet_pton() 填入
};

// IPv6 AF_INET6 sockets：

struct sockaddr_in6 {
    u_int16_t       sin6_family;   // 位址家族，AF_INET6
    u_int16_t       sin6_port;     // port number，Network Byte Order
    u_int32_t       sin6_flowinfo; // IPv6 flow 資訊
    struct in6_addr sin6_addr;     // IPv6 位址
    u_int32_t       sin6_scope_id; // Scope ID
};

struct in6_addr {
    unsigned char   s6_addr[16];   // 用 inet_pton() 填入
};

// 通用的 socket 位址容器結構，大到足以容納
// struct sockaddr_in 或 struct sockaddr_in6 的資料：

struct sockaddr_storage {
    sa_family_t  ss_family;     // 位址家族

    // 這裡都是填充物（padding），依實作而定，請忽略它：
    char      __ss_pad1[_SS_PAD1SIZE];
    int64_t   __ss_align;
    char      __ss_pad2[_SS_PAD2SIZE];
};
```

## 說明

這些是處理 internet address 的全部 syscalls 及函式的基本資料結構。通常你會用 `getaddrinfo()` 填好這些資料結構，然後當你需要時，就可以讀取它們。

在記憶體中，`struct sockaddr_in` 與 `struct sockaddr_in6` 的開頭結構跟 `struct sockaddr` 相同，你可以自由地將指向一種型別的指標轉型為另一種型別，不會有任何壞處，除了可能會導致宇宙末日。

宇宙末日這件事只是開個玩笑……如果在你將 `struct sockaddr_in*` 轉型為 `struct sockaddr*` 時，宇宙真的毀滅了，那我保證這必定純屬巧合，你根本不用擔心這件事。

所以，請記住這一點，只要一個函式說它需要 `struct sockaddr*`，你就可以輕鬆又放心地將你的 `struct sockaddr_in*`、`struct sockaddr_in6*` 或 `struct sockaddr_storage*` 轉型成這個型別。

`struct sockaddr_in` 是 IPv4 addresses（例如：「192.0.2.10」）在用的資料結構，它承載了一個 address family（`AF_INET`）、在 `sin_port` 中的 port，以及在 `sin_addr` 中的 IPv4 address。

`struct sockaddr_in` 中還有個 `sin_zero` 欄位，有些人主張這個一定要設定成零。其他人則沒有提出任何主張（Linux 文件完全沒有提到它），而且將它設定成零似乎不是真的有必要。所以如果你高興的話，就用 `memset()` 將它設定為零吧。

至於 `struct in_addr`，它在不同的系統上是個怪東西。有時候它是個瘋狂的 `union`，有各種 `#define` 與一堆鬼東西。不過你該做的只是用這個 structure 的 `s_addr` 欄位，因為許多系統只有實作這個欄位。

`struct sockaddr_in6` 與 `struct in6_addr` 都非常類似，只是它們是用在 IPv6。

`struct sockaddr_storage` 這個資料結構，是在你試著寫與 IP 版本無關的程式，而且不知道新的 address 會是 IPv4 還是 IPv6 時，可以傳遞給 `accept()` 或 `recvfrom()` 的。`struct sockaddr_storage` 不像原本小小的 `struct sockaddr`，它大到足以承載這兩種型別。

## 範例

```c
// IPv4：

struct sockaddr_in ip4addr;
int s;

ip4addr.sin_family = AF_INET;
ip4addr.sin_port = htons(3490);
inet_pton(AF_INET, "10.0.0.1", &ip4addr.sin_addr);

s = socket(PF_INET, SOCK_STREAM, 0);
bind(s, (struct sockaddr*)&ip4addr, sizeof ip4addr);
```

```c
// IPv6：

struct sockaddr_in6 ip6addr;
int s;

ip6addr.sin6_family = AF_INET6;
ip6addr.sin6_port = htons(4950);
inet_pton(AF_INET6, "2001:db8:8714:3a90::12", &ip6addr.sin6_addr);

s = socket(PF_INET6, SOCK_STREAM, 0);
bind(s, (struct sockaddr*)&ip6addr, sizeof ip6addr);
```

## 參考

[`accept()`](accept.md)、[`bind()`](bind.md)、[`connect()`](connect.md)、[`inet_aton()`](inetntoa_-_inetaton_-_inetaddr.md)、[`inet_ntoa()`](inetntoa_-_inetaton_-_inetaddr.md)
