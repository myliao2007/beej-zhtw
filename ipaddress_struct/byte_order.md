# 3.2. Byte Order（位元組順序）

奉王國之命！世上應有兩種 byte ordering，從今以後分別稱為「遜咖」與「帥氣」！

開玩笑的，不過其中一個真的比另一個好 `:-)`

這件事真的很難開口，所以我就直說了：你的電腦可能一直都背著你用相反的順序來儲存 bytes。我知道！沒有人想要當那個告訴你的人。

事情是這樣的，Internet 世界的每個人大致上都同意，如果你想要表示兩個 bytes 的十六進位數字，比如說 `b34f`，你就會用兩個連續的 bytes 來儲存：先是 `b3`，接著是 `4f`。這很合理，而且 [Wilford Brimley](https://en.wikipedia.org/wiki/Wilford_Brimley) 也會跟你說，這麼做是對的。由於這個數字是先儲存比較大的那一端（big end），所以稱為 *Big-Endian*。

不幸的是，世界上有*少數*電腦，也就是所有使用 Intel 或 Intel 相容處理器的電腦，會將 bytes 反過來儲存，所以 `b34f` 存在記憶體中就會是連續的 bytes：`4f` 後面接著 `b3`。這樣的儲存方式稱為 *Little-Endian*。

不過，請等等。我還沒解釋名詞哩！

比較合理的 *Big-Endian* 又稱為 *Network Byte Order*，因為這是我們搞網路的人喜歡的順序。

你的電腦會以 *Host Byte Order* 儲存數字，如果是 Intel 80x86，Host Byte Order 是 Little-Endian；若是 Motorola 68k，則 Host Byte Order 是 Big-Endian；若是 PowerPC，Host Byte Order 就是……嗯，這要看你的 PowerPC 而定。

很多時候，當你在打造封包或填寫資料結構時，你需要確認兩個 bytes 與四個 bytes 的數值都是 Network Byte Order。只是如果你不知道本機的 Host Byte Order，那該怎麼做呢？

好消息是，我們可以直接假設，Host Byte Order 就是不對的，然後每次都用函式將值轉換為 Network Byte Order。如果有必要，函式會發動魔法般的轉換，而這個方式會讓你的程式碼能更方便地移植到不同 endian 的機器。

好的，你可以轉換兩種型別的數值：`short`（兩個 bytes）與 `long`（四個 bytes）。這些函式也可以用在 `unsigned` 的變數上。比如說，你想要將 `short` 從 Host Byte Order 轉換為 Network Byte Order。先寫代表「host」的「h」，接著寫「to」，然後是代表「network」的「n」，以及代表「short」的「s」：h-to-n-s，也就是 `htons()`（讀做：「Host to Network Short」）。

這真是太簡單了……

你可以用任何你想要的方式來組合「n」、「h」、「s」與「l」，不過別用太蠢的組合。比如：*沒有* `stolh()`（「Short to Long Host」）這樣的函式－至少這場派對裡沒有。不過有下面這些：

| 函式      | 說明                          |
| --------- | ----------------------------- |
| `htons()` | **h**ost **to** **n**etwork **s**hort |
| `htonl()` | **h**ost **to** **n**etwork **l**ong  |
| `ntohs()` | **n**etwork **to** **h**ost **s**hort |
| `ntohl()` | **n**etwork **to** **h**ost **l**ong  |

基本上，你需要在送出封包以前將數值轉換為 Network Byte Order，並在收到封包時將數值轉回 Host Byte Order。

socket API 沒有標準的 64-bit 版本，不過我會在 [`htons()` 的參考頁面](../man/htons-_htonl-_ntohs-_ntohl.md)談到其它的選擇。如果你想要處理浮點數，可以參考後面的 [Serialization](../advanced_tech/7serialization.md) 一節。

如果我沒特別強調的話，本文中的數值預設是視為 Host Byte Order。
