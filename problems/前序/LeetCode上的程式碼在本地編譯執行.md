# LeetCode 頂面的程式碼想欲佇本地 compile 執行？


真濟錄友攏問過我一个問題，就是 LeetCode 頂面的程式碼按怎佇本地 compile 執行？

其實佇程式碼隨想錄刷題群組內底也定定出現這个場景，就是錄友發一段程式碼上來，問逐家這个程式碼按怎有問題？若是我看著矣一般我的回覆：攏是共彼幾个 variable 抑是 array 印出一下看覓對無，就知影矣。

然後錄友就問矣：按怎印出 log 呢？

其實佇 LeetCode 頂面印出日誌也誠方便的，我一般 debugging 就是直接佇 LeetCode 頂面印出日誌，偶爾需要共程式碼貼到本地來執行，添加日誌 debug 一下。

佇 LeetCode 頂面直接印出日誌，這个就免講，C++ 的話想欲印啥物直接 `cout` 啥物著會使矣。

我來講一講 LeetCode 程式碼按怎佇本地執行。

畢竟咱逐工用 LeetCode 刷題，也應該知影 LeetCode 頂面的程式碼按怎佇本地 compile 執行。

其實誠簡單的，逐家看一擺就會曉矣。

我提咱拄講過的這道題 [dynamic programming：使用最小花費爬樓梯](../0746.使用最小花費爬楼梯.md) 來做示範。

LeetCode 746. 使用最小花費爬樓梯，完整的會當直接佇本地執行的 C++ 程式碼像下跤按呢：

```CPP
#include <iostream>
#include <vector>
using namespace std;

class Solution {
public:
    int minCostClimbingStairs(vector<int>& cost) {
        vector<int> dp(cost.size());
        dp[0] = cost[0];
        dp[1] = cost[1];
        for (int i = 2; i < cost.size(); i++) {
            dp[i] = min(dp[i - 1], dp[i - 2]) + cost[i];
        }
        return min(dp[cost.size() - 1], dp[cost.size() - 2]);
    }
};

int main() {
    int a[] = {1, 100, 1, 1, 1, 100, 1, 1, 100, 1};
    vector<int> cost(a, a + sizeof(a) / sizeof(int));
    Solution solution;
    cout << solution.minCostClimbingStairs(cost) << endl;
}
```

逐家會當提去走一擺，直接貼到 compiler 頂面著行矣。

我用的是 Linux 下 gcc 來 compile 的，估計貼到其他 compiler 也無問題。

程式碼中會當看出，其實就是定義一个 `main` function，構造一个輸入範例，然後定義一个 `solution` variable，呼叫 `minCostClimbingStairs` function 著會使矣。

這時陣逐家就會當隨意構造 test data，然後想欲按怎印出日誌就按怎印出日誌，無揣袂出的 bug。






-----------------------
<div align="center"><img src='../../pics/algo/01二维码.jpg' width=450> </img></div>