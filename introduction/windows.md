# 1.5. Windows 程式設計師該注意的事

本文以前寫到這裡時，我都會稍微數落一下 Windows，純粹是因為我不太喜歡它。不過後來 Windows 跟 Microsoft（這家公司）進步了很多。Windows 10 搭配 WSL（見下文）其實是個挺不錯的作業系統，沒什麼好抱怨的。

好吧，還是有一點。舉例來說，我（在 2025 年）寫這段話時，用的是一台 2015 年的筆電，它以前跑的是 Windows 10。後來它變得太慢，我就裝了 Linux，從那時候一直用到現在。

可是現在我們有了 Windows 11，它需要的硬體顯然比 Windows 10 更強。我不喜歡這樣。作業系統應該盡可能不要打擾人，也不該逼你花更多的錢。多出來的 CPU 效能應該留給應用程式，而不是作業系統！此外，Microsoft 知道你想要什麼，而你想要的就是更多廣告！對吧？就在你的作業系統裡面！你是不是一直覺得少了這個？現在用 Windows 11 就有了。

所以……我還是鼓勵你來試試 [Linux](https://www.linux.com/)、[BSD](https://bsd.org/)、[illumos](https://www.illumos.org/)，或其它任何一種 Unix 系統，而不是 Windows。

咦，我怎麼又站上台演講了？

不過人們各有所好，而 Windows 的使用者也會樂於知道，這份文件的內容大致上都能用在 Windows，只是需要改變一點程式碼而已。

有一樣東西你應該認真考慮，就是 [Windows Subsystem for Linux（WSL，適用於 Linux 的 Windows 子系統）](https://learn.microsoft.com/en-us/windows/wsl/)。基本上，它可以讓你在 Windows 10 上安裝一個類似 Linux 虛擬機器的東西。這樣你的環境絕對沒問題，而且可以原封不動地編譯並執行這些程式。

你也可以安裝 [Cygwin](https://cygwin.com/)，這是讓 Windows 平台使用的 Unix 工具集。我曾聽過小道消息說，這樣就能讓這些程式全部不經過修改就能編譯，不過我從來沒有試過。

不過有些人可能想要用純 Windows 的方法來做。只能說你很有勇氣，而你所要做的事就是：立刻去弄個 Unix！喔，不是，我開玩笑的。這些日子以來，大家可是認為我對 Windows 比較友善了……

好啦好啦，我繼續講正事。

你所要做的事情就是：首先，忽略我在本文中提過的幾乎所有系統 header（標頭檔），改為 include（引用）：

```c
#include <winsock2.h>
#include <ws2tcpip.h>
```

`winsock2` 是「新」版（大約 1994 年）的 Windows socket 函式庫。

不幸的是，如果你 include 了 `windows.h`，它會自動把舊的 `winsock.h`（第 1 版）標頭檔也拉進來，而它會跟 `winsock2.h` 衝突！真好玩。

所以如果你必須 include `windows.h`，就需要定義一個 macro（巨集），讓它*不要*引用舊的標頭檔：

```c
#define WIN32_LEAN_AND_MEAN  // 先寫這行……

#include <windows.h>         // 現在就可以引用它了。
#include <winsock2.h>        // 還有這個。
```

等等！在你用 socket 函式庫做任何事情之前，必須要先呼叫 `WSAStartup()`。你要把想用的 Winsock 版本（例如 2.2 版）傳給這個函式，然後檢查結果，確定該版本可以使用。

程式碼看起來像這樣：

```c
#include <winsock2.h>

{
    WSADATA wsaData;

    if (WSAStartup(MAKEWORD(2, 2), &wsaData) != 0) {
        fprintf(stderr, "WSAStartup failed.\n");
        exit(1);
    }

    if (LOBYTE(wsaData.wVersion) != 2 ||
        HIBYTE(wsaData.wVersion) != 2)
    {
        fprintf(stderr,"Version 2.2 of Winsock not available.\n");
        WSACleanup();
        exit(2);
    }
```

注意到裡面呼叫了 `WSACleanup()`。當你用完 Winsock 函式庫時，就需要呼叫它。

你也必須告訴編譯器要連結 Winsock 函式庫，在 Winsock 2 稱為 `ws2_32.lib`。在 VC++ 底下，可以透過 `Project`（專案）選單的 `Settings...`（設定）來做。按下 `Link` 標籤，並找到標題為「Object/library modules」的欄位，新增「ws2_32.lib」（或者你想要用的函式庫）到清單中。

至少我是這樣聽說的。

只要你做好這些工作，本文其餘的範例應該大致上都能使用，只有少部分例外。首先，你不能用 `close()` 關閉 socket，你要用 `closesocket()` 來取代。而且 `select()` 只能用在 socket descriptor 上，不能用在 file descriptor（像 `stdin` 的值就是 `0`）。

還有一個你能用的 socket 類別（class），叫做 [`CSocket`](https://learn.microsoft.com/en-us/cpp/mfc/reference/csocket-class?view=msvc-170)，細節請查詢你的編譯器使用手冊。

要取得更多關於 Winsock 的資訊，[請參考 Microsoft 的官方網頁](https://learn.microsoft.com/en-us/windows/win32/winsock/windows-sockets-start-page-2)。

最後，我聽說 Windows 沒有 `fork()` system call，不巧的是，我在一些範例中會用到。你可能需要連結 POSIX 函式庫之類的才能讓程式動起來，或許你也可以用 `CreateProcess()` 來取代。`fork()` 不需要參數，但是 `CreateProcess()` 卻需要大約 480 億個參數。如果你應付不來，`CreateThread()` 會稍微比較容易消化一點……不過多執行緒（multithreading）的討論則不在本文件的範疇中。我能講的就這麼多，你要體諒！

最後的最後，Steven Mitchell 已經將[許多範例移植](https://www.tallyhawk.net/WinsockExamples/)到 Winsock 了，去看看吧。
