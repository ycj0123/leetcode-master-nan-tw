* [做專案（多个 C++、Java、Go、測開、front end 專案）](https://www.programmercarl.com/other/kstar.html)
* [刷 algorithm（兩個月高強度學 algorithm）](https://www.programmercarl.com/xunlian/xunlianying.html)
* [背八股（40 天挑戰高頻面試題）](https://www.programmercarl.com/xunlian/bagu.html)




# Greedy algorithm：根據身高重建 queue（續集）

佇講解[greedy algorithm：根據身高重建 queue](./0406.根據身高重建隊列.md)內底，咱提著了使用 vector（C++ 內底的 dynamic array）來進行 insert 操作是費時的。

遮專門寫一篇文章來詳細講一講這个問題。

使用 vector 的程式碼像下跤按呢：

```CPP
// 版本一，使用 vector（dynamic array）
class Solution {
public:
    static bool cmp(const vector<int> a, const vector<int> b) {
        if (a[0] == b[0]) return a[1] < b[1];
        return a[0] > b[0];
    }
    vector<vector<int>> reconstructQueue(vector<vector<int>>& people) {
        sort (people.begin(), people.end(), cmp);
        vector<vector<int>> que;
        for (int i = 0; i < people.size(); i++) {
            int position = people[i][1];
            que.insert(que.begin() + position, people[i]);
        }
        return que;
    }
};

```

耗時像下跤按呢：
![vectorinsert](../pics/algo/20201218203611181.png)

伊直觀頂懸來看 array 的 insert 操作是 O(n) 的，整體程式碼的 time complexity 是 O(n^2)。

按呢一分析敢若佮版本二 linked list 實作的 time complexity 是相仝的啊，為啥物提交了後效率會差距遮爾大呢？

```CPP
// 版本二，使用 list（linked list）
class Solution {
public:
    // 身高對大到細排（身高相仝 k 細的徛頭前）
    static bool cmp(const vector<int> a, const vector<int> b) {
        if (a[0] == b[0]) return a[1] < b[1];
        return a[0] > b[0];
    }
    vector<vector<int>> reconstructQueue(vector<vector<int>>& people) {
        sort (people.begin(), people.end(), cmp);
        list<vector<int>> que; // list 底層是 linked list 實作，insert 效率比 vector 懸真濟
        for (int i = 0; i < people.size(); i++) {
            int position = people[i][1]; // insert 到 subscript 為 position 的位置
            std::list<vector<int>>::iterator it = que.begin();
            while (position--) { // 揣 insert 位置
                it++;
            }
            que.insert(it, people[i]);
        }
        return vector<vector<int>>(que.begin(), que.end());
    }
};
```

耗時像下跤按呢：

![使用 linked list](../pics/algo/20201218200756257.png)

逐家攏知影對普通 array 來講，一旦定義了大細就袂當改變，例如 `int a[10];`，這个 array a 上濟干焦會當囥 10 个 element，改袂了的。

對 dynamic array 來講，就是會當毋免關心初始時陣的大細，會當隨意往內底囥 data，按呢耗時的原因就佇 dynamic array 的底層實作。

Dynamic array 為啥物會當無受初始大細的限制，會當隨意 push_back data 呢？

**首先 vector 的底層實作嘛是普通 array**。

vector 的大細有兩个維度，一个是 size 一个是 capacity，size 就是咱平時用來 traversal vector 時陣用的，例如：

```
for (int i = 0; i < vec.size(); i++) {

}
```

而 capacity 是 vector 底層 array（就是普通 array）的大細，capacity 並無一定就是 size。

當 insert data 的時陣，若是已經較大 capacity，capacity 會成倍擴容，但對外暴露的 size 其實干焦是 +1。

按呢既然 vector 底層實作是普通 array，按怎擴容的？

就是重新申請一个大細是原 array 二倍的 array，然後共 data 攏複製過去，並釋放原 array memory。（著，就是遮爾原始粗暴的方法！）

舉一个例，如圖：
![vector原理](../pics/algo/20201218185902217.png)

原 vector 內底的 size 佮 capacity 相仝攏是 3，initialization 為 1 2 3，這時陣欲 push_back 一个 element 4。

按呢底層其實就愛申請一个大細為 6 的普通 array，並且共原 element 複製過去，釋放原 array memory，**注意圖內底層 array 的 memory 起始 address 已經變矣**。

**同時嘛注意這時陣 capacity 佮 size 的變化，關鍵的所在我攏標紅矣**。

而佇[greedy algorithm：根據身高重建 queue](./0406.根據身高重建隊列.md)內底，咱使用 vector 來做 insert 的操作，這時陣逐家可能會發現，**雖然表面頂懸複雜度是 O(n^2)，毋過其底層攏毋知影額外做了偌濟擺全量複製矣，所以算上 vector 的底層複製，整體 time complexity 會當認為是 O(n^2 + t × n) 級別的，t 是底層複製的次數**。

按呢敢毋是會當直接確定好 vector 的大細，無予伊佇動態擴容矣，例如佇[greedy algorithm：根據身高重建 queue](./0406.根據身高重建隊列.md)內底已經給出了有 `people.size` 遮爾濟的人，會當定義好一个固定大細的 vector，按呢咱就會當控制 vector，無予伊底層動態擴容。

這種方法需要家己 simulation insert 的操作，毋干焦無直接 call insert interface 遐爾方便，需要手動模擬 insert 操作，而且效率嘛無懸！

手動模擬的過程其實毋是真簡單的，需要真濟細節，我粗略寫了一个版本，像下跤按呢：

```CPP
// 版本三
// 使用 vector，毋過無予伊動態擴容
class Solution {
public:
    static bool cmp(const vector<int> a, const vector<int> b) {
        if (a[0] == b[0]) return a[1] < b[1];
        return a[0] > b[0];
    }
    vector<vector<int>> reconstructQueue(vector<vector<int>>& people) {
        sort (people.begin(), people.end(), cmp);
        vector<vector<int>> que(people.size(), vector<int>(2, -1));
        for (int i = 0; i < people.size(); i++) {
            int position = people[i][1];
            if (position == que.size() - 1) que[position] = people[i];
            else { // 共 insert 位置後壁的 element 整體向後移
                for (int j = que.size() - 2; j >= position; j--) que[j + 1] = que[j];
                que[position] = people[i];
            }
        }
        return que;
    }
};
```

耗時像下跤按呢：

![vector手動模擬insert](../pics/algo/20201218200626718.png)

這份程式碼就是無予 vector 動態擴容，全程咱家己模擬 insert 的操作，逐家嘛會當直觀地看出是一个 O(n^2) 的方法矣。

但這份程式碼佇 LeetCode 頂懸統計的耗時甚至比版本一的猶懸，咱攏無予伊動態擴容矣，為啥物耗時閣較懸了呢？

一方面是 LeetCode 的耗時統計本來就無啥準，忽懸忽低的，干焦會當測個大概。

另一方面：可能是就算避免了 vector 的底層擴容，但這个固定大細的 array，逐擺向後移動 element assignment 的次數比方法一內底移動 assignment 的次數欲濟真濟。

因為方法一內底一開始 array 是真細的，insert 操作，向後移動 element 次數較少，即使有偶爾的擴容操作。而方法三逐擺攏是按照最大 array 規模向後移動 element 的。

所以對兩種使用 array 的方法一佮方法三來講，嘛無好確定啥人優，但一定攏無使用法二 linked list 的效率懸！

一波分析了後，對[greedy algorithm：根據身高重建 queue](./0406.根據身高重建隊列.md)來講，逐家就安心使用 linked list 吧！莫折騰矣，親像我替逐家折騰了一下。

## 總結

逐家應該發現矣，programming language 內底一个普通 container 的 insert、delete 的使用，攏可能對寫出來的 algorithm 有真大影響！

若是拋開語言談 algorithm，除非從來無用程式碼寫 algorithm 純分析，**無的話，語言功底無到位 O(n) 的 algorithm 會當寫出 O(n^2) 的效能**。

相信佇遮學習 algorithm 的讀者們，攏是想欲佇軟體產業長遠發展的，攏是欲從事程式設計的工課，按呢一定要深耕好一門 programming language，這个非常重要！


## 其他語言版本

### Rust

```rust
// 版本二，使用 list（linked list）
use std::collections::LinkedList;
impl Solution{
    pub fn reconstruct_queue(mut people: Vec<Vec<i32>>) -> Vec<Vec<i32>> {
        let mut queue = LinkedList::new();
        people.sort_by(|a, b| {
            if a[0] == b[0] {
                return a[1].cmp(&b[1]);
            }
            b[0].cmp(&a[0])
        });
        queue.push_back(people[0].clone());
        for v in people.iter().skip(1) {
            if queue.len() > v[1] as usize {
                let mut back_link = queue.split_off(v[1] as usize);
                queue.push_back(v.clone());
                queue.append(&mut back_link);
            } else {
                queue.push_back(v.clone());
            }
        }
        queue.into_iter().collect()
    }
}
```

### Go

Go 內底 slice 的 `append` 操作佮 C++ 內底 vector 的擴容機制基本相仝。

講是基本呢，其實是因為逐家平時刷題佮工課中拄著的 data 袂特別大。

具體來講，當目前 slice 的長度較細 **1024** 時，執行 `append` 操作，新 slice 的 capacity 會變成目前的 2 倍；而當 slice 長度較大抑是平平 **1024** 時，slice 的擴容變成了逐擺增加目前 slice 長度的 **1/4**。

佇 Go Slice 的底層實作內底，若是 capacity 無夠時，會做一个 reslice 的操作，底層 array 嘛會重新予複製到另外一塊 memory 區域內底，所以 `append` 一个 element，無一定是 O(1)，嘛可能是 O(n) 喔。



