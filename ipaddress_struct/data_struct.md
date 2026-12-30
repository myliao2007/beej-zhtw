# 3.3. 資料結構

很好，終於講到這裡了，該是談談程式設計的時間了。在本節，我會介紹 socket 介面的各種資料型別，因為它們有些會不太好理解。

首先是最簡單的：socket descriptor，它的型別如下：

```c
int
```

就是一般的 `int`。

從這裡開始會有點不好理解，所以請多包涵，先跟著我讀過去就好。

我的第一個 Struct™－`struct addrinfo`。這個資料結構是比較新的發明，用來準備之後要用的 socket 位址資料結構，也用在主機名稱（host name）及服務名稱（service name）的查詢。當我們之後開始實際應用時，才會開始覺得比較合理，現在只需要知道，它是你在建立連線時最先會用到的東西之一。

```c
struct addrinfo {
    int              ai_flags;     // AI_PASSIVE、AI_CANONNAME 等
    int              ai_family;    // AF_INET、AF_INET6、AF_UNSPEC
    int              ai_socktype;  // SOCK_STREAM、SOCK_DGRAM
    int              ai_protocol;  // 用 0 當作 "any"
    size_t           ai_addrlen;   // ai_addr 的大小，單位是 byte
    struct sockaddr *ai_addr;      // struct sockaddr_in 或 _in6
    char            *ai_canonname; // 完整的正式（canonical）主機名稱

    struct addrinfo *ai_next;      // 鏈結串列的下一個節點
};
```

你會先在這個資料結構中填入一些資料，然後呼叫 `getaddrinfo()`。它會傳回一個指標，指向一個由這種資料結構組成的新鏈結串列，裡面已經填好你所需的全部東西。

你可以在 `ai_family` 欄位中設定強制使用 IPv4 或 IPv6，或者將它設定為 `AF_UNSPEC` 表示都可以。這樣很酷，因為這樣你的程式就可以不用管 IP 的版本。

要注意的是，這是個鏈結串列：`ai_next` 是指向下一個元素（element），可能會有多個結果讓你選擇。我會用第一個能用的結果，不過你可能會有不同的商業考量；老兄，我又不是萬事通！

你會在 `struct addrinfo` 中看到 `ai_addr` 欄位是一個指向 `struct sockaddr` 的指標。這是我們開始要了解 IP 位址結構中有哪些細節的地方。

你通常不太需要自己寫入這些資料結構；大多數時候，呼叫 `getaddrinfo()` 幫你填好 `struct addrinfo` 就夠了。不過，你*還是*得查看這些資料結構的內部，將值取出來，所以我在這邊會進行說明。

（還有，在發明 `struct addrinfo` 以前寫的程式碼，都是手動填寫這些東西，所以你會在外面看到很多 IPv4 的程式碼就是這樣做的。你知道的，像是本文件的舊版等等。）

有些 structs 是 IPv4，而有些是 IPv6，有些兩者都是。我會特別註明清楚它們屬於哪一種。

總之，`struct sockaddr` 記錄了許多種 socket 的位址資訊。

```c
struct sockaddr {
    unsigned short    sa_family;    // 位址家族，AF_xxx
    char              sa_data[14];  // 14 位元組的協定位址
};
```

`sa_family` 可能是各種東西，不過在這份文件中我們會用到的是 `AF_INET`（IPv4）或 `AF_INET6`（IPv6）。`sa_data` 包含 socket 的目的位址與 port number。這樣很不方便，因為你不會想要費工夫手動將位址封裝到 `sa_data` 裡。

為了處理 `struct sockaddr`，程式設計師建立了平行的資料結構：`struct sockaddr_in`（「in」是代表「internet」），可用在 IPv4。

而*重點*就在這裡：指向 `struct sockaddr_in` 的指標可以轉型（cast）為指向 `struct sockaddr` 的指標，反之亦然。所以即使 `connect()` 需要一個 `struct sockaddr*`，你也可以用 `struct sockaddr_in`，並在最後一刻對它做型別轉換！

