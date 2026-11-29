


# Graph theory 為啥物統一使用 ACM 模式

程式碼隨想錄 graph theory 章節予逐家統一換成 ACM 輸入輸出模式。

Graph theory 是佇筆試猶有面試內底，通常攏是以 ACM 模式來考察逐家，而逐家習慣佇 LeetCode 練習題目（核心程式碼模式），核心程式碼模式對 graph 的儲存佮輸出攏藏起來矣。

而 graph theory 題目的輸入輸出相對其他 type 題目來講是最難處理的。

ACM 模式是最考驗候選人對程式碼細節把控程度的，graph 的構成、graph 的輸出，遮的干焦 ACM 輸入輸出模式才會當體現出來。 

### 輸入的細節

Graph theory 的輸入難佇 graph 的儲存結構，**若是無練習過 adjacency list 佮 adjacency matrix，真濟錄友是寫袂出來的**。

而 LeetCode 頂面是直接給好現成的 data 結構，會當直接用，所以練習袂著 graph 的輸入，嘛練習袂著 adjacency list 佮 adjacency matrix。

**若是連 adjacency list 佮 adjacency matrix 攏毋知影抑是寫袂出來的話，會當講 graph theory 無入門**。 

舉一个例，對 LeetCode [797.所有可能的路徑](https://leetcode.com/problems/all-paths-from-source-to-target/description/) 來講，錄友了解 depth-first search, DFS 了後，這道題目就是 template 題，是送分題。 

若是面試的時陣出一道原題（筆試攏是 ACM 模式，部分面試嘛是 ACM 模式），袂少熟練刷 LeetCode 的錄友攏難住矣，**因為毋知影 graph 應該按怎存，嘛毋知影家己存的 graph 按怎去巡迴（traversal）**。

就算面試的時陣，有的面試官予你用核心程式碼模式做題，當你寫出程式碼了後，**面試官補充一句：這个 graph 你是按怎存的**？ 

敢欲佮面試官講：我干焦知影 graph 的 algorithm，毋過我毋知影 graph 按怎存。

後壁逐家佇刷程式碼隨想錄 graph theory 第一題 [98. 所有可達路徑](./0098.所有可達路徑.md) 的時陣，就會當感受著 graph 儲存的難點所在。

所以這馬是為啥物我欲予逐家練習 ACM 模式，嘛是我為啥物佇程式碼隨想錄 graph theory 講解內底，無惜家己親自出題，予逐家統一練習 ACM 模式。

### 輸出的細節

仝款，graph theory 的輸出嘛有細節，譬如求 node 1 到 node 5 的所有 path，輸出可能是：

```
1 2 4 5
1 3 5
```

表示有兩條路會當到 node 5，啊儲存這个結果需要二次元（two-dimensional）（2D）陣列（array），最後才閣做伙輸出，LeetCode 是直接 return 陣列就好矣，毋過 ACM 模式要求咱家己輸出，遮就有細節矣。

就提干焦輸出一行 data，輸出 `1 2 4 5` 來講，

真濟錄友程式碼可能直接就按呢寫矣：

```CPP
for (int i = 0 ; i < result.size(); i++) {
    cout << result[i] << " ";
}
```

按呢寫輸出的結果是 `1 2 4 5 `，發現結果是對的，一提交，發現 OJ return 格式 bug 抑是結果 bug。

若是無練習過這種輸出方式的錄友，就開始懷疑矣，這結果仝款仝款的，按怎就無對，我佇 LeetCode 頂面提交攏是對的！

**逐家愛注意，5 後壁愛毋愛有空白**！

頂面這段程式碼輸出，5 後壁是加上了空白矣，若是評測機判斷結果的長度，標準答案 `1 2 4 5` 長度是 7，而頂面程式碼輸出的長度是 8，真明顯就是無對的。

所以正確的寫法應該是：

```CPP
for (int i = 0 ; i < result.size() - 1; i++) {
    cout << result[i] << " ";
}
cout << result[result.size() - 1];
```

按呢寫，最後一个元素（element）後壁就無空白矣。

這是真濟錄友定定疏忽的，嘛是逐家刷習慣了 LeetCode（核心程式碼模式）根本袂注意著的細節。

**仝款佇工程開發內底，遮的細節攏是影響系統穩定執行的因素之一**。

**ACM 模式除了考驗 algorithm 思路，嘛考驗逐家對程式碼的把控力度**，而核心程式碼模式干焦注重 algorithm 的解題思路，所以輸入輸出遮的就省略掉矣。


### 其他 

**逐家若是熟練 ACM 模式，按呢核心程式碼模式無問題，毋過反過來就無一定矣**。

而且我佇講解 graph theory 的時陣，上頭痛的就是揣題，佇 LeetCode 頂面揣題總是揣無符合思路而且來完整表達 algorithm 精髓的題目。

特別是 shortest path algorithm 相關的題目，譬如 Bellman_ford 系列、Floyd、A* 等等總是揣無符合思路的題目。

干脆統一我家己來出題，這其中嘛是巨大的工課量。為著予逐家帶來極致的學習體驗，我佇真濟細節頂面攏落了功夫。

等逐家共 graph theory 刷完，就會感受著我的良苦用心。加油

