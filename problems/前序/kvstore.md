
# 手把手𤆬你實作 storage engine


進前佇 [刷題攻略登上榜首](https://mp.weixin.qq.com/s/wZRTrA9Rbvgq1yEkSw4vfQ) 這篇文章中講過，Carl 毋但寫了刷題攻略，猶寫了真濟優秀的 open source 專案。

佇知識星球內底也有真濟夥伴問我有關專案的選擇，**相信若是是 C++ back end 開發路線的話，基本攏會去做 WebServer server**。

我佇 [知識星球](https://programmercarl.com/other/kstar.html) 予夥伴答疑，包括看了遮濟履歷，**發現 WebServer 這个專案是真正濟，有淡薄仔傷常見矣**。

所以今仔日我共家己捌開發的 KV storage engine 共逐家介紹一下，逐家會當提去當做家己的專案經驗。

**相信干焦是做 back end 的同學應該攏愛熟似 NoSQL database Redis 吧，按呢應該知影 Redis 的 storage engine 是 skip list 實作的**。

這馬真濟雲端服務商提供的雲端 database，伊的底層攏是用了 Facebook open source 的 RocksDB，而 RocksDB 的底層是 Google open source 的 LevelDB，**而 LevelDB 的核心實作也是 skip list**。

所以逐家應該知影 skip list 的應用有偌爾仔廣泛矣。

按呢是按怎這个專案非常適合逐家用來做家己的專案經驗呢？

若是你是 back end 開發的話，你佇履歷頂面一定會寫熟似抑是了解 Redis 吧，按呢會當進一步介紹一下家己的專案用 skip list 實作了 Redis 核心引擎。

面試官一定會非常感興趣的，然後你就會當佮面試官侃侃而談你是按怎用 skip list 實作這个 KV storage engine 的。

**瞬間格調就懸矣，敢有！**

我佇 18 年的時陣，用 skip list 實作了一个輕量級 KV storage engine，程式碼也寫了非常規範，熟似我的錄友應該知影，我的程式碼嚴格按照 Google C++ style 來的。

因為當時我是想欲共這个專案國際化的，comment 佮 README 攏是英文的，毋過最近我共這个專案閣翻譯做中文矣，方便逐家理解。

予逐家先隨意看一段程式碼，我佇 comment 中其實就已經咧講解 skip list 的執行原理矣。程式碼使用了 C++ template 程式設計，按呢 interface 支援任意 type 的 data（包括家己自訂的 class）

![](../../pics/algo/20221104121454.png)

專案網址：**https://github.com/youngyangyang04/Skiplist-CPP**

這个專案中的程式碼品質是非常懸的，無論是 C++ 特性的運用，抑是程式碼風格攏是絕對提會出手的！

好矣，自誇完畢，然後共逐家正式介紹一下這个專案

## KV storage engine

本專案就是根據 skip list 實作的輕量級 key-value 型 storage engine，使用 C++ 實作。支援插入 data、刪除 data、查詢 data、data 展示、data 寫入磁碟、檔案載入 data，以及 database 大細顯示。

佇隨機讀寫情況下，該專案每秒可處理寫入請求數（QPS）：24.39w，每秒可處理讀取請求數（QPS）：18.41w

## 專案展示

![](../../pics/algo/20221104121509.png)

檔案功能：

* `main.cpp` 包含 `skiplist.h` 使用 skip list 進行 data 操作
* `skiplist.h` skip list 核心實作
* `README.md` 中文介紹
* `README-en.md` 英文介紹
* `bin` 產生 executable file directory
* `makefile` compile script
* `store` data 寫入磁碟的檔案存放佇這个 data 夾
* `stress_test_start.sh` stress test script
* `LICENSE` 使用 protocol


## 提供介面

* `insertElement`（插入 data）
* `deleteElement`（刪除 data）
* `searchElement`（查詢 data）
* `displayList`（展示已存 data）
* `dumpFile`（data 寫入磁碟）
* `loadFile`（檔案載入 data）
* `size`（return data 規模）

## storage engine data 表現

### 插入操作

skip list 樹懸：18

採用隨機插入 data 測試：


|插入 data 規模（萬筆） |耗時（秒） |
|---|---|
|10 |0.316763 |
|50 |1.86778 |
|100 |4.10648 |


每秒可處理寫入請求數（QPS）：24.39w

### 取 data 操作

|取 data 規模（萬筆） |耗時（秒） |
|---|---|
|10|0.47148 |10|
|50|2.56373 |50|
|100|5.43204 |100|

每秒可處理讀取請求數（QPS）：18.41w

## 專案執行方式

```
make            // complie demo main.cpp
./bin/main      // run
```

執行螢幕截圖：（其中展示了插入 data，刪除 data，展示 data 等等功能）

![](../../pics/algo/20221104121525.png)

若是想欲家己寫程式使用這个 KV storage engine，干焦需要佇你的 CPP 檔案中 `#include "skiplist.h"` 著會使矣。

會當執行像下跤按呢 script 測試 KV storage engine 的效能（當然你會當根據家己的需求進行修改）

```
sh stress_test_start.sh
```

專案網址：**https://github.com/youngyangyang04/Skiplist-CPP**

**逐家免費使用的同時，莫袂記得予个 star、fork，支持一下！** 錄友若是最後提著 offer 矣，也莫袂記得佮我報个喜喔。
