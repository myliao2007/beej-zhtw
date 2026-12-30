# 9.13. inet\_ntoa(), inet\_aton(), inet\_addr

將 IP addresses 從句點與數字格式的字串轉換為 `struct in_addr`，以及轉換回來

## 函式原型

```c
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>

// 這些全部都已經過時！
// 請改用 inet_pton() 或 inet_ntop()！

char *inet_ntoa(struct in_addr in);
int inet_aton(const char *cp, struct in_addr *inp);
in_addr_t inet_addr(const char *cp);
```

## 說明

*因為這些函式無法處理 IPv6，所以建議不要使用！請使用 [`inet_ntop()`](inetntop_-_inetpton.md) 或 [`inet_pton()`](inetntop_-_inetpton.md) 來代替！將它們放上來的理由，是因為還是可以在某些程式碼中看到它們的蹤跡*。

這裡的函式都是將 `struct in_addr`（很有可能是你的 `struct sockaddr_in` 的一部分）轉換為句點與數字組成的字串格式（例如：「192.168.5.10」），反之亦然。如果你有一個從命令列或某種方式傳遞進來的 IP address，這是取得 `struct in_addr` 以供 `connect()` 等使用的最簡單方式。如果你需要更多力量（power），可以試試一些 DNS 用途的函式，比如：`gethostbyname()`，或者試著在你的國家發動*政變*。

`inet_ntoa()` 函式將 `struct in_addr` 中的 network address，轉換為句點與數字組成的字串格式。「ntoa」裡的「n」表示 network，而因為歷史因素，「a」表示 ASCII（所以這是「Network To ASCII」。後綴「toa」在 C 函式庫中有個類似的好朋友叫做 `atoi()`，這是用來將 ASCII 字串轉換為整數）。

`inet_aton()` 函式則是相反的功能，將句點與數字組成的字串格式轉換成 `in_addr_t`（這是 `struct in_addr` 中 `s_addr` 欄位的型別）。

最後，`inet_addr()` 是個比較舊的函式，基本上與 `inet_aton()` 做一樣的事。理論上不建議使用，但是你還是會很常遇到它，而且如果你用了，警察也不會來抓你。

## 傳回值

若 address 是合法的，`inet_aton()` 會傳回非零的值；而若 address 是非法的，則傳回零。

`inet_ntoa()` 在 static 緩衝區中傳回句點與數字格式的字串，每次呼叫這個函式時都會覆蓋緩衝區。

`inet_addr()` 以 `in_addr_t` 傳回 address，若發生錯誤時傳回 `-1`。（如果你試著轉換「`255.255.255.255`」這個合法的 IP address 字串，也會得到同樣的結果，這就是為什麼 `inet_aton()` 比較好。）

## 範例

```c
struct sockaddr_in antelope;
char *some_addr;

inet_aton("10.0.0.1", &antelope.sin_addr); // 將 IP 存入 antelope

some_addr = inet_ntoa(antelope.sin_addr); // 傳回 IP
printf("%s\n", some_addr); // 印出 "10.0.0.1"

// 而這個呼叫與上面的 inet_aton() 呼叫相同：
antelope.sin_addr.s_addr = inet_addr("10.0.0.1");
```

## 參考

[`inet_ntop()`](inetntop_-_inetpton.md)、[`inet_pton()`](inetntop_-_inetpton.md)、[`gethostbyname()`](gethostbyname-_gethostbyaddr.md)、[`gethostbyaddr()`](gethostbyname-_gethostbyaddr.md)
