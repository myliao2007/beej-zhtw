# 7.5. Serialization（序列化）：如何封裝資料

你已經知道要將文字資料透過網路傳送很簡單，不過如果你想要送一些「二進位」的資料，如 `int` 或 `float`，會發生什麼事情呢？這裡有一些選擇。

1. 將數字轉換為文字，使用如 `sprintf()` 的函式，接著傳送文字。接收者會使用如 `strtol()` 函式解析文字，並轉換為數字。
2. 直接以原始資料傳送，將指向資料的指標傳遞給 `send()`。
3. 將數字編碼（encode）為可移植的二進位格式，接收者會將它解碼（decode）。

先睹為快！只在今晚！

（序幕）Beej 說：「我偏好上面的第三個方法！」（結束）

（在我開始認真介紹本章節之前，我應該要跟你說，有現成的函式庫可以做這件事情，而要自己寫一個可移植又沒有錯誤的，會是相當大的挑戰。所以在決定要自己實作之前，請先四處看看，做好你的功課。我把這些資訊放在這裡，是給那些好奇這種東西如何運作的人看的。）

實際上，上面全部的方法都有它們的缺點與優點，但是如我所述，通常我偏好第三個方法。首先，咱們先談談另外兩個的優缺點。

第一個方法，在傳送以前先將數字編碼為文字，優點是你可以很容易印出及讀取來自網路的資料。有時，人類易讀的協定非常適合用在不太吃頻寬（non-bandwidth-intensive）的情況，例如：[Internet Relay Chat（IRC）](https://en.wikipedia.org/wiki/Internet_Relay_Chat)。然而，缺點是轉換耗時，而且結果幾乎總是比原本的數字佔用更多的空間。

第二個方法：傳送原始資料（raw data），這個方法相當簡單（但是危險！）：只要取得指向資料的指標，再用它呼叫 `send()`。

```c
double d = 3490.15926535;

send(s, &d, sizeof d, 0);  /* 危險－不可移植！ */
```

接收者類似這樣接收：

```c
double d;

recv(s, &d, sizeof d, 0);  /* 危險－不可移植！ */
```

快速又簡單，那有什麼不好的呢？

好的，事實證明不是全部的架構都用相同的位元表示法（甚至是相同的 byte 順序）來表示 `double`（或 `int`）！這段程式碼絕對是不可移植的。（嘿！或許你不需要可移植性，在這樣的情況下這個方法很好，而且快速。）

當封裝整數型別時，我們已經知道 `htons()` 這類的函式如何透過將數字轉換為 Network Byte Order（網路位元組順序），來讓東西可以移植，而且這是正確的做法。可惜的是，沒有類似的函式可以供 `float` 型別使用。

全部的希望都落空了嗎？

別怕！（你有擔心了一會兒嗎？沒有嗎？一點都沒有嗎？）

我們可以做件事情：我們可以將資料封裝（pack，也叫做「marshal」、「serialize」，或其它千千萬萬種名稱）為已知的二進位格式，讓接收者可以在遠端解封裝（unpack）。

我所謂的「已知二進位格式」是什麼意思呢？

好的，我們已經看過了 `htons()` 範例了，不是嗎？它將數字從 host 使用的格式改變（或者你可以說是「編碼」）為 Network Byte Order；如果要反轉（解碼）這個數字，接收端會呼叫 `ntohs()`。

可是我不是才剛說過，沒有這樣的函式可供其它非整數型別使用嗎？

是的，我說過。而且因為 C 語言並沒有規範標準的方式來做，所以這有點麻煩（it's a bit of a pickle，這是免費送給 Python 粉絲的雙關語）。

譯註：「in a pickle」在英文是「陷入困境」的意思，而 `pickle` 剛好也是 Python 用來做序列化的模組。

要做的事情是將資料封裝到已知的格式，並透過網路送出。例如：要封裝 `float`，這裡有個[簡單粗糙、還有很大改善空間的東西](https://beej.us/guide/bgnet/source/examples/pack.c)：

```c
#include <stdint.h>

uint32_t htonf(float f)
{
    uint32_t p;
    uint32_t sign;

    if (f < 0) { sign = 1; f = -f; }
    else { sign = 0; }

    // 整數部分與正負號
    p = ((((uint32_t)f)&0x7fff)<<16) | (sign<<31);

    // 小數部分
    p |= (uint32_t)(((f - (int)f) * 65536.0f))&0xffff;

    return p;
}

float ntohf(uint32_t p)
{
    float f = ((p>>16)&0x7fff); // 整數部分
    f += (p&0xffff) / 65536.0f; // 小數部分

    if (((p>>31)&0x1) == 0x1) { f = -f; } // 設定 sign bit

    return f;
}
```

上列的程式碼是一個 naive（簡陋的）實作，將 `float` 儲存為 32-bit 的數字。High bit（高位元）（31）用來儲存數字的正負號（「1」表示負數），而接下來的十五個位元（30-16）是用來儲存 `float` 的整數部分。最後，剩下的十六個位元（15-0）用來儲存數字的小數部分（fractional portion）。

使用方式相當直覺：

```c
#include <stdio.h>

int main(void)
{
    float f = 3.1415926, f2;
    uint32_t netf;

    netf = htonf(f);  // 轉換為「網路」格式
    f2 = ntohf(netf); // 轉換回來做測試

    printf("Original: %f\n", f);        // 3.141593
    printf(" Network: 0x%08X\n", netf); // 0x0003243F
    printf("Unpacked: %f\n", f2);       // 3.141586

    return 0;
}
```

好處是：它很小、很簡單且快速，缺點是：它在空間的使用沒有效率，而且對範圍有嚴格的限制－試著在那邊儲存一個大於 32767 的數，它就會不爽！

你也可以在上面的例子看到，最後幾位小數並沒有正確保存。

我們該怎麼改呢？

好的，用來儲存浮點數（floating point number）的標準方式就是 [IEEE-754](https://en.wikipedia.org/wiki/IEEE_754)。多數的電腦會在內部使用這個格式做浮點運算，所以在這些情況下，嚴格說來，不需要做轉換。但是如果你想要你的程式碼具可移植性，就不一定能做這樣的假設。

還是其實可以呢？你的系統很可能就是使用 IEEE-754，就像它很可能使用二的補數（2's complement）來表示整數一樣。所以如果你知道你的系統是這樣，你可以直接將資料透過網路送出（不過你需要用 `htonl()` 或適當的函式來修正 endianness，`float` 也有 endianness）。在不需要轉換的 big-endian 系統上，`htons()` 與它的家族就是這樣做的。

不過，以防萬一你的系統不是使用 IEEE-754，[這邊有段程式碼可以將 `float` 與 `double` 編碼為 IEEE-754 格式](https://beej.us/guide/bgnet/source/examples/ieee754.c)。（大致上可以－它不會編碼 NaN 或 Infinity，不過只要做點修改就可以了。）

```c
#define pack754_32(f) (pack754((f), 32, 8))
#define pack754_64(f) (pack754((f), 64, 11))
#define unpack754_32(i) (unpack754((i), 32, 8))
#define unpack754_64(i) (unpack754((i), 64, 11))

uint64_t pack754(long double f, unsigned bits, unsigned expbits)
{
    long double fnorm;
    int shift;
    long long sign, exp, significand;

    // -1 是扣掉 sign bit
    unsigned significandbits = bits - expbits - 1;

    if (f == 0.0) return 0; // 先處理掉這個特殊情況

    // 檢查正負號並開始正規化
    if (f < 0) { sign = 1; fnorm = -f; }
    else { sign = 0; fnorm = f; }

    // 取得 f 的正規化形式，並記錄指數
    shift = 0;
    while(fnorm >= 2.0) { fnorm /= 2.0; shift++; }
    while(fnorm < 1.0) { fnorm *= 2.0; shift--; }
    fnorm = fnorm - 1.0;

    // 計算有效數字（significand）的二進位形式（非浮點數）
    significand = fnorm * ((1LL<<significandbits) + 0.5f);

    // 取得帶偏移量的指數
    exp = shift + ((1<<(expbits-1)) - 1); // shift + 偏移量

    // 傳回最後的答案
    return (sign<<(bits-1)) | (exp<<(bits-expbits-1)) | significand;
}

long double unpack754(uint64_t i, unsigned bits, unsigned expbits)
{
    long double result;
    long long shift;
    unsigned bias;

    // -1 是扣掉 sign bit
    unsigned significandbits = bits - expbits - 1;

    if (i == 0) return 0.0;

    // 取出有效數字
    result = (i&((1LL<<significandbits)-1)); // 遮罩
    result /= (1LL<<significandbits); // 轉換回浮點數
    result += 1.0f; // 把 1 加回來

    // 處理指數
    bias = (1<<(expbits-1)) - 1;
    shift = ((i>>significandbits)&((1LL<<expbits)-1)) - bias;
    while(shift > 0) { result *= 2.0; shift--; }
    while(shift < 0) { result /= 2.0; shift++; }

    // 加上正負號
    result *= (i>>(bits-1))&1? -1.0: 1.0;

    return result;
}
```

我在最上面放了一些方便的 macro（巨集），用來封裝與解封裝 32-bit（可能是 `float`）與 64-bit（可能是 `double`）的數字，不過你也可以直接呼叫 `pack754()` 函式，告訴它要編碼 `bits` 個位元的資料（其中 `expbits` 個位元要保留給正規化數值的指數）。

這裡是使用範例：

```c
#include <stdio.h>
#include <stdint.h> // 定義 uintN_t 型別
#include <inttypes.h> // 定義 PRIx 巨集

int main(void)
{
    float f = 3.1415926, f2;
    double d = 3.14159265358979323, d2;
    uint32_t fi;
    uint64_t di;

    fi = pack754_32(f);
    f2 = unpack754_32(fi);

    di = pack754_64(d);
    d2 = unpack754_64(di);

    printf("float before : %.7f\n", f);
    printf("float encoded: 0x%08" PRIx32 "\n", fi);
    printf("float after  : %.7f\n\n", f2);

    printf("double before : %.20lf\n", d);
    printf("double encoded: 0x%016" PRIx64 "\n", di);
    printf("double after  : %.20lf\n", d2);

    return 0;
}
```

上面的程式碼會產生下列的輸出：

```
float before : 3.1415925
float encoded: 0x40490FDA
float after  : 3.1415925

double before : 3.14159265358979311600
double encoded: 0x400921FB54442D18
double after  : 3.14159265358979311600
```

你可能會有的另一個問題是，該如何封裝 `struct` 呢？

很不幸地，編譯器可以在 `struct` 中到處填入 padding（填充位元組），這表示你無法用可移植的方式將整個 `struct` 一次透過網路送出。（你不會聽「不能這樣做」、「不能那樣做」聽到煩了嗎？抱歉！引述一個朋友的話：「只要出了什麼錯，我都會怪給 Microsoft。」這次固然可能不是 Microsoft 的錯，不過我朋友說的完全是事實。）

回到這邊，透過網路送出 `struct` 的最好方式是將每個欄位獨立封裝，並接著在它們抵達另一端時，將它們解封裝到 `struct`。

你正在想，這樣要做很多事情。

是的，的確是。你能做的一件事情是寫個輔助函式來幫你封裝資料，這很好玩！真的！

在 Kernighan 與 Pike 著作的 [*The Practice of Programming*](https://beej.us/guide/url/tpop) 這本書，他們實作類似 `printf()` 的函式，名為 `pack()` 與 `unpack()`，可以完全做到這件事。我想要連結到這些函式，但是這些函式顯然沒有跟書中其它的原始碼一起放在網路上。

（*The Practice of Programming* 是值得閱讀的好書。每次我推薦它，宙斯就會拯救一隻小貓。）

此時，我要留個指引（pointer），它指向一個 [Protocol Buffers 的 C 語言實作](https://github.com/protobuf-c/protobuf-c)，我從來沒有用過，可是看起來相當不錯。Python 與 Perl 程式設計師會想要看看他們語言裡的 `pack()` 與 `unpack()` 函式，用來完成同樣的事情。而 Java 有一個超大的 Serializable interface，也可以用類似的方式使用。

不過，如果你想要用 C 寫自己的封裝工具，K&P 的技巧是使用變動參數列（variable argument list），用類似 `printf()` 的函式建立封包。[這是我根據它自己編寫的版本](https://beej.us/guide/bgnet/source/examples/pack2.c)，希望能足以幫助你瞭解這樣的東西是如何運作的。

（這段程式碼用到了上面的 `pack754()` 函式。`packi*()` 函式的運作方式類似大家熟悉的 `htons()` 家族，只是它們是封裝到一個 `char` 陣列（array），而不是另一個整數。）

{% code lineNumbers="true" %}
```c
#include <stdio.h>
#include <ctype.h>
#include <stdarg.h>
#include <string.h>

/*
** packi16() -- 將 16-bit 的 int 存入 char 緩衝區（類似 htons()）
*/
void packi16(unsigned char *buf, unsigned int i)
{
    *buf++ = i>>8; *buf++ = i;
}

/*
** packi32() -- 將 32-bit 的 int 存入 char 緩衝區（類似 htonl()）
*/
void packi32(unsigned char *buf, unsigned long int i)
{
    *buf++ = i>>24; *buf++ = i>>16;
    *buf++ = i>>8;  *buf++ = i;
}

/*
** packi64() -- 將 64-bit 的 int 存入 char 緩衝區（類似 htonl()）
*/
void packi64(unsigned char *buf, unsigned long long int i)
{
    *buf++ = i>>56; *buf++ = i>>48;
    *buf++ = i>>40; *buf++ = i>>32;
    *buf++ = i>>24; *buf++ = i>>16;
    *buf++ = i>>8;  *buf++ = i;
}

/*
** unpacki16() -- 從 char 緩衝區取出 16-bit 的 int（類似
**                ntohs()）
*/
int unpacki16(unsigned char *buf)
{
    unsigned int i2 = ((unsigned int)buf[0]<<8) | buf[1];
    int i;

    // 將無號數轉換為有號數
    if (i2 <= 0x7fffu) { i = i2; }
    else { i = -1 - (unsigned int)(0xffffu - i2); }

    return i;
}

/*
** unpacku16() -- 從 char 緩衝區取出 16-bit 的 unsigned（類似
**                ntohs()）
*/
unsigned int unpacku16(unsigned char *buf)
{
    return ((unsigned int)buf[0]<<8) | buf[1];
}

/*
** unpacki32() -- 從 char 緩衝區取出 32-bit 的 int（類似
**                ntohl()）
*/
long int unpacki32(unsigned char *buf)
{
    unsigned long int i2 = ((unsigned long int)buf[0]<<24) |
                           ((unsigned long int)buf[1]<<16) |
                           ((unsigned long int)buf[2]<<8)  |
                           buf[3];
    long int i;

    // 將無號數轉換為有號數
    if (i2 <= 0x7fffffffu) { i = i2; }
    else { i = -1 - (long int)(0xffffffffu - i2); }

    return i;
}

/*
** unpacku32() -- 從 char 緩衝區取出 32-bit 的 unsigned（類似
**                ntohl()）
*/
unsigned long int unpacku32(unsigned char *buf)
{
    return ((unsigned long int)buf[0]<<24) |
           ((unsigned long int)buf[1]<<16) |
           ((unsigned long int)buf[2]<<8)  |
           buf[3];
}

/*
** unpacki64() -- 從 char 緩衝區取出 64-bit 的 int（類似
**                ntohl()）
*/
long long int unpacki64(unsigned char *buf)
{
    unsigned long long int i2 =
        ((unsigned long long int)buf[0]<<56) |
        ((unsigned long long int)buf[1]<<48) |
        ((unsigned long long int)buf[2]<<40) |
        ((unsigned long long int)buf[3]<<32) |
        ((unsigned long long int)buf[4]<<24) |
        ((unsigned long long int)buf[5]<<16) |
        ((unsigned long long int)buf[6]<<8)  |
        buf[7];
    long long int i;

    // 將無號數轉換為有號數
    if (i2 <= 0x7fffffffffffffffu) { i = i2; }
    else { i = -1 -(long long int)(0xffffffffffffffffu - i2); }

    return i;
}

/*
** unpacku64() -- 從 char 緩衝區取出 64-bit 的 unsigned（類似
**                ntohl()）
*/
unsigned long long int unpacku64(unsigned char *buf)
{
    return ((unsigned long long int)buf[0]<<56) |
           ((unsigned long long int)buf[1]<<48) |
           ((unsigned long long int)buf[2]<<40) |
           ((unsigned long long int)buf[3]<<32) |
           ((unsigned long long int)buf[4]<<24) |
           ((unsigned long long int)buf[5]<<16) |
           ((unsigned long long int)buf[6]<<8)  |
           buf[7];
}

/*
** pack() -- 依照 format 字串，將資料存入緩衝區
**
**   位數 |有號   無號     浮點   字串
**   -----+----------------------------------
**      8 |   c        C
**     16 |   h        H         f
**     32 |   l        L         d
**     64 |   q        Q         g
**      - |                               s
**
**  （字串前面會自動加上 16-bit 無號長度）
*/

unsigned int pack(unsigned char *buf, char *format, ...)
{
    va_list ap;

    signed char c;              // 8-bit
    unsigned char C;

    int h;                      // 16-bit
    unsigned int H;

    long int l;                 // 32-bit
    unsigned long int L;

    long long int q;            // 64-bit
    unsigned long long int Q;

    float f;                    // 浮點數
    double d;
    long double g;
    unsigned long long int fhold;

    char *s;                    // 字串
    unsigned int len;

    unsigned int size = 0;

    va_start(ap, format);

    for(; *format != '\0'; format++) {
        switch(*format) {
        case 'c': // 8-bit
            size += 1;
            c = (signed char)va_arg(ap, int); // 已被提升（promoted）
            *buf++ = c;
            break;

        case 'C': // 8-bit 無號
            size += 1;
            C = (unsigned char)va_arg(ap, unsigned int); // 已被提升（promoted）
            *buf++ = C;
            break;

        case 'h': // 16-bit
            size += 2;
            h = va_arg(ap, int);
            packi16(buf, h);
            buf += 2;
            break;

        case 'H': // 16-bit 無號
            size += 2;
            H = va_arg(ap, unsigned int);
            packi16(buf, H);
            buf += 2;
            break;

        case 'l': // 32-bit
            size += 4;
            l = va_arg(ap, long int);
            packi32(buf, l);
            buf += 4;
            break;

        case 'L': // 32-bit 無號
            size += 4;
            L = va_arg(ap, unsigned long int);
            packi32(buf, L);
            buf += 4;
            break;

        case 'q': // 64-bit
            size += 8;
            q = va_arg(ap, long long int);
            packi64(buf, q);
            buf += 8;
            break;

        case 'Q': // 64-bit 無號
            size += 8;
            Q = va_arg(ap, unsigned long long int);
            packi64(buf, Q);
            buf += 8;
            break;

        case 'f': // 16-bit 浮點數
            size += 2;
            f = (float)va_arg(ap, double); // 已被提升（promoted）
            fhold = pack754_16(f); // 轉換為 IEEE 754
            packi16(buf, fhold);
            buf += 2;
            break;

        case 'd': // 32-bit 浮點數
            size += 4;
            d = va_arg(ap, double);
            fhold = pack754_32(d); // 轉換為 IEEE 754
            packi32(buf, fhold);
            buf += 4;
            break;

        case 'g': // 64-bit 浮點數
            size += 8;
            g = va_arg(ap, long double);
            fhold = pack754_64(g); // 轉換為 IEEE 754
            packi64(buf, fhold);
            buf += 8;
            break;

        case 's': // 字串
            s = va_arg(ap, char*);
            len = strlen(s);
            size += len + 2;
            packi16(buf, len);
            buf += 2;
            memcpy(buf, s, len);
            buf += len;
            break;
        }
    }

    va_end(ap);

    return size;
}

/*
** unpack() -- 依照 format 字串，將資料從
**             緩衝區取出
**
**   位數 |有號   無號     浮點   字串
**   -----+----------------------------------
**      8 |   c        C
**     16 |   h        H         f
**     32 |   l        L         d
**     64 |   q        Q         g
**      - |                               s
**
**  （字串會依照儲存的長度取出，不過可以在 's' 前面
**  加上最大長度）
*/
void unpack(unsigned char *buf, char *format, ...)
{
    va_list ap;

    signed char *c;              // 8-bit
    unsigned char *C;

    int *h;                      // 16-bit
    unsigned int *H;

    long int *l;                 // 32-bit
    unsigned long int *L;

    long long int *q;            // 64-bit
    unsigned long long int *Q;

    float *f;                    // 浮點數
    double *d;
    long double *g;
    unsigned long long int fhold;

    char *s;
    unsigned int len, maxstrlen=0, count;

    va_start(ap, format);

    for(; *format != '\0'; format++) {
        switch(*format) {
        case 'c': // 8-bit
            c = va_arg(ap, signed char*);
            if (*buf <= 0x7f) { *c = *buf;} // 還原正負號
            else { *c = -1 - (unsigned char)(0xffu - *buf); }
            buf++;
            break;

        case 'C': // 8-bit 無號
            C = va_arg(ap, unsigned char*);
            *C = *buf++;
            break;

        case 'h': // 16-bit
            h = va_arg(ap, int*);
            *h = unpacki16(buf);
            buf += 2;
            break;

        case 'H': // 16-bit 無號
            H = va_arg(ap, unsigned int*);
            *H = unpacku16(buf);
            buf += 2;
            break;

        case 'l': // 32-bit
            l = va_arg(ap, long int*);
            *l = unpacki32(buf);
            buf += 4;
            break;

        case 'L': // 32-bit 無號
            L = va_arg(ap, unsigned long int*);
            *L = unpacku32(buf);
            buf += 4;
            break;

        case 'q': // 64-bit
            q = va_arg(ap, long long int*);
            *q = unpacki64(buf);
            buf += 8;
            break;

        case 'Q': // 64-bit 無號
            Q = va_arg(ap, unsigned long long int*);
            *Q = unpacku64(buf);
            buf += 8;
            break;

        case 'f': // 浮點數
            f = va_arg(ap, float*);
            fhold = unpacku16(buf);
            *f = unpack754_16(fhold);
            buf += 2;
            break;

        case 'd': // 32-bit 浮點數
            d = va_arg(ap, double*);
            fhold = unpacku32(buf);
            *d = unpack754_32(fhold);
            buf += 4;
            break;

        case 'g': // 64-bit 浮點數
            g = va_arg(ap, long double*);
            fhold = unpacku64(buf);
            *g = unpack754_64(fhold);
            buf += 8;
            break;

        case 's': // 字串
            s = va_arg(ap, char*);
            len = unpacku16(buf);
            buf += 2;
            if (maxstrlen > 0 && len > maxstrlen)
                count = maxstrlen - 1;
            else
                count = len;
            memcpy(s, buf, count);
            s[count] = '\0';
            buf += len;
            break;

        default:
            if (isdigit(*format)) { // 記錄字串的最大長度
                maxstrlen = maxstrlen * 10 + (*format-'0');
            }
        }

        if (!isdigit(*format)) maxstrlen = 0;
    }

    va_end(ap);
}
```
{% endcode %}

而[這裡是上述程式碼的示範程式](https://beej.us/guide/bgnet/source/examples/pack2.c)，它會將一些資料封裝到 `buf`，再解封裝到變數中。要注意的是，當你用字串參數（format specifier「`s`」）呼叫 `unpack()` 時，最好在它前面加上最大長度，以避免緩衝區溢位（buffer overrun），例如：「`96s`」。解封裝來自網路的資料時要小心－惡意的使用者可能會送出精心設計的壞封包，企圖攻擊你的系統！

```c
#include <stdio.h>
#include <stdint.h>
#include <inttypes.h>

// 如果你有 C23 編譯器
#if __STDC_VERSION__ >= 202311L
#include <stdfloat.h>
#else
// 否則就自己定義。
// 不同架構會有所不同！不過你的大概是：
typedef float float32_t;
typedef double float64_t;
#endif

int main(void)
{
    uint8_t buf[1024];
    int8_t magic;
    int16_t monkeycount;
    int32_t altitude;
    float32_t absurdityfactor;
    char *s = "Great unmitigated Zot!  You've found the Runestaff!";
    char s2[96];
    int16_t packetsize, ps2;

    packetsize = pack(buf, "chhlsf", (int8_t)'B', (int16_t)0,
            (int16_t)37, (int32_t)-5, s, (float32_t)-3490.6677);
    packi16(buf+1, packetsize); // 存入封包大小，純粹好玩

    printf("packet is %" PRId32 " bytes\n", packetsize);

    unpack(buf, "chhl96sf", &magic, &ps2, &monkeycount, &altitude,
            s2, &absurdityfactor);

    printf("'%c' %" PRId32" %" PRId16 " %" PRId32
            " \"%s\" %f\n", magic, ps2, monkeycount,
            altitude, s2, absurdityfactor);
}
```

不管你是自己寫的程式，或者用別人的程式碼，為了控制 bugs，有一組通用的資料封裝函式是個好主意，而不是每次都手動封裝每個 bit（位元）。

封裝資料時，使用哪種格式會比較好呢？

好問題，很幸運地，[RFC 4506](https://tools.ietf.org/html/rfc4506)，也就是 External Data Representation Standard（外部資料表示標準），已經定義了一堆各類型的二進位格式，如：浮點數型別、整數型別、陣列、原始資料等。如果你打算自己寫程式來封裝資料，我建議要符合標準，不過你沒有義務一定要遵守。封包警察（Packet Police）沒有守在你家門外，至少，我*認為*沒有。

無論如何，在你送出資料以前，用某種方法將資料編碼是正確的做事方法。
