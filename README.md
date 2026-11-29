
# 程式碼隨想錄 · 全網最強 data structure algorithm 學習路線

<p align="center">
  <a href="https://keetcoder.com/">🌍 海外英文版</a> ·
  <a href="https://github.com/youngyangyang04/keetcoder">🌍🇸 英文 repository</a> ·
  <a href="https://programmercarl.com/">🇨🇳 中國大陸線上閱讀</a> ·
  <a href="https://gitee.com/programmercarl/leetcode-master">🇨  Gitee 同步</a>
</p>

<p align="center">
  <a href="https://github.com/youngyangyang04/leetcode-master/stargazers"><img alt="stars" src="https://img.shields.io/github/stars/youngyangyang04/leetcode-master?style=flat&label=Stars"></a>
  <a href="https://github.com/youngyangyang04/leetcode-master/network/members"><img alt="forks" src="https://img.shields.io/github/forks/youngyangyang04/leetcode-master?style=flat&label=Forks"></a>
  <a href="https://github.com/youngyangyang04/leetcode-master/issues"><img alt="issues" src="https://img.shields.io/github/issues/youngyangyang04/leetcode-master?style=flat&label=Issues"></a>
  <a href="https://github.com/youngyangyang04/leetcode-master/graphs/contributors"><img alt="contributors" src="https://img.shields.io/github/contributors/youngyangyang04/leetcode-master?style=flat&label=Contributors"></a>
</p>

> [!NOTE]
> **台文版整理說明佮版權聲明**
>
> 本 repository 是由原專案 [youngyangyang04/LeetCode-master](https://github.com/youngyangyang04/leetcode-master) 透過 AI 輔助翻譯並整理做**漢字台文（台語漢字）**，主要依據教育部《臺灣台語常用詞辭典》（`kautian.ods`）佮 `apply-template.ods` 規範進行用字佮詞彙調整（相關詞表會當參考 [NAER_GLOSSARY_TW.md](./NAER_GLOSSARY_TW.md)、[GLOSSARY_TW.md](./GLOSSARY_TW.md) 佮 [TAIWANESE_STYLE_GLOSSARY.md](./TAIWANESE_STYLE_GLOSSARY.md)）。
>
> 為著貼近台灣 engineer 的閱讀佮開發習慣，本 repository 也包含下跤的調整：
> - **術語雙語標註佮部分保留英文**：有訂定台語譯名的專業術語，佇各篇文件頭一擺出現的時陣會附註英文原文（親像 `陣列（array）`、`巡迴（traversal）`；常用縮寫詞，譬論講 `DFS`、`BFS`、`DP`、`BST` 等等佇頭一擺展開以後改以英文縮寫呈現）；猶未訂台語譯名的專有名詞就暫時保留英文原文，方便佮國際技術文件接軌。
> - **圖片本機化佮壓縮**：共原本的外部圖床圖片全數 táng-lóo 並壓縮囥佇本機 `pics/` directory，確保佇 GitHub 頁面頂懸會當穩定正常顯示。
> - **連結本地化**：共題目連結對中國大陸站（`leetcode.cn`）更新做台灣 engineer 慣用的英文國際版網站（`leetcode.com`），並共原網站站內連結轉做本 repository 的相對路徑。
>
> **版權聲明**：本 repository 內底所有 algorithm 教學內容、圖解佮程式碼的著作權佮 Credit 攏屬原作者（[youngyangyang04](https://github.com/youngyangyang04/leetcode-master)），本人干焦進行語系翻譯佮閱讀體驗整理。

> 一套 **循序漸進**、**少行彎路** 的刷題計畫。
> 題目已經照知識脈絡佮難度 **排好順序**，逐題攏附 **圖文題解 + 影片解說**。
> 適合對零開始到進階、系統化掌握 data structure 佮 algorithm。

---

## 🔗 快速入口

- 📘 **出版冊籍**：[《程式碼隨想錄》](https://union-click.jd.com/jdc?e=618%7Cpc%7C&p=JF8BASMJK1olXwABU1pUCU0SCl8IGV8WVAICU24ZVxNJXF9RXh5UHw0cSgYYXBcIWDoXSQVJQwYAUF1UDEsQHDZNRwYlVEBGPAIccE51dQ1cfjpVCnsHUjYbTkcbM244GFIXWQYAUV5VOHsXBF9adYOj696n5UKJosTCi_g4GmsVWwILVFhZCUIXBWgMK1wVVDZfHAIVXwAnM18LK1wVVBIEJh8PHE1lM18IK1glXQcCVVpYDU8RB2YUG18QXA4BSF5bDEIXBWsJHlgVXAEyVl9cDEInM7GFqyYQWHkHVBY1TUxoBmZtXT7L0LYTKClfCkMWEl8BGCMVCkFGBg01Dg5zSgcJUCxeD2AKNRwzChFKfGx3HQtCDnN3XV0aDB1KM2o4G10VXzY)
- 🧾 **PDF 精講**：[algorithm 精講 PDF](./problems/qita/algo_pdf.md)
- 🎬 **algorithm 公開課**：[170 期硬核影片](https://www.bilibili.com/video/BV1fA4y1o715)
- 🧠 **卡碼筆記**：[上強面試必考題（八股文）](https://notes.kamacoder.com/)
- 👥 **學習社群**：專案 / 面試經驗 / 學習方法 / 面試技巧 → 加入 [「程式碼隨想錄」知識星球](https://programmercarl.com/other/kstar.html)
- 🤝 **參與貢獻**：本 repository 講解以 C++ 為主，含 Java / Python / Go / JS 多語言實作。想點亮頭像 👉 [按怎提交程式碼](./problems/qita/join.md) · [致謝貢獻者](https://github.com/youngyangyang04/leetcode-master/graphs/contributors)
- 📢 **轉載須知**：全部攏是原創，引用請標註來源；惡意搬運會依法維權。

---

## 📚 為啥物選這套刷題路線？

- **毋免閣海選題目**：README 就是刷題路線，**照順序刷** 就好。
- **全鏈路學習體驗**：逐个專題攏含「理論基礎 → 實戰題目 → 總結檢討」。
- **經典高頻必會**：題目攏是**高頻面試題**佮**典型考點**。
- **多語言涵蓋**：除了 C++ 主線，閣有社群貢獻的多語言實作。

<p align="center">
<a href="https://programmercarl.com/xunlian/damoxing.html" target="_blank">
	<img src="./pics/damoxing.jpg" width="800" />
</a>
</p>

---

## 🚀 按怎使用本攻略

1. **對頭開始**：照 module 順序「陣列（array） → linked list → hash table → … → graph theory」。
2. **紮問題來學**：逐个 module 先看「理論基礎」，才閣刷對應題單。
3. **及時檢討回顧**：刷完一个 module，閱讀「總結篇」，形成**完整知識閉環**。
4. **語言無設限**：題解以 C++ 講解為主，附多語言程式碼，解題思路通用。

> **建議**：新手先刷「陣列/linked list/hash/string」，才閣進階到「binary tree/backtracking/greedy/dynamic programming, DP/graph theory」。

---

## 🧭 刷題總 directory（會當折疊）

> 已經根據學習曲線做 optimization 排序；下跤干焦展示逐章頭前幾題，完整清單請展開來看。

<details>
<summary><b>preorder</b></summary>


* AI 家私
    * [中國大陸支付寶、微信予 ChatGPT、Claude 儲值](https://github.com/youngyangyang04/gpt-daichong) 
    * [中國大陸按怎使用 Claude Code](https://github.com/youngyangyang04/claude-code-usage)
    * [Claude Code OpAPI 接入](https://github.com/youngyangyang04/chatgpt-claude-api)

* Algorithm 效能分析
    * [有關 time complexity，你毋知的攏佇遮！](./problems/前序/時間複雜度.md)
    * [O(n) 的 algorithm 煞逾時矣，這時陣的 n 究竟是偌大？](./problems/前序/演算法逾時.md)
    * [透過一道面試題目，講一下 recursion algorithm 的 time complexity！](./problems/前序/遞迴演算法的時間複雜度.md)
    * [有關 space complexity，可能會有幾个疑問？](./problems/前序/空間複雜度.md)
    * [Recursion algorithm 的時間佮 space complexity 分析！](./problems/前序/遞迴演算法的時間與空間複雜度分析.md)
    * [刷了遮爾濟題，你了解家己程式碼的 memory 消耗無？](./problems/前序/記憶體消耗.md)
</details>

<details>
<summary><b>陣列</b></summary>


1. [陣列傷過簡單，毋過你應該愛了解遮的！](./problems/陣列理論基礎.md)
2. [陣列：704. binary search](./problems/0704.二分查找.md)
3. [陣列：27. 移除元素（element）](./problems/0027.移除元素.md)
4. [陣列：977. 有排列的陣列（ordered array）的平方](./problems/0977.有序陣列的平方.md)
5. [陣列：209. 長度上細的囝陣列（subarray）](./problems/0209.長度最小的子陣列.md)
6. [陣列：interval 和](./problems/kamacoder/0058.區間和.md)
7. [陣列：開發商買土地](./problems/kamacoder/0044.開發商購買土地.md)
8. [陣列：59. spiral matrix II](./problems/0059.螺旋矩陣II.md)
9. [陣列：總結篇](./problems/陣列總結篇.md)
</details>

<details>
<summary><b>linked list</b></summary>

1. [有關 linked list，你應該愛了解遮的！](./problems/鏈接串列理論基礎.md)
2. [Linked list：203. 移除 linked list 元素](./problems/0203.移除鏈接串列元素.md)
3. [Linked list：707. 設計 linked list](./problems/0707.設計鏈接串列.md)
4. [Linked list：206. 翻轉 linked list](./problems/0206.反轉鏈接串列.md)
5. [Linked list：24. swap linked list 內底的 node](./problems/0024.兩兩交換鏈接串列中的節點.md)
6. [Linked list：19. 刣掉 linked list 的倒數第 N 个 node](./problems/0019.刪除鏈接串列的倒數第N個節點.md)
7. [Linked list：linked list 相交](./problems/面試題02.07.鏈接串列相交.md)
8. [Linked list：142. 環形 linked list](./problems/0142.環形鏈接串列II.md)
9. [Linked list：總結篇！](./problems/鏈接串列總結篇.md)

</details>

<details>
<summary><b>hash table</b></summary>


1. [有關 hash table，你應該愛了解遮的！](./problems/雜湊表理論基礎.md)
2. [Hash table：242. 有效的 anagram](./problems/0242.有效的字母異位詞.md)
3. [Hash table：1002. 揣常用 character](./problems/1002.查找常用字符.md)
4. [Hash table：349. 兩个陣列的 intersection](./problems/0349.兩個陣列的交集.md)
5. [Hash table：202. 快樂數](./problems/0202.快樂數.md)
6. [Hash table：1. 兩數之和](./problems/0001.兩數之和.md)
7. [Hash table：454. 四數相加 II](./problems/0454.四數相加II.md)
8. [Hash table：383. 贖金信](./problems/0383.贖金信.md)
9. [Hash table：15. 三數之和](./problems/0015.三數之和.md)
10. [雙指標：18. 四數之和](./problems/0018.四數之和.md)
11. [Hash table：總結篇！](./problems/雜湊表總結.md)
</details>

<details>
<summary><b>string</b></summary>


1. [string：344. reverse string](./problems/0344.反轉字串.md)
2. [string：541. reverse string II](./problems/0541.反轉字串II.md)
3. [string：替換數字](./problems/kamacoder/0054.替換數字.md)
4. [string：151. 翻轉 string 內底的單字](./problems/0151.反轉字串裡的單詞.md)
5. [string：右旋 string](./problems/kamacoder/0055.右旋字串.md)
6. [共你共 KMP algorithm 學甲通透](./problems/0028.實作strStr.md)
8. [string：459. 重複的 substring](./problems/0459.重複的子字串.md)
9. [string：總結篇！](./problems/字串總結.md)
</details>

<details>
<summary><b>雙指標</b></summary>

雙指標基本攏是應用佇陣列、string 佮 linked list 的題目頂懸

1. [陣列：27. 移除元素](./problems/0027.移除元素.md)
2. [string：344. reverse string](./problems/0344.反轉字串.md)
3. [string：替換數字](./problems/kamacoder/0054.替換數字.md)
4. [string：151. 翻轉 string 內底的單字](./problems/0151.反轉字串裡的單詞.md)
5. [Linked list：206. 翻轉 linked list](./problems/0206.反轉鏈接串列.md)
6. [Linked list：19. 刣掉 linked list 的倒數第 N 个 node](./problems/0019.刪除鏈接串列的倒數第N個節點.md)
7. [Linked list：linked list 相交](./problems/面試題02.07.鏈接串列相交.md)
8. [Linked list：142. 環形 linked list](./problems/0142.環形鏈接串列II.md)
9. [雙指標：15. 三數之和](./problems/0015.三數之和.md)
10. [雙指標：18. 四數之和](./problems/0018.四數之和.md)
11. [雙指標：總結篇！](./problems/雙指標總結.md)
</details>

<details>
<summary><b>stack 佮 queue</b></summary>

1. [Stack 佮 queue：理論基礎](./problems/堆疊與佇列理論基礎.md)
2. [Stack 佮 queue：232. 用 stack 實作 queue](./problems/0232.用堆疊實作佇列.md)
3. [Stack 佮 queue：225. 用 queue 實作 stack](./problems/0225.用佇列實作堆疊.md)
4. [Stack 佮 queue：20. 有效的 bracket](./problems/0020.有效的括號.md)
5. [Stack 佮 queue：1047. 刣掉 string 內底所有相鄰重複項](./problems/1047.刪除字串中的所有相鄰重複項.md)
6. [Stack 佮 queue：150. reverse Polish notation 求值](./problems/0150.逆波蘭表式求值.md)
7. [Stack 佮 queue：239. sliding windows 最大值](./problems/0239.滑動視窗最大值.md)
8. [Stack 佮 queue：347. 頭前 K 个高頻元素](./problems/0347.前K個高頻元素.md)
9. [Stack 佮 queue：總結篇！](./problems/堆疊與佇列總結.md)
</details>

<details>
<summary><b>binary tree</b></summary>


題目分類大綱像下跤按呢：

<img src='./pics/algo/20240424172231.png' width=600 alt='binary tree 大綱'> </img></div>

1. [有關 binary tree，你應該愛了解遮的！](./problems/二叉樹理論基礎.md)
2. [Binary tree：binary tree 的 recursion 巡迴（traversal）](./problems/二叉樹的遞迴遍歷.md)
3. [Binary tree：binary tree 的 iteration 巡迴](./problems/二叉樹的疊代遍歷.md)
4. [Binary tree：binary tree 的統一 iteration 法](./problems/二叉樹的統一疊代法.md)
5. [Binary tree：binary tree 的層次序巡迴（level order traversal）](./problems/0102.二元樹的層次序走訪.md)
6. [Binary tree：226. 翻轉 binary tree](./problems/0226.反轉二叉樹.md)
7. [本禮拜小結！（binary tree）](./problems/週總結/20200927二叉樹週末總結.md)
8. [Binary tree：101. symmetric binary tree](./problems/0101.對稱二叉樹.md)
9. [Binary tree：104. binary tree 的最大 depth](./problems/0104.二叉樹的最大深度.md)
10. [Binary tree：111. binary tree 的最小 depth](./problems/0111.二叉樹的最小深度.md)
11. [Binary tree：222. complete binary tree 的 node 个數](./problems/0222.完全二叉樹的節點個數.md)
12. [Binary tree：110. balanced binary tree](./problems/0110.平衡二叉樹.md)
13. [Binary tree：257. binary tree 的所有路徑](./problems/0257.二叉樹的所有路徑.md)
14. [本禮拜小結！（binary tree）](./problems/週總結/20201003二叉樹週末總結.md)
16. [Binary tree：404. 倒葉之和](./problems/0404.左葉子之和.md)
17. [Binary tree：513. 揣 tree 倒手爿下跤的 value](./problems/0513.找樹左下角的值.md)
18. [Binary tree：112. 路徑總和](./problems/0112.路徑總和.md)
19. [Binary tree：106. 構造 binary tree](./problems/0106.從中序與後序遍歷序列構造二叉樹.md)
20. [Binary tree：654. 最大 binary tree](./problems/0654.最大二叉樹.md)
21. [本禮拜小結！（binary tree）](./problems/週總結/20201010二叉樹週末總結.md)
22. [Binary tree：617. 合併兩个 binary tree](./problems/0617.合併二叉樹.md)
23. [Binary tree：700. binary search tree, BST 登場！](./problems/0700.二叉搜索樹中的搜索.md)
24. [Binary tree：98. 驗證 binary search tree](./problems/0098.驗證二叉搜索樹.md)
25. [Binary tree：530. search tree 的最小絕對差](./problems/0530.二叉搜索樹的最小絕對差.md)
26. [Binary tree：501. binary search tree 內底的 mode](./problems/0501.二叉搜索樹中的眾數.md)
27. [Binary tree：236. 共用祖先問題](./problems/0236.二叉樹的最近公共祖先.md)
28. [本禮拜小結！（binary tree）](./problems/週總結/20201017二叉樹週末總結.md)
29. [Binary tree：235. search tree 的 lowest common ancestor](./problems/0235.二叉搜索樹的最近公共祖先.md)
30. [Binary tree：701. search tree 內底的插入操作](./problems/0701.二叉搜索樹中的插入操作.md)
31. [Binary tree：450. search tree 內底的刪除操作](./problems/0450.刪除二叉搜索樹中的節點.md)
32. [Binary tree：669. 修剪 binary search tree](./problems/0669.修剪二叉搜索樹.md)
33. [Binary tree：108. 共有排列的陣列轉換做 binary search tree](./problems/0108.將有序陣列轉換為二叉搜索樹.md)
34. [Binary tree：538. 共 binary search tree 轉換做累加 tree](./problems/0538.把二叉搜索樹轉換為累加樹.md)
35. [Binary tree：總結篇！（需要掌握的 binary tree 技能攏佇遮矣）](./problems/二叉樹總結篇.md)
</details>

<details>
<summary><b>backtracking algorithm</b></summary>


<img src='./pics/algo/20240424172311.png' width=600 alt='backtracking algorithm 大綱'> </img></div>

1. [有關 backtracking algorithm，你應該愛了解遮的！](./problems/回溯演算法理論基礎.md)
2. [Backtracking algorithm：77. combination](./problems/0077.組合.md)
3. [Backtracking algorithm：77. combination optimization](./problems/0077.組合優化.md)
4. [Backtracking algorithm：216. combination 總和 III](./problems/0216.組合總和III.md)
5. [Backtracking algorithm：17. 電話號碼的字母組合](./problems/0017.電話號碼的字母組合.md)
6. [本禮拜小結！（backtracking algorithm 系列一）](./problems/週總結/20201030回溯週末總結.md)
7. [Backtracking algorithm：39. combination 總和](./problems/0039.組合總和.md)
8. [Backtracking algorithm：40. combination 總和 II](./problems/0040.組合總和II.md)
9. [Backtracking algorithm：131. 分割 palindrome string](./problems/0131.分割回文串.md)
10. [Backtracking algorithm：93. 復原 IP address](./problems/0093.復原IP位址.md)
11. [Backtracking algorithm：78. subset](./problems/0078.子集.md)
12. [本禮拜小結！（backtracking algorithm 系列二）](./problems/週總結/20201107回溯週末總結.md)
13. [Backtracking algorithm：90. subset II](./problems/0090.子集II.md)
14. [Backtracking algorithm：491. 遞增 subsequence](./problems/0491.遞增次序列.md)
15. [Backtracking algorithm：46. 全 permutation](./problems/0046.全排列.md)
16. [Backtracking algorithm：47. 全 permutation II](./problems/0047.全排列II.md)
17. [本禮拜小結！（backtracking algorithm 系列三）](./problems/週總結/20201112回溯週末總結.md)
18. [Backtracking algorithm deduplication 問題的另外一種寫法](./problems/回溯演算法去重問題的另一種寫法.md)
19. [Backtracking algorithm：332. 重新安排行程](./problems/0332.重新安排行程.md)
20. [Backtracking algorithm：51. N queens](./problems/0051.N皇后.md)
21. [Backtracking algorithm：37. 解 Sudoku](./problems/0037.解數獨.md)
22. [Backtracking algorithm 總結篇](./problems/回溯總結.md)
</details>

<details>
<summary><b>greedy algorithm</b></summary>


<img src='./pics/algo/20210917104315.png' width=600 alt='greedy algorithm 大綱'> </img></div>

1. [有關 greedy algorithm，你應該愛了解遮的！](./problems/貪心演算法理論基礎.md)
2. [Greedy algorithm：455. 分發餅乾](./problems/0455.分發餅乾.md)
3. [Greedy algorithm：376. 擺動 sequence](./problems/0376.擺動序列.md)
4. [Greedy algorithm：53. 最大囝陣列和](./problems/0053.最大子序和.md)
5. [本禮拜小結！（greedy algorithm 系列一）](./problems/週總結/20201126貪心週末總結.md)
6. [Greedy algorithm：122. 買賣股票上好的時機 II](./problems/0122.買賣股票的最佳時機II.md)
7. [Greedy algorithm：55. 跳躍遊戲](./problems/0055.跳躍遊戲.md)
8. [Greedy algorithm：45. 跳躍遊戲 II](./problems/0045.跳躍遊戲II.md)
9. [Greedy algorithm：1005. K 擺取反了後最大化的陣列和](./problems/1005.K次取反後最大化的陣列和.md)
10. [本禮拜小結！（greedy algorithm 系列二）](./problems/週總結/20201203貪心週末總結.md)
11. [Greedy algorithm：134. 加油站](./problems/0134.加油站.md)
12. [Greedy algorithm：135. 分發糖果](./problems/0135.分發糖果.md)
13. [Greedy algorithm：860. 檸檬水揣零](./problems/0860.檸檬水找零.md)
14. [Greedy algorithm：406. 根據懸度重建 queue](./problems/0406.根據身高重建隊列.md)
15. [本禮拜小結！（greedy algorithm 系列三）](./problems/週總結/20201217貪心週末總結.md)
16. [Greedy algorithm：406. 根據懸度重建 queue（續集）](./problems/根據身高重建隊列（vector原理講解）.md)
17. [Greedy algorithm：452. 用上少數量的箭引爆氣球](./problems/0452.用最少數量的箭引爆氣球.md)
18. [Greedy algorithm：435. 無重疊 interval](./problems/0435.無重叠區間.md)
19. [Greedy algorithm：763. 劃分字母 interval](./problems/0763.劃分字母區間.md)
20. [Greedy algorithm：56. 合併 interval](./problems/0056.合併區間.md)
21. [本禮拜小結！（greedy algorithm 系列四）](./problems/週總結/20201224貪心週末總結.md)
22. [Greedy algorithm：738. monotonic 遞增的數字](./problems/0738.單調遞增的數字.md)
23. [Greedy algorithm：968. 監控 binary tree](./problems/0968.監控二叉樹.md)
24. [Greedy algorithm：總結篇！（每擺總結必經典）](./problems/貪心演算法總結篇.md)
</details>

<details>
<summary><b>dynamic programming</b></summary>

Dynamic programming 專題已經開始啦，袂赴解說矣，夥伴們緊上車毋通落隊！

<img src='./pics/algo/动态规划-总结大纲1.jpg' width=500> </img></div>
1. [有關 dynamic programming，你應該愛了解遮的！](./problems/動態規劃理論基礎.md)
2. [Dynamic programming：509. Fibonacci number](./problems/0509.斐波那契數.md)
3. [Dynamic programming：70. 爬樓梯](./problems/0070.爬楼梯.md)
4. [Dynamic programming：746. 使用最小開銷爬樓梯](./problems/0746.使用最小花費爬楼梯.md)
5. [本禮拜小結！（dynamic programming 系列一）](./problems/週總結/20210107動規週末總結.md)
6. [Dynamic programming：62. 無仝路徑](./problems/0062.不同路徑.md)
7. [Dynamic programming：63. 無仝路徑 II](./problems/0063.不同路徑II.md)
8. [Dynamic programming：343. 整數（integer）拆分](./problems/0343.整數拆分.md)
9. [Dynamic programming：96. 無仝的 binary search tree](./problems/0096.不同的二叉搜索樹.md)
10. [本禮拜小結！（dynamic programming 系列二）](./problems/週總結/20210114動規週末總結.md)

Knapsack problem 系列：

<img src='./pics/algo/动态规划-背包问题总结.png' width=500 alt='knapsack problem 大綱'> </img></div>


11. [Dynamic programming：0/1 knapsack problem（0/1 knapsack problem）理論基礎（二次元（two-dimensional）（2D）dp 陣列）](./problems/背包理論基礎01背包-1.md)
12. [Dynamic programming：0/1 knapsack problem 理論基礎（one dimension dp array）](./problems/背包理論基礎01背包-2.md)
13. [Dynamic programming：416. 分割等和 subset](./problems/0416.分割等和子集.md)
14. [Dynamic programming：1049. 最後一塊石頭的重量 II](./problems/1049.最後一塊石頭的重量II.md)
15. [本禮拜小結！（dynamic programming 系列三）](./problems/週總結/20210121動規週末總結.md)
16. [Dynamic programming：494. 目標和](./problems/0494.目標和.md)
17. [Dynamic programming：474. 一佮零](./problems/0474.一和零.md)
18. [Dynamic programming：unbounded knapsack problem 理論基礎（two-dimensional dp array）](./problems/背包問題理論基礎完全背包.md)
19. [Dynamic programming：unbounded knapsack problem 理論基礎（one dimension dp array）](./problems/背包問題完全背包一維.md)
20. [Dynamic programming：518. 零錢兌換 II](./problems/0518.零錢兌換II.md)
21. [本禮拜小結！（dynamic programming 系列四）](./problems/週總結/20210128動規週末總結.md)
22. [Dynamic programming：377. 組合總和 Ⅳ](./problems/0377.組合總和Ⅳ.md)
23. [Dynamic programming：70. 爬樓梯（unbounded knapsack problem 版本）](./problems/0070.爬楼梯完全背包版本.md)
24. [Dynamic programming：322. 零錢兌換](./problems/0322.零錢兌換.md)
25. [Dynamic programming：279. perfect square 數](./problems/0279.完全平方數.md)
26. [本禮拜小結！（dynamic programming 系列五）](./problems/週總結/20210204動規週末總結.md)
27. [Dynamic programming：139. 單字拆分](./problems/0139.單詞拆分.md)
28. [Dynamic programming：bounded knapsack 理論基礎](./problems/背包問題理論基礎多重背包.md)
29. [Knapsack problem 總結篇](./problems/背包總結篇.md)

打家劫舍系列：

29. [Dynamic programming：198. 打家劫舍](./problems/0198.打家劫捨.md)
30. [Dynamic programming：213. 打家劫舍 II](./problems/0213.打家劫捨II.md)
31. [Dynamic programming：337. 打家劫舍 III](./problems/0337.打家劫捨III.md)

股票系列：

<img src='./pics/algo/股票问题总结_1.jpg' width=500 alt='股票問題總結'> </img></div>


32. [Dynamic programming：121. 買賣股票上好的時機](./problems/0121.買賣股票的最佳時機.md)
33. [Dynamic programming：本禮拜小結（系列六）](./problems/週總結/20210225動規週末總結.md)
34. [Dynamic programming：122. 買賣股票上好的時機 II](./problems/0122.買賣股票的最佳時機II（動態規劃）.md)
35. [Dynamic programming：123. 買賣股票上好的時機 III](./problems/0123.買賣股票的最佳時機III.md)
36. [Dynamic programming：188. 買賣股票上好的時機 IV](./problems/0188.買賣股票的最佳時機IV.md)
37. [Dynamic programming：309. 上好買賣股票時機含冷凍期](./problems/0309.最佳買賣股票時機含冷凍期.md)
38. [Dynamic programming：本禮拜小結（系列七）](./problems/週總結/20210304動規週末總結.md)
39. [Dynamic programming：714. 買賣股票上好的時機含手續費](./problems/0714.買賣股票的最佳時機含手續費（動態規劃）.md)
40. [Dynamic programming：股票系列總結篇](./problems/動態規劃-股票問題總結篇.md)

Subsequence 系列：

<img src='./pics/algo/动态规划-子序列问题总结.jpg' width=500 alt=''> </img></div>


41. [Dynamic programming：300. longest increasing subsequence](./problems/0300.最長上升次序列.md)
42. [Dynamic programming：674. 上長連續遞增 sequence](./problems/0674.最長連續遞增序列.md)
43. [Dynamic programming：718. 上長重複囝陣列](./problems/0718.最長重複子陣列.md)
44. [Dynamic programming：1143. longest common subsequence](./problems/1143.最長公共次序列.md)
45. [Dynamic programming：1035. 無相交的線](./problems/1035.不相交的线.md)
46. [Dynamic programming：53. 最大囝陣列和](./problems/0053.最大子序和（動態規劃）.md)
47. [Dynamic programming：392. 判斷 subsequence](./problems/0392.判斷次序列.md)
48. [Dynamic programming：115. 無仝的 subsequence](./problems/0115.不同的次序列.md)
49. [Dynamic programming：583. 兩个 string 的刪除操作](./problems/0583.兩個字串的刪除操作.md)
50. [Dynamic programming：72. edit distance](./problems/0072.編輯距離.md)
51. [Edit distance 總結篇](./problems/為了絕殺編輯距離，卡爾做了三步鋪墊.md)
52. [Dynamic programming：647. palindrome substring](./problems/0647.回文子字串.md)
53. [Dynamic programming：516. 上長 palindrome subsequence](./problems/0516.最長回文次序列.md)
54. [Dynamic programming 總結篇](./problems/動態規劃總結篇.md)
</details>

<details>
<summary><b>monotonic stack</b></summary>


1. [Monotonic stack：739. 逐工溫度](./problems/0739.每日溫度.md)
2. [Monotonic stack：496. 後一个閣較大元素 I](./problems/0496.下一個更大元素I.md)
3. [Monotonic stack：503. 後一个閣較大元素 II](./problems/0503.下一個更大元素II.md)
4. [Monotonic stack：42. 接雨水](./problems/0042.接雨水.md)
5. [Monotonic stack：84. histogram 內底上大的 rectangle](./problems/0084.柱狀圖中最大的矩形.md)
</details>

<details>
<summary><b>graph theory</b></summary>

**[Graph theory 正式發布](./problems/qita/tulunfabu.md)**

1. [Graph theory：理論基礎](./problems/kamacoder/圖論理論基礎.md)
2. [Graph theory：depth-first search, DFS 理論基礎](./problems/kamacoder/圖論深搜理論基礎.md)
3. [Graph theory：所有會當到的路徑](./problems/kamacoder/0098.所有可達路徑.md)
4. [Graph theory：breadth-first search, BFS 理論基礎](./problems/kamacoder/圖論廣搜理論基礎.md)
5. [Graph theory：島嶼數量. 深搜版](./problems/kamacoder/0099.島嶼的數量深搜.md)
6. [Graph theory：島嶼數量. 廣搜版](./problems/kamacoder/0099.島嶼的數量廣搜.md)
7. [Graph theory：島嶼的最大面積](./problems/kamacoder/0100.島嶼的最大面積.md)
8. [Graph theory：孤島的總面積](./problems/kamacoder/0101.孤島的總面積.md)
9. [Graph theory：沉沒孤島](./problems/kamacoder/0102.沉沒孤島.md)
10. [Graph theory：水流問題](./problems/kamacoder/0103.水流問題.md)
11. [Graph theory：起造最大島嶼](./problems/kamacoder/0104.建造最大島嶼.md)
12. [Graph theory：島嶼的周長](./problems/kamacoder/0106.島嶼的周長.md)
13. [Graph theory：string 接龍](./problems/kamacoder/0110.字串接龍.md)
14. [Graph theory：directed graph 的完全可達性](./problems/kamacoder/0105.有向圖的完全可達性.md)
15. [Graph theory：disjoint set 理論基礎](./problems/kamacoder/圖論並查集理論基礎.md)
16. [Graph theory：揣存在的路徑](./problems/kamacoder/0107.尋找存在的路徑.md)
17. [Graph theory：redundant 連接](./problems/kamacoder/0108.冗餘連接.md)
18. [Graph theory：redundant 連接 II](./problems/kamacoder/0109.冗餘連接II.md)
19. [Graph theory：minimum spanning tree, MST 之 prim](./problems/kamacoder/0053.尋寶-prim.md)
20. [Graph theory：minimum spanning tree 之 kruskal](./problems/kamacoder/0053.尋寶-Kruskal.md)
21. [Graph theory：拓樸排列（topological sort）](./problems/kamacoder/0117.軟體建置.md)
22. [Graph theory：Dijkstra（樸素版）](./problems/kamacoder/0047.參會dijkstra樸素.md)
23. [Graph theory：Dijkstra（heap optimization 版）](./problems/kamacoder/0047.參會dijkstra堆積.md)
24. [Graph theory：Bellman_ford algorithm](./problems/kamacoder/0094.城市間貨物運輸I.md)
25. [Graph theory：Bellman_ford queue optimization algorithm（又名 SPFA）](./problems/kamacoder/0094.城市間貨物運輸I-SPFA.md)
26. [Graph theory：Bellman_ford 之判斷 negative weight cycle](./problems/kamacoder/0095.城市間貨物運輸II.md)
27. [Graph theory：Bellman_ford 之單源有限 shortest path](./problems/kamacoder/0096.城市間貨物運輸III.md)
28. [Graph theory：Floyd algorithm](./problems/kamacoder/0097.小明逛公園.md)
29. [Graph theory：A * algorithm](./problems/kamacoder/0126.騎士的攻擊astar.md)
30. [Graph theory：shortest path algorithm 總結篇](./problems/kamacoder/最短路問題總結篇.md)
31. [Graph theory：graph theory 總結篇](./problems/kamacoder/圖論總結篇.md)

</details>

---

## 🧩 algorithm template

- [各類基礎 algorithm template（持續更新）](https://github.com/youngyangyang04/leetcode/blob/master/problems/算法模板.md)

---

## 🙌 參與貢獻

- 歡迎提交 **題解修訂 / 多語言實作 / 文件勘誤 / 新增練習**
- 請先閱讀：[按怎提交佮協作](./problems/qita/join.md)
- 致謝所有貢獻者 → [Contributors](https://github.com/youngyangyang04/leetcode-master/graphs/contributors)

---

## ⭐ Star 趨勢

[![Star History Chart](https://api.star-history.com/svg?repos=youngyangyang04/leetcode-master&type=Date)](https://star-history.com/#youngyangyang04/leetcode-master&Date)

---

## 👨‍💻 有關作者

逐家好，我是 **programmer Carl**，哈工大學長，先後佇騰訊、百度從事 back end 佮底層技術研發，著有《程式碼隨想錄》。

---

## 📥 PDF táng-lóo 佮學習群

加入下跤企業微信，自動提著 **PDF 精講**，並會當選擇加入刷題群：
> 備註格式
> - **在職**：姓名-城市-職位
> - **學生**：姓名-公學校-年級（**無備註袂通過**）

<p align="center">
  <img src="./pics/algo/shuati20250519.jpg" width="200" height="200" />
</p>

---

## 📜 版權說明

- 本 repository 所有內容攏是原創，引用需要 **註明出處佮連結**。
- 嚴禁惡意搬運佮洗稿，侵權必究。

---