```c
// （僅限 IPv4－IPv6 請見 struct sockaddr_in6）

struct sockaddr_in {
    short int          sin_family;  // 位址家族，AF_INET
    unsigned short int sin_port;    // port number
    struct in_addr     sin_addr;    // Internet 位址
    unsigned char      sin_zero[8]; // 補足到與 struct sockaddr 相同的大小
};
```

這個資料結構讓你可以很容易地參考（reference）socket 位址的成員。要注意的是 `sin_zero`（這是用來將資料結構補足到 `struct sockaddr` 的長度），應該要使用 `memset()` 函式將 `sin_zero` 整個清為零。還有，`sin_family` 是對應到 `struct sockaddr` 中的 `sa_family`，並應該設定為「`AF_INET`」。最後，`sin_port` 必須是 *Network Byte Order*（利用 `htons()`）。

讓我們再更深入點！你可以看到 `sin_addr` 欄位是一個 `struct in_addr`。

那是什麼？

好，我不是要危言聳聽，不過它是有史以來最恐怖的 union 之一：

```c
// （僅限 IPv4－IPv6 請見 struct in6_addr）

// Internet 位址（基於歷史因素才做成 structure）
struct in_addr {
    uint32_t s_addr; // 這是 32-bit 整數（4 位元組）
};
```

哇！好耶，它以前是 union，不過那種日子現在似乎已經過去了，走得好。因此，若你已將 `ina` 宣告為 `struct sockaddr_in` 的型別時，那麼 `ina.sin_addr.s_addr` 會參考到 4-byte 的 IP address（以 Network Byte Order）。要注意的是，即使你的系統仍然在 `struct in_addr` 使用超恐怖的 union，你依然可以用跟我上面完全一樣的方式，參考到 4-byte 的 IP address（這是因為有 `#define`）。

那麼 IPv6 會怎樣呢？

IPv6 也有提供類似的 struct，比如：

```c
// （僅限 IPv6－IPv4 請見 struct sockaddr_in 與 struct in_addr）

struct sockaddr_in6 {
    u_int16_t       sin6_family;   // 位址家族，AF_INET6
    u_int16_t       sin6_port;     // port number，Network Byte Order
    u_int32_t       sin6_flowinfo; // IPv6 flow 資訊
    struct in6_addr sin6_addr;     // IPv6 位址
    u_int32_t       sin6_scope_id; // Scope ID
};

struct in6_addr {
    unsigned char   s6_addr[16];   // IPv6 位址
};
```

要注意到 IPv6 協定有一個 IPv6 address 與一個 port number，就像 IPv4 協定有一個 IPv4 address 與 port number 一樣。

我現在還不會介紹 IPv6 的 flow information 或 Scope ID 欄位……畢竟這只是一份入門文件嘛 `:-)`

最後但同樣重要的是，這裡有另一個簡單的資料結構 `struct sockaddr_storage`，它設計得夠大，足以儲存 IPv4 與 IPv6 的資料結構。因為對於某些呼叫，你有時無法事先知道它會用 IPv4 還是 IPv6 address 來填好你的 `struct sockaddr`。所以你會傳遞這個平行的資料結構，它除了比較大以外，跟 `struct sockaddr` 很類似，接著再將它轉型為你所需的型別：

```c
struct sockaddr_storage {
    sa_family_t  ss_family;     // 位址家族

    // 這裡都是填充物（padding），依實作而定，請忽略它：
    char      __ss_pad1[_SS_PAD1SIZE];
    int64_t   __ss_align;
    char      __ss_pad2[_SS_PAD2SIZE];
};
```

重點是你可以在 `ss_family` 欄位看到位址家族（address family），檢查它是 `AF_INET` 或 `AF_INET6`（是 IPv4 或 IPv6）。之後如果你願意的話，你就可以將它轉型為 `struct sockaddr_in` 或 `struct sockaddr_in6`。
