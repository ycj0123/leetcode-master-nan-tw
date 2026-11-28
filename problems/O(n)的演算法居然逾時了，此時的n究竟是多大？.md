* [做專案（濟个 C++、Java、Go、測開、front end 專案）](https://www.programmercarl.com/other/kstar.html)
* [刷 algorithm（兩個月高強度學 algorithm）](https://www.programmercarl.com/xunlian/xunlianying.html)
* [背八股（40 工挑戰高頻面試題）](https://www.programmercarl.com/xunlian/bagu.html)


# 程式提交了後為啥物會 time out？O(n) 的 algorithm 會 time out，n 究竟是偌大？



寡同學可能對 computer 運行的速度猶無概念，就是感覺 computer 運行速度應該會真緊，按呢佇 LeetCode 頂面做 algorithm 題目的時陣為啥物會 time out 呢？

computer 究竟 1s 會當執行偌濟擺操作呢？紲落來探討一下這个問題。

## time out 是按怎一回事

![程序 time out](../pics/algo/20200729112716117.png)

逐家佇 LeetCode 頂面練習 algorithm 的時陣應該攏拄過一種 bug 是「time out」。

也就是講程式運行的時間超過了規定的時間，一般 OJ（online judge）的 time out 時間就是 1s，也就是 test case data 輸入了後上濟愛 1s 內底得著結果，暫時猶無清楚 LeetCode 的判題規則，下底為著方便講解，暫定 time out 時間就是 1s。

若是寫出了一个 O(n) 的 algorithm，其實會當估算出來 n 是偌大的時陣 algorithm 的執行時間就會超過 1s 矣。

若是 n 的規模已經夠予 O(n) 的 algorithm 運行時間超過了 1s，就應該考慮 log(n) 的解法矣。

## 對硬體 configuration 看 computer 的效能

computer 的運算速度主要看 CPU 的 configuration，以 2015 年 MacPro 為例，CPU configuration：2.7 GHz Dual-Core Intel Core i5。

也就是 2.7 GHz 雙核 i5 處理器，GHz 是指啥物呢，1Hz = 1/s，1Hz 是 CPU 的一擺脈衝（會當理解做一擺改變狀態，嘛叫做時脈週期），稱之為赫茲，按呢 1GHz 平平偌濟赫茲呢

* 1GHz（吉赫）= 1000MHz（兆赫）
* 1MHz（兆赫）= 1 百萬赫茲

所以 1GHz = 10 億 Hz，表示 CPU 會當一秒脈衝 10 億擺（有 10 億个時脈週期），遮毋通簡單理解一个時脈週期就是一擺 CPU 運算。

例如 1 + 2 = 3，CPU 愛執行四擺才會當完成這个操作，步驟一：共 1 囥入去 register，步驟二：共 2 囥入去 register，步驟三：做加法，步驟四：保存 3。


而且 computer 的 CPU 嘛袂干焦運行佇咱家己寫的程式頂面，同時 CPU process 任務等等，咱的程式干焦是其中的一个處理程序爾爾。


所以咱的程式佇 computer 頂面究竟 1s 真正會當執行偌濟擺操作呢？

## 做一个測試實驗

佇寫測試程式測 1s 內底處理偌大數量級 data 的時陣，有三點需要注意：

* CPU 執行逐條指令所需的時間實際上並無仝，例如 CPU 執行加法佮乘法操作的耗時實際上攏是無仝的。
* 這馬大多 computer 系統的 memory 管理攏有 cache 技術，所以頻繁存取相仝 address 的 data 佮存取無相鄰 element 所需的時間嘛是無仝的。
* computer 同時運行濟个程式，逐个 thread 佇搶佔資源。

儘管有真濟因素影響，毋過猶是會當對家己程式的運行時間有一个大體的評估。

引用《algorithm 4》內底的一段話：

* 火箭科學家需要大致知影一枚試射火箭的著陸點是佇大海內底抑是佇城市中；
* 醫學研究者需要知影一擺藥物測試是會刣死抑是會治好實驗對象；

所以**任何開發 computer 程式的 software engineer 攏應該會當估計這个程式的運行時間是一秒鐘抑是一年**。

這个是上基本的，所以以上誤差就毋算啥物代誌矣。

以下以 C++ 程式碼為例：

測試硬體：2015 年 MacPro，CPU configuration：2.7 GHz Dual-Core Intel Core i5

實作三个 function，time complexity 分別是 O(n) , O(n^2), O(nlog n)，使用加法運算來統一測試。

```CPP
// O(n)
void function1(long long n) {
    long long k = 0;
    for (long long i = 0; i < n; i++) {
        k++;
    }
}

```

```CPP
// O(n^2)
void function2(long long n) {
    long long k = 0;
    for (long long i = 0; i < n; i++) {
        for (long j = 0; j < n; j++) {
            k++;
        }
    }

}
```

```CPP
// O(nlogn)
void function3(long long n) {
    long long k = 0;
    for (long long i = 0; i < n; i++) {
        for (long long j = 1; j < n; j = j*2) { // 注意遮 j=1
            k++;
        }
    }
}

```

來看一下這三个 function 隨著 n 的規模變化，耗時會產生偌大的變化，先測 function1，就共 function2 佮 function3 comment 掉

```CPP
int main() {
    long long n; // data 規模
    while (1) {
        cout << "輸入n：";
        cin >> n;
        milliseconds start_time = duration_cast<milliseconds >(
            system_clock::now().time_since_epoch()
        );
        function1(n);
//        function2(n);
//        function3(n);
        milliseconds end_time = duration_cast<milliseconds >(
            system_clock::now().time_since_epoch()
        );
        cout << "耗時:" << milliseconds(end_time).count() - milliseconds(start_time).count()
            <<" ms"<< endl;
    }
}
```

來看一下運行的效果，像下跤按呢圖：

![程序 time out2](../pics/algo/20200729200018460.png)

O(n) 的 algorithm，1s 內底大概 computer 會當運行 5 * (10^8) 擺計算，會當推測一下 O(n^2) 的 algorithm 應該 1s 會當處理的數量級的規模是 5 * (10^8) 開根號，實驗 data 像下跤按呢。

![程序 time out3](../pics/algo/2020072919590970.png)

O(n^2) 的 algorithm，1s 內底大概 computer 會當運行 22500 擺計算，驗證了拄仔的推測。

閣推測一下 O(nlogn) 的話，1s 會當處理的 data 規模是啥物呢？

理論上應該是比 O(n) 少一个數量級，因為 logn 的複雜度其實是真緊，看一下實驗 data。

![程序 time out4](../pics/algo/20200729195729407.png)

O(nlogn) 的 algorithm，1s 內底大概 computer 會當運行 2 * (10^7) 擺計算，符合預期。

這是佇我個人 PC 頂面測出來的 data，袂當講是十分精確，毋過數量級是差無濟的，逐家嘛會當佇家己的 computer 頂面測一下。

**整體 test data 整理像下跤按呢：**

![程序 time out1](../pics/algo/20201208231559175.png)

抑若 O(log n) 佮 O(n^3) 等等這寡 time complexity 佇 1s 內底會當處理偌大的 data 規模，逐家會當家己寫一寫程式碼去測一下矣。

## 完整測試程式碼

```CPP
#include <iostream>
#include <chrono>
#include <thread>
using namespace std;
using namespace chrono;
// O(n)
void function1(long long n) {
    long long k = 0;
    for (long long i = 0; i < n; i++) {
        k++;
    }
}

// O(n^2)
void function2(long long n) {
    long long k = 0;
    for (long long i = 0; i < n; i++) {
        for (long j = 0; j < n; j++) {
            k++;
        }
    }

}
// O(nlogn)
void function3(long long n) {
    long long k = 0;
    for (long long i = 0; i < n; i++) {
        for (long long j = 1; j < n; j = j*2) { // 注意遮 j=1
            k++;
        }
    }
}
int main() {
    long long n; // data 規模
    while (1) {
        cout << "輸入n：";
        cin >> n;
        milliseconds start_time = duration_cast<milliseconds >(
            system_clock::now().time_since_epoch()
        );
        function1(n);
//        function2(n);
//        function3(n);
        milliseconds end_time = duration_cast<milliseconds >(
            system_clock::now().time_since_epoch()
        );
        cout << "耗時:" << milliseconds(end_time).count() - milliseconds(start_time).count()
            <<" ms"<< endl;
    }
}


```

## 總結

本文詳細分析了佇 LeetCode 頂面做題程式為啥物會有 time out，以及對硬體 configuration 頂面大體知影 CPU 的執行速度，然後親自做一个實驗來看看 O(n) 的 algorithm，走一秒鐘，這个 n 究竟是偌大，最後予出無仝 time complexity，一秒內底會當運算出來的 n 的大細。

建議讀者們嘛攏家己做一做實驗，測一測，看覓仔是毋是佮我測出來的結果差無濟。

按呢，逐家應該對程式 time out 時陣的 data 規模有一个整體的捌矣。




