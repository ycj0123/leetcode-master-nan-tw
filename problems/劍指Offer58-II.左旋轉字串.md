* [做專案（多个 C++、Java、Go、測試開發、front end 專案）](https://www.programmercarl.com/other/kstar.html)
* [刷 algorithm（兩個月高強度學 algorithm）](https://www.programmercarl.com/xunlian/xunlianying.html)
* [背面試必考題（八股文）（40 天挑戰高頻面試題）](https://www.programmercarl.com/xunlian/bagu.html)


# 右旋 string

LeetCode 已經共劍指 Offer 題目下架，所以佇 KamaCoder 頂面共逐家提供類似的題目來練習

[KamaCoder 題目連結](https://kamacoder.com/problempage.php?pid=1065)

string 的右旋轉操作是共 string 尾部的若干個 character 轉移到 string 的頭前。給定一个 string s 佮一个 positive integer k，請編寫一个 function，共 string 中的後壁 k 个 character 徙到 string 的頭前，實作 string 的右旋轉操作。

例如，對輸入 string "abcdefg" 佮 integer 2 來講，function 應該共伊轉換做 "fgabcde"。

輸入：輸入攏總包含兩行，第一行為一个 positive integer k，代表右旋轉的位數。第二行為 string s，代表需要旋轉的 string。

輸出：輸出攏總一行，為進行了右旋轉操作後的 string。

例輸入：

```
2
abcdefg 
``` 

例輸出：

```
fgabcde
```

data 範圍：1 <= k < 10000, 1 <= s.length < 10000;


## 解題思路

為著予本題閣較有意義，提升一下本題難度：**袂當申請額外空間，干焦會使佇本 string 頂面操作**。（Java 袂當佇 string 頂面修改，所以使用 Java 一定愛開闢新空間）

袂當使用額外空間的話，simulation 佇本 string 操作欲實作右旋轉 string 的功能猶是有寡困難的。

按呢咱會使想一下頂一題目[string：花式reverse還不夠！](./0151.反轉字串裡的單詞.md)中講過，使用整體 reverse + 局部 reverse 就會當實作 reverse 單字順序的目的。


本題中，咱需要共 string 右移 n 位，string 等於是分成了兩个部分，若是 n 為 2，string 等於是分成了兩个部分，如圖：（length 為 string 長度）

![](../pics/algo/20231106170143.png)


右移 n 位，就是共第二段囥佇頭前，第一段囥佇後壁，先無考慮內底 character 的順序，是毋是整體倒序就好矣。如圖：

![](../pics/algo/20231106171557.png)

這陣第一段佮第二段的順序是咱想欲的，但內底的 character 位置予咱倒序矣，按呢這陣咱閣共第一段佮第二段內底的 character 閣倒序一擺，按呢 character 順序毋就正確矣。如圖：

![](../pics/algo/20231106172058.png)

其實，思路就是透過整體倒序，共兩段 substring 順序顛倒，兩段 substring 內底的 character 閣倒序一擺，**負負得正**，按呢就無影響 substring 內底 character 的順序矣。

整體程式碼像下跤按呢：

```CPP 
// 版本一
#include<iostream>
#include<algorithm>
using namespace std;
int main() {
    int n;
    string s;
    cin >> n;
    cin >> s;
    int len = s.size(); // 獲取長度

    reverse(s.begin(), s.end()); // 整體 reverse
    reverse(s.begin(), s.begin() + n); // 先 reverse 頭前一段，長度 n
    reverse(s.begin() + n, s.end()); // 閣 reverse 後壁一段

    cout << s << endl;

} 
```

按呢整體 reverse 的操作囥佇下底，先局部 reverse 會使抑袂使？

會使的，毋過，愛記得控制好局部 reverse 的長度，若是先局部 reverse，按呢先 reverse 的 substring 長度就是 len - n，如圖：

![](../pics/algo/20231106172534.png)

程式碼像下跤按呢：

```CPP
// 版本二 
#include<iostream>
#include<algorithm>
using namespace std;
int main() {
    int n;
    string s;
    cin >> n;
    cin >> s;
    int len = s.size(); // 獲取長度
    reverse(s.begin(), s.begin() + len - n); // 先 reverse 頭前一段，長度 len-n，注意遮是佮版本一的差別
    reverse(s.begin() + len - n, s.end()); // 閣 reverse 後壁一段
    reverse(s.begin(), s.end()); // 整體 reverse
    cout << s << endl;

}
```


## 延伸

逐家佇做劍指 Offer 的時陣，會發現劍指 Offer 的題目是左 reverse，按呢左 reverse 佮右 reverse 有啥物差別呢？

其實思路是一模仝款的，就是 reverse 的 interval 無仝爾爾。若是本題是左旋轉 n，按呢實作程式碼像下跤按呢：

```CPP
#include<iostream>
#include<algorithm>
using namespace std;
int main() {
    int n;
    string s;
    cin >> n;
    cin >> s;
    int len = s.size(); // 獲取長度
    reverse(s.begin(), s.begin() + n); //  reverse 第一段長度為 n 
    reverse(s.begin() + n, s.end()); // reverse 第二段長度為 len-n 
    reverse(s.begin(), s.end());  // 整體 reverse
    cout << s << endl;

}
```

逐家會當感受一下這份程式碼佮版本二的差別，其實就是 reverse 的 interval 無仝爾爾。

按呢左旋轉的話，會使袂使先整體 reverse，例如像版本一按呢呢？

當然會使。




## 其他程式語言版本

### Java：



### Python: 


### Go：


### JavaScript：


### TypeScript：


### Swift:



### PHP：


### Scala:


### Rust:



