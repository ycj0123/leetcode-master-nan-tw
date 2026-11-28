# 究竟啥物時陣用 library function，啥物時陣愛家己實作

佇 [知識星球](https://programmercarl.com/other/kstar.html) 內底有錄友問我，刷題究竟愛毋愛用 library function？刷題的時陣總是擋袂牢 library function 的誘惑，若是攏無用 library function 一寡題目做起來猶真麻煩。

估計袂少錄友攏有這个困惑，我來講一講對 library function 的使用。

一寡同學可能較愛看 LeetCode 頂面直接呼叫 library function 的評論佮題解，**其實我感覺娛樂一下猶是會使的，毋過千萬毋通當真，莫沉迷！**

例如：[string：151. 翻轉 string 裡的單詞](../0151.反轉字串裡的單詞.md) 這道題目本身是綜合考察同學們對 string 的處理能力，若是 split + reverse 的話，按呢就失去了題目的意義矣。

有的同學可能看袂起實作遮爾仔簡單的功能，直接呼叫 library function 了事，共 string 分做一粒一粒單字，一想就是按呢一回事，偌簡單。

相信我，真濟面試題攏是一想真簡單，實作起來一堆問題。所以刷 LeetCode 本來就是為著面試，也為著提高家己的程式碼能力，紮實一點仔無歹處。

**按呢平時寫 algorithm 題目就規个攏無用 library function 矣嗎？**

當然也毋是，遮我共逐家提供一个標準。

**若是題目關鍵的部分直接用 library function 著會當解決，建議毋通使用 library function**。

**若是 library function 干焦是解題過程中的一小部分，並且你已經真清楚這个 library function 的內部實作原理的話，按呢直接用 library function。**

使用 library function 上大的忌諱就是毋知影這个 library function 按怎實作的，也毋知影伊的 time complexity，上來就用，按呢寫出來的 algorithm，time complexity 家己攏掌握袂好。

例如 for-loop 內底套一个 string 的 insert、erase 之類的操作，你講 time complexity 是偌濟呢，真明顯是 $O(n^2)$ 的 time complexity 矣。

佇刷題的時陣本著我講的標準來使用 library function，相信對逐家會有所幫助！
