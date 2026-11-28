# graph theory 正式發佈！

錄友們！今天佮逐家正式宣布：逐家期盼已久的「程式碼隨想錄 graph theory」正式發佈矣。

**一年外來，日日夜夜，伏案 encoding、思考、寫作，就為著今仔日予錄友們一个交代**！

我知影錄友們佇咧等 graph theory 等傷久矣，其實我比逐家攏較著急。

![逐家一直攏佇咧催](../../pics/algo/20240613105618.png)

graph theory 完整版目前已經開放在程式碼隨想錄網站：programmercarl.com

**「程式碼隨想錄 graph theory」共分為五大 module**，共有三十一篇長文講解：

* depth-first search, DFS 佮 breadth-first search, BFS
* disjoint set
* minimum spanning tree, MST
* topological sort
* shortest path algorithm

![](../../pics/algo/20240613104436.png)

**耗時一年之久，程式碼隨想錄 graph theory 總算面世矣**!

一年前 2023 年的 3 月份我拄仔更新完[程式碼隨想錄 algorithm 公開課](https://mp.weixin.qq.com/s/xsKjrnB4GyWApm4BYxshvg)，這是我親自錄製的 140 期 algorithm 影片講解，目前口碑極佳。

錄完公開課了後，我就開始籌劃更新 graph theory 內容矣，無奈 graph theory 內容真正誠龐大。

有關 graph theory 章節，**會當講是程式碼隨想錄所有章節內底畫尪仔數量上濟、工程量上大的一个章節**，規个 graph theory 畫尪仔就 400 外幅。

隨便截一寡圖，逐家感受一下：

![](../../pics/algo/20240613104703.png)

![](../../pics/algo/20240613104824.png)

![](../../pics/algo/20240613104852.png)

![](../../pics/algo/20240613104926.png)

![](../../pics/algo/20240613105007.png)

![](../../pics/algo/20240613105030.png)

![](../../pics/algo/20240613105106.png)

![](../../pics/algo/20240613105143.png)

具體內容，逐家會當去程式碼隨想錄網站（programmercarl.com）去看看，誠精彩！

期間有誠濟錄友佇咧催：**卡哥按怎無更新 graph theory 呢？卡哥敢是無打算更新 graph theory 矣**？等等

逐擺我攏愛去解釋一番。

若是我想要緊出 graph theory 章節，會當誠緊！

**毋過我無愛做降低程式碼隨想錄整體品質佮口碑的代誌**。

所以有關這馬發佈的「程式碼隨想錄 graph theory」，我會當誠自信講，**這是市面上逐家會當看著的，上全、上細緻的 graph theory algorithm 教學**。

**我佇寫作的時陣無閃開任何地雷區，完全拄雷排雷，然後予逐家舒舒服服行過去**。

啥物是地雷區？

誠濟知識點，逐家去看 data 的時陣會發現是無講解的抑是一筆帶過，因為這種地雷區知識點誠僫講清楚抑是需要開大量的時間去講明白。

一寡知識點是按呢：**家己一旦捌了就知影是彼回事，毋過欲寫出來、欲予別人講清楚，是誠僫的一件代誌**。

遮的知識點仝款是地雷區，就是逐家佇看教學抑是 algorithm 講解的時陣，作者避而不談的部分。

例如：DFS 為啥物有兩種寫法，仝款的 BFS 為啥物有一種寫法 timeout 矣，bellman_ford 為啥物愛鬆弛 n - 1 擺，negative cycle 對 shortest path 求解的影響等等。

這一點逐家佇閱讀程式碼隨想錄 graph theory 的時陣，**會當感受著我對細節講解的掌握程度**。

## 為啥物欲出 graph theory

graph theory 是誠重要的章節，也是逐家求職筆試面試，無論是社會招聘抑是校園招聘，攏會考察的知識內容。

而且 graph theory 應用廣泛，佇逐家做專案開發的時陣，或多或少攏會用著 graph theory 相關知識。

例如：通訊網路（topological sort、shortest path algorithm）、社群網路（DFS、BFS）、路徑 optimization（shortest path algorithm）、任務排程（topological sort）、生物資訊學（基因為 node，edge）、遊戲開發（A* algorithm 等）等等

為著保質保量更新 graph theory，**市面上所有的 algorithm 書籍，我攏看過**！

**反覆確認思路正確性的同時，袂禁感嘆市面上 algorithm 書籍佇 graph theory 方面的「缺斤少兩」**。

大名鼎鼎的《algorithm 4》以 graph theory 內容詳細閣圖解濟而予逐家好評，

以 shortest path algorithm 為例，《algorithm 4》干焦講解了 Dijkstra algorithm（heap optimization）、SPFA（Bellman-Ford algorithm 根據 queue）佮 topological sort，

而 Dijkstra 樸素版、Bellman_ford 樸素版、bellman_ford 之單源有限 shortest path、Floyd-Warshall algorithm、A* algorithm 以及逐个 shortest path algorithm 的優劣，並無講解。

其他 algorithm 書籍閣較是對 graph theory 的誠濟知識點一筆帶過。

而佇程式碼隨想錄 graph theory 章節，**干焦是 shortest path algorithm 方面，我就詳細講解了下底內容**：

* dijkstra 樸素版
* dijkstra heap optimization 版
* Bellman_ford
* Bellman_ford queue optimization algorithm（又名 SPFA）
* bellman_ford algorithm 判斷 negative cycle
* bellman_ford 之單源有限 shortest path
* Floyd-Warshall algorithm 精講
* heuristic search：A* algorithm

**常見 shortest path algorithm，我攏無落下**。

而且逐家佇看誠濟 algorithm 書籍的時陣，是無程式設計題目配合練習的，按呢學習效果大打折扣；一寡書籍有程式設計題目配合練習，毋過知識點嚴重不全。

## 出題

我佇講解 graph theory 的時陣，上頭痛的就是揣題，佇 LeetCode 頂懸揣題總是揣無符合思路閣會當完整表達 algorithm 精髓的題目。

特別是 shortest path algorithm 相關的題目，例如 Bellman_ford 系列、Floyd、A* 等等總是揣無符合思路的題目。

所以我乾脆就家己出題吧，**這也是 KamaCoder（kamacoder.com）誕生的一个原因之一**。

**為著予逐家帶來極致的學習體驗，我佇誠濟細節頂懸攏落功夫**。

KamaCoder 專門予逐家準備了 ACM 輸入輸出模式，**graph theory 佇筆試閣有面試中，通常攏是以 ACM 模式來考察逐家**，而逐家習慣佇 LeetCode 刷題（核心程式碼模式），核心程式碼模式共 graph 的儲存佮輸出攏隱藏起來矣。

**graph theory 題目的輸入輸出相對其他章節的題目來講是上僫處理的**。

### 輸入的細節

graph theory 的輸入僫佇 graph 的儲存結構，**若是無練習過 adjacency list 佮 adjacency matrix，誠濟錄友是寫袂出來的**。

而 LeetCode 頂懸是直接予好現成的 data 結構，會當直接用，所以練習袂著 graph 的輸入，也練習袂著 adjacency list 佮 adjacency matrix。

ACM 輸入輸出模式是上考察候選人對程式碼細節掌握程度的。

若是熟練 ACM 模式，按呢核心程式碼模式基本無問題，毋過倒轉來就無一定矣。

### 輸出的細節

仝款，graph theory 的輸出也有細節，例如求 node 1 到 node 5 的所有 path，輸出可能是：

```
1 2 4 5
1 3 5
```

表示有兩條路會當到 node 5，按呢儲存這个結果需要 two-dimensional（2D）array，最後才閣做伙輸出，LeetCode 是直接 return array 就好矣，毋過 ACM 模式要求咱家己輸出，遮就有細節矣。

就提干焦輸出一行 data，輸出 `1 2 4 5` 來講，

誠濟錄友程式碼可能直接就按呢寫矣：

```CPP
for (int i = 0 ; i < result.size(); i++) {
    cout << result[i] << " ";
}
```

按呢寫輸出的結果是 `1 2 4 5 `，發現結果是著的，一提交，發現 OJ return 格式 bug 抑是結果 bug。

若是無練習過這種輸出方式的錄友，就開始懷疑矣，這結果一模一樣的，按怎就毋著，我佇 LeetCode 頂懸提交攏是著的！

**逐家愛注意，5 後壁欲愛有空白無**！

頂懸這段程式碼輸出，5 後壁是有加上空白的，若是評測機判斷結果的長度，標準答案 `1 2 4 5` 長度是 7，而頂懸程式碼輸出的長度是 8，真明顯就是毋著的。

所以正確的寫法應該是：

```CPP
for (int i = 0 ; i < result.size() - 1; i++) {
    cout << result[i] << " ";
}
cout << result[result.size() - 1];
```

按呢寫，最後一个 element 後壁就無空白矣。

這是誠濟錄友定定疏忽的，也是逐家刷習慣了 LeetCode（核心程式碼模式）根本袂注意著的細節。

**仝款佇工程開發中，遮的細節攏是影響系統穩定運行的因素之一**。

**ACM 模式除了考驗 algorithm 思路，也考驗逐家對程式碼的掌握力度**，而核心程式碼模式干焦注重 algorithm 的解題思路，所以輸入輸出遮的就省略掉矣。

## 情懷

逐家會當發現，**這馬用心予逐家更新硬核閣免費 data 的部落客已經無濟矣**。

這一年的空閒時間，若是我用來打磨付費課程抑是付費專案，抑是乾脆共 graph theory 做成付費專欄，加上這馬的影響力，一定會當「狠狠趁一筆」。

對我來講，有一寡錢會當趁，有一寡錢毋趁。

若是持續關注程式碼隨想錄的錄友會當發現：程式碼隨想錄毋但是優質題解佮影片免費，閣有 [ACM template 配套 25 題](https://mp.weixin.qq.com/s/ai_Br_jSayeV2ELIYvnMYQ)、[設計模式精講配套 23 題](https://mp.weixin.qq.com/s/Wmu8jW4ezCi4CQ0uT9v9iA)、[逐禮拜舉辦大型企業筆試真題（製作真題是十分費時的）](https://mp.weixin.qq.com/s/ULTehoK4GbdbQIdauKYt1Q)，遮的攏是免費優質資源。

**佇付費佮免費之間，我一直攏佇咧拍拚揣平衡**。

誠濟錄友之所以付費加入[知識星球](https://mp.weixin.qq.com/s/65Vrq6avJkuTqofnz361Rw)抑是[algorithm 訓練營](https://mp.weixin.qq.com/s/vkbcihvdNvBu1W4-bExoXA)，也是因為看遮的免費資源想欲支持我一下。

「不忘初心」，講出來誠簡單，**毋過真正會當隨著歲月的流淌堅持初心，是誠誠僫的代誌**。

**誘惑傷濟！有惰性的誘惑，有利益的誘惑**。

正如我進前講的：「程式碼隨想錄」這五个字，我是會用一生去經營。

**免費硬核的 algorithm 內容是程式碼隨想錄的立身之本**，也是逐家為啥物學 algorithm、學程式設計首選程式碼隨想錄的根本所在。

當逐家透過程式碼隨想錄提升程式設計佮 algorithm 能力，考著研究所抑是揣著好工課的時陣，對我來講已經是誠幸福的代誌：

![對筆試幫助大](../../pics/algo/20230914172536.png)

![華為 OD 倚滿分](../../pics/algo/20230914172607.png)

![研究所複試](../../pics/algo/20240621103130.png)

![紅包感謝程式碼隨想錄 366](../../pics/algo/20231123151310.png)

![上岸亞馬遜](../../pics/algo/20240206174151.png)

![](../../pics/algo/20220718094112.png)

![](../../pics/algo/20220718094332.png)

至此 **graph theory 內容已經完全免費開放在程式碼隨想錄網站（programmercarl.com），造福廣大學習程式設計的錄友們**！

GitHub 也已經同步：https://github.com/youngyangyang04/leetcode-master ，有關其他語言版本，歡迎錄友們去 repository 提交 PR

## 後續

有關 graph theory PDF 版本，我後壁會整理出來，免費發放予逐家。

有關 graph theory 影片版本，無意外的話，應該佇年底開始佇 B 站更新，仝款免費開放。

總之，程式碼隨想錄會持續更新落去，無論是 text 版抑是影片版。

希望逐家毋免非愛到揣工課的時陣抑是欲考研究所的時陣才想著程式碼隨想錄。

**程式碼是作品，algorithm 閣較是藝術**，時不時來欣賞一段解決關鍵問題的優雅程式碼，也是一種享受。

最後，**願錄友們學有所成，歸來猶看程式碼隨想錄**！
