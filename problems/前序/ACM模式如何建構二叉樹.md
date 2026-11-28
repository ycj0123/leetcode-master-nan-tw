
# 佇 LeetCode 頂面按怎家己建構 binary tree 輸入 test case？

**遮共逐家推薦 ACM 模式練習網站**：[kamacoder.com](https://kamacoder.com)，共頂面的題目刷了，ACM 模式就無問題矣。

定定有錄友問，binary tree 的題目中輸入 test case 佇 ACM 模式下面應該欲按怎建構呢？

LeetCode 頂面的題目，輸入 test case 就予一个 array，按怎就會當建構成 binary tree 呢？

這擺就共逐家好好仔講一擺！

就提最近公眾號（WeChat Official Account）頂面 binary tree 的打卡題目來講：

[538.共 binary search tree 轉換做累加樹](https://mp.weixin.qq.com/s/rlJUFGCnXsIMX0Lg-fRpIw)

伊的輸入 test case，就是用一隻 array 來表述 binary tree，像下跤按呢：

![](../../pics/algo/20210914222335.png)

一直綴著公眾號學 algorithm 的錄友應該知影，我佇 [binary tree：建構 binary tree 登場！](https://mp.weixin.qq.com/s/Dza-fqjTyGrsRw4PWNKdxA)，已經講過，**干焦 inorder 佮 postorder，以及 inorder 佮 preorder 會當確定一欉唯一的 binary tree。preorder 佮 postorder 是袂當確定唯一的 binary tree 的**。

按呢 [538.共 binary search tree 轉換做累加樹](https://mp.weixin.qq.com/s/rlJUFGCnXsIMX0Lg-fRpIw) 的例當中，是按怎一个 sequence（array 抑是 string）就會當確定 binary tree 矣呢？

真明顯，是系統後台直接明確了建構規則。

閣看一擺這个輸入 sequence 佮對應的 binary tree。
![](../../pics/algo/20210914222335.png)

對 binary tree 推導到 sequence，逐家會當發現這就是 level order traversal。

毋過對 sequence 推導到 binary tree，真濟同學就看袂捌矣，這愛按怎轉換呢。

我佇 [有關 binary tree，你該了解這些！](https://mp.weixin.qq.com/s/q_eKfL8vmSbSFcptZ3aeRA) 已經詳細講過，binary tree 會當有兩種儲存方式，一種是 linked storage，另外一種是 sequential storage。

linked storage 就是逐家熟似的 binary tree，用指標指向左右 child node。

sequential storage 就是用一隻 array 來存 binary tree，伊的方式親像圖所示：

![](../../pics/algo/20210914223147.png)

按呢這時陣逐家敢毋是應該知影矣，array 按怎轉化成 binary tree 矣。**若是 father node 的 array index 是 i，按呢伊的左 child node index 就是 i * 2 + 1，右 child node index 就是 i * 2 + 2**。

按呢遮又有同學疑惑矣，遮的我都捌矣，毋過我猶是毋知影應該按怎建構。

來，咱來上程式碼。昨昏暗緊共實作程式碼拍一擺。

具體過程看 comment：

```CPP
// 根據 array 建構 binary tree
TreeNode* construct_binary_tree(const vector<int>& vec) {
    vector<TreeNode*> vecTree (vec.size(), NULL);
    TreeNode* root = NULL;
    // 共輸入數值 array，先轉化做 binary tree node array
    for (int i = 0; i < vec.size(); i++) {
        TreeNode* node = NULL;
        if (vec[i] != -1) node = new TreeNode(vec[i]); // 用 -1 表示 null
        vecTree[i] = node;
        if (i == 0) root = node;
    }
    // traverse 一擺，根據規則左右孩子 assignment 著會使矣
    // 注意遮 結束規則是 i * 2 + 1 < vec.size()，避免 null pointer
    // 是按怎結束規則袂當是 i * 2 + 2 < arr.length 呢?
    // 若是 i * 2 + 2 < arr.length 是 termination condition
    // 按呢 i * 2 + 1 這个符合條件的 node 就去予忽略掉矣
    // 例如 [2,7,9,-1,1,9,6,-1,-1,10] 按呢的一欉 binary tree，最後的 10 就會去予忽略掉
    // traverse 一擺，根據規則左右孩子 assignment 著會使矣
           
    for (int i = 0; i * 2 + 1 < vec.size(); i++) {
        if (vecTree[i] != NULL) {
            // sequential storage 轉 linked storage 關鍵 logic
            vecTree[i]->left = vecTree[i * 2 + 1];
            if(i * 2 + 2 < vec.size())
            vecTree[i]->right = vecTree[i * 2 + 2];
        }
    }
    return root;
}
```

這个 function 最後 return 的指標就是 root node 的指標，這就是傳入 binary tree 的格式矣，也就是 LeetCode 頂面的 test case 輸入格式，親像圖：

![](../../pics/algo/20210914224422.png)

也有袂少同學佇做 ACM 模式的題目，就定定疑惑：

* 予我傳入數值，我會曉！
* 予我傳入 array，我會曉！
* 予我傳入 linked list，我也會曉！
* **予我傳入 binary tree，我憒去矣，啥？傳入 binary tree？binary tree 按怎傳？**

其實傳入 binary tree，就是傳入 binary tree 的 root node 的指標，佮傳入 linked list 攏是仝一个 logic。

這款現象主要就是逐家對 ACM 模式傷過生份，講實在的，ACM 模式才真正咧考驗程式碼能力（注意毋是 algorithm 能力），而 LeetCode 的核心程式碼模式總有一種無夠徹底的感覺。

所以，若是逐家對 ACM 模式無夠了解，一定愛較捷去練習！

按呢頂面的程式碼，咱根據 array 建構 binary tree，紲落來咱閣共這欉 binary tree 印出來，看覓敢是咱輸入的 binary tree 結構，遮就用著了 level order traversal，咱佇 [binary tree：level order traversal 登場！](https://mp.weixin.qq.com/s/4-bDKi7SdwfBGRm9FYduiA) 中講過。


完整測試程式碼像下跤按呢：

```CPP
#include <iostream>
#include <vector>
#include <queue>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left;
    TreeNode *right;
    TreeNode(int x) : val(x), left(NULL), right(NULL) {}
};

// 根據 array 建構 binary tree
TreeNode* construct_binary_tree(const vector<int>& vec) {
    vector<TreeNode*> vecTree (vec.size(), NULL);
    TreeNode* root = NULL;
    for (int i = 0; i < vec.size(); i++) {
        TreeNode* node = NULL;
        if (vec[i] != -1) node = new TreeNode(vec[i]);
        vecTree[i] = node;
        if (i == 0) root = node;
    }
    for (int i = 0; i * 2 + 1 < vec.size(); i++) {
        if (vecTree[i] != NULL) {
            vecTree[i]->left = vecTree[i * 2 + 1];
            if(i * 2 + 2 < vec.size())
            vecTree[i]->right = vecTree[i * 2 + 2];
        }
    }
    return root;
}

// 照 level order 印出 binary tree
void print_binary_tree(TreeNode* root) {
    queue<TreeNode*> que;
    if (root != NULL) que.push(root);
    vector<vector<int>> result;
    while (!que.empty()) {
        int size = que.size();
        vector<int> vec;
        for (int i = 0; i < size; i++) {
            TreeNode* node = que.front();
            que.pop();
            if (node != NULL) {
                vec.push_back(node->val);
                que.push(node->left);
                que.push(node->right);
            }
            // 遮的處理 logic 是為著欲共 null node 印出來，用 -1 表示 null
            else vec.push_back(-1);
        }
        result.push_back(vec);
    }
    for (int i = 0; i < result.size(); i++) {
        for (int j = 0; j < result[i].size(); j++) {
            cout << result[i][j] << " ";
        }
        cout << endl;
    }
}

int main() {
    // 注意本程式碼無考慮輸入 exception data 的情況
    // 用 -1 來表示 null
    vector<int> vec = {4,1,6,0,2,5,7,-1,-1,-1,3,-1,-1,-1,8};
    TreeNode* root = construct_binary_tree(vec);
    print_binary_tree(root);
}

```

會當看出咱傳入的 array 是：`{4,1,6,0,2,5,7,-1,-1,-1,3,-1,-1,-1,8}`，遮是用 -1 來表示 `null`，

佮 [538.共 binary search tree 轉換做累加樹](https://mp.weixin.qq.com/s/rlJUFGCnXsIMX0Lg-fRpIw) 中的輸入是仝款的

![](../../pics/algo/20210914222335.png)

遮可能又有同學疑惑，你這無仝款啊，題目是 `null`，你是按怎用 -1。

用 -1 表示 `null` 是為著方便舉例，若是硬欲佮 LeetCode 輸入一模一樣的，就是簡單的 string 處理，共 `null` 替換做 -1 著好矣。

閣來看測試程式碼輸出的效果：

![](../../pics/algo/20210914230045.png)

會當看出佮題目中輸入 test case 這張圖是一模一樣的。干焦題目中圖無共 null node 畫出來爾爾。

![](../../pics/algo/20210914230118.png)

逐家會使提我的程式碼去測試一下，走一擺看覓。

**注意：我的測試程式碼，並無處理輸入 exception 的情況（例如輸入 empty array 之類的），處理各種輸入 exception，逐家會當家己去練練**。


# 總結

逐家會當發現，這个問題其實涉及真濟知識點，而遮的知識點其實我佇文章內底攏講過，而且是詳細咧講過，若是逐家會當共遮的知識點捒做伙，真容易解決心內的疑惑矣。

毋過是按怎真濟錄友攏無想著這个程度呢。

這也是我反覆強調，**《程式碼隨想錄》頂面的題目佮理論基礎，上少愛詳細刷兩擺**。

**[知識星球](https://mp.weixin.qq.com/s/QVF6upVMSbgvZy8lHZS3CQ)** 內底有的錄友已經開始刷第三擺：

![](../../pics/algo/20210727234031.png)

干焦做過一擺，真正就是捌了一點仔皮毛，第二擺刷才真正對逐个題目有較深入的理解，也會了解我是按怎欲按呢安排刷題的順序矣。

**攏是卡哥的良苦用心啊！**


# 其他語言版本


## Java 

```Java
public class Solution {
    // node 類別
    static class TreeNode {
        // node value
        int val;
        
        // 左 node
        TreeNode left;

        // 右 node
        TreeNode right;

        // node 的 constructor（預設左右 node 攏是 null）
        public TreeNode(int x) {
            this.val = x;
            this.left = null;
            this.right = null;
        }
    }
    
    /**
     * 根據 array 建構 binary tree
     * @param arr tree 的 array 表示
     * @return 建構成功後 tree 的 root node
     */
    public TreeNode constructBinaryTree(final int[] arr) {
        // 建構佮原 array 仝款的 tree node list
        List<TreeNode> treeNodeList = arr.length > 0 ? new ArrayList<>(arr.length) : null;
        TreeNode root = null;
        // 共輸入數值 array，先轉化做 binary tree node list
        for (int i = 0; i < arr.length; i++) {
            TreeNode node = null;
            if (arr[i] != -1) { // 用 -1 表示 null
                node = new TreeNode(arr[i]);
            }
            treeNodeList.add(node);
            if (i == 0) {
                root = node;
            }
        }
        // traverse 一擺，根據規則左右孩子 assignment 著會使矣
        // 注意遮 結束規則是 i * 2 + 1 < arr.length，避免 null pointer
        // 是按怎結束規則袂當是 i * 2 + 2 < arr.length 呢?
        // 若是 i * 2 + 2 < arr.length 是 termination condition
        // 按呢 i * 2 + 1 這个符合條件的 node 就去予忽略掉矣
        // 例如 [2,7,9,-1,1,9,6,-1,-1,10] 按呢的一欉 binary tree，最後的 10 就會去予忽略掉
        for (int i = 0; i * 2 + 1 < arr.length; i++) {
            TreeNode node = treeNodeList.get(i);
            if (node != null) {
                // sequential storage 轉 linked storage 關鍵 logic
                node.left = treeNodeList.get(2 * i + 1);
                // 閣再判斷一下 無忽略任何一粒 node
                if(i * 2 + 2 < arr.length)
                node.right = treeNodeList.get(2 * i + 2);
            }
        }
        return root;
    }
}
```


## Python 

```Python
class TreeNode:
    def __init__(self, val = 0, left = None, right = None):
        self.val = val
        self.left = left
        self.right = right


# 根據 array 建構 binary tree

def construct_binary_tree(nums: []) -> TreeNode:
    if not nums: 
        return None
    # 用來存放建構好的 node
    root = TreeNode(-1)
    Tree = []
    # 共 array element 全部轉化做 tree node
    for i in range(len(nums)):
        if nums[i]!= -1:
            node = TreeNode(nums[i])
        else:
            node = None
        Tree.append(node)
        if i == 0:
            root = node
    # 直接判斷 2*i+2<len(Tree) 會漏掉 2*i+1=len(Tree)-1 的情況
    for i in range(len(Tree)):
        if Tree[i] and 2 * i + 1 < len(Tree):
            Tree[i].left = Tree[2 * i + 1]
            if 2 * i + 2 < len(Tree):
                Tree[i].right = Tree[2 * i + 2]
    return root



# algorithm：inorder traversal binary tree

class Solution:
    def __init__(self):
        self.T = []
    def inorder(self, root: TreeNode) -> []:
        if not root:
            return 
        self.inorder(root.left)
        self.T.append(root.val)
        self.inorder(root.right)
        return self.T



# 驗證建立 binary tree 的有效性，binary sort tree 的 inorder traversal 應該愛照順序排列

test_tree = [3, 1, 5, -1, 2, 4 ,6]
root = construct_binary_tree(test_tree)
A = Solution()
print(A.inorder(root))
```


## Go 

```Go
package main

import "fmt"

type TreeNode struct {
    Val   int
    Left  *TreeNode
    Right *TreeNode
}

func constructBinaryTree(array []int) *TreeNode {
    var root *TreeNode
    nodes := make([]*TreeNode, len(array))

    // initialization binary tree node
    for i := 0; i < len(nodes); i++ {
	var node *TreeNode
	if array[i] != -1 {
	    node = &TreeNode{Val: array[i]}
	}
	nodes[i] = node
	if i == 0 {
	    root = node
	}
    }
    // 串聯 node
    for i := 0; i*2+2 < len(array); i++ {
        if nodes[i] != nil {
	    nodes[i].Left = nodes[i*2+1]
	    nodes[i].Right = nodes[i*2+2]
	}
    }
    return root
}

func printBinaryTree(root *TreeNode, n int) {
    var queue []*TreeNode
    if root != nil {
	queue = append(queue, root)
    }

    result := []int{}
    for len(queue) > 0 {
	for j := 0; j < len(queue); j++ {
	    node := queue[j]
	    if node != nil {
		result = append(result, node.Val)
		queue = append(queue, node.Left)
		queue = append(queue, node.Right)
	    } else {
	        result = append(result, -1)
	    }
        }
	// 清除 queue 中的本層 node，進入後一層 traverse
	queue = queue[len(queue):]
    }
    
    // parameter n 控制輸出 value 數量，無然 binary tree 最後一層 leaf node 的 child node 也會去予印出（毋過遮的 child node 是無存在的）.
    fmt.Println(result[:n])
}

func main() {
    array := []int{4, 1, 6, 0, 2, 5, 7, -1, -1, -1, 3, -1, -1, -1, 8}
    root := constructBinaryTree(array)
    printBinaryTree(root, len(array))
}

```

## JavaScript

```JavaScript
```

-----------------------
<div align="center"><img src='../../pics/algo/01二维码.jpg' width=450> </img></div>