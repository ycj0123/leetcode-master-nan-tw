* [做專案（多个 C++、Java、Go、測試開發、front end 專案）](https://www.programmercarl.com/other/kstar.html)
* [刷 algorithm（兩個月高強度學 algorithm）](https://www.programmercarl.com/xunlian/xunlianying.html)
* [背面試必考題（八股文）（40 天挑戰高頻面試題）](https://www.programmercarl.com/xunlian/bagu.html)


# 替換數字 

LeetCode 已經共劍指 Offer 題目下架，所以我佇 KamaCoder 頂面共逐家提供類似的題目來練習 

[KamaCoder 題目連結](https://kamacoder.com/problempage.php?pid=1064)

給定一个 strings，伊包含小寫字母佮數字 character，請編寫一个 function，共 string 中的字母 character 保持 invariant，而共逐个數字 character 替換為 number。 

例如，對輸入 string "a1b2c3" 來講，function 應該共伊轉換做 "anumberbnumbercnumber"。  

對輸入 string "a5b" 來講，function 應該共伊轉換做 "anumberb"

輸入：一个 string s,s 干焦包含小寫字母佮數字 character。

輸出：印出一个新的 string，其中逐个數字 character 攏予替換做 number 

例輸入：a1b2c3  

例輸出：anumberbnumbercnumber 

Data 範圍：1 <= s.length < 10000。

## 想法

若是想欲共這道題目做到極致，就莫干焦用額外的 auxiliary space 矣！ （毋過使用 Java 刷題的錄友，一定愛使用 auxiliary space，因為 Java 內底的 string 袂當修改）

首先擴充 array 到逐个數字 character 替換成 "number" 了後的大細。

例如 string "a5b" 的長度為 3，按呢共數字 character 變成 string "number" 了後的 string 為 "anumberb" 長度為 8。 

如圖：  

![](../pics/algo/20231030165201.png) 

然後對後壁向頭前替換數字 character，也就是雙指標法，過程像下跤按呢：i 指向新長度的末尾，j 指向舊長度的末尾。

![](../pics/algo/20231030173058.png)

有同學問矣，為啥物愛對後壁向頭前填充，對頭前向後壁填充袂使嗎？

對頭前向後壁填充就是 O(n^2) 的 algorithm 矣，因為逐擺添加 element 攏愛共添加 element 了後的所有 element 整體向後壁振動。

**其實真濟 array 填充類的問題，伊的做法攏是先預先予 array 擴容到填充後的大細，然後閣對後壁向頭前進行操作。**

按呢做有兩个好處：

1. 免申請新 array。
2. 對後壁向頭前填充 element，避免了對頭前向後壁填充 element 時，逐擺添加 element 攏愛共添加 element 了後的所有 element 向後壁振動的問題。

C++ 程式碼像下跤按呢：

```CPP
#include<iostream>
using namespace std;
int main() {
    string s;
    while (cin >> s) {
        int count = 0; // 統計數字的個數
        int sOldSize = s.size();
        for (int i = 0; i < s.size(); i++) {
            if (s[i] >= '0' && s[i] <= '9') {
                count++;
            }
        }
        // 擴充 string s 的大小，也就是逐个空格替換做 "number" 了後的大小
        s.resize(s.size() + count * 5);
        int sNewSize = s.size();
        // 對後壁向頭前共空格替換做 "number"
        for (int i = sNewSize - 1, j = sOldSize - 1; j < i; i--, j--) {
            if (s[j] > '9' || s[j] < '0') {
                s[i] = s[j];
            } else {
                s[i] = 'r';
                s[i - 1] = 'e';
                s[i - 2] = 'b';
                s[i - 3] = 'm';
                s[i - 4] = 'u';
                s[i - 5] = 'n';
                i -= 5;
            }
        }
        cout << s << endl;
    }
}


```

* Time complexity：O(n)
* Space complexity：O(1)

這陣算上本題，咱已經做了七道雙指標相關的題目矣，分別是：

* [27.移除 element](./0027.移除元素.md)
* [15.三數之和](./0015.三數之和.md)
* [18.四數之和](./0018.四數之和.md)
* [206.翻轉linked list](./0206.反轉鏈接串列.md)
* [142.環形 linked list II](./0142.環形鏈接串列II.md)
* [344.reverse string](./0344.反轉字串.md)

## 拓展

遮嘛共逐家拓展一下 string 佮 array 有啥物差別，

string 是若干 character 組成的有限 sequence，嘛會使理解為是一个 character array，毋過真濟語言對 string 做了特殊的規定，接下來我來講一下 C/C++ 中的 string。

佇 C 語言中，共一个 string 存入一个 array 時，嘛共結束 character '\0' 存入 array，並以此作為該 string 是毋是結束的標誌。

例如這段程式碼：

```
char a[5] = "asd";
for (int i = 0; a[i] != '\0'; i++) {
}
```

佇 C++ 中，提供一个 string class，string 類別會提供 size interface，會使用來判斷 string 類別 string 是毋是結束，就免 '\0' 來判斷是毋是結束。

例如這段程式碼:

```
string a = "asd";
for (int i = 0; i < a.size(); i++) {
}
```

按呢 vector< char > 佮 string 閣有啥物區別呢？

其實佇基本操作頂面無區別，毋過 string 提供閣較濟 string 處理的相關介面，例如 string 多載了 +，而 vector 煞無。

所以想欲處理 string，咱猶是會定義一个 string type。


## 其他語言版本

### C：

### Java：


### Go：



### Python：

### JavaScript:


### TypeScript：


### Swift:


### Scala:


### PHP：


### Rust:



