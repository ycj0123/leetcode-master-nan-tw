

# 如何在 GitHub 頂懸提交 PR（pull request）


* 如何提交程式碼
* 合併無規範
  * 提交訊息無規範
  * Markdown 程式碼格式
  * Pull request 內底的 commit 數量
  * 程式碼 comment
  * 說明具體是佗一種方法
  * 程式碼規範
  * 程式碼 logic
  * 處理衝突

以下以佇 [https://github.com/youngyangyang04/leetcode-master](https://github.com/youngyangyang04/leetcode-master) 頂懸提交 PR 為例

## 如何合併程式碼

首先來講一講如何合併程式碼，不少錄友猶無蓋會曉使用 GitHub，所以遮嘛做一下科普。

我特意申請一个新的 GitHub 帳號，予逐家做一个示範。

需要強調一下，一个 commit 就干焦更新一道題目，莫真濟題目做伙囥佇一个 commit 內底，按呢就真亂。

首先 LeetCode-Master 逐工攏有更新，如何保持你 fork 到家己的 repository 是上新的版本呢？

點揤遮 Fetch upstream。

<div align="center"><img src='../../pics/algo/20230721172815.png' width=500 alt=''></img></div>

點揤了後，遮就會顯示上新的資訊矣
<div align="center"><img src='../../pics/algo/20210516213032568.png' width=500 alt=''></img></div>

注意這時陣是你的遠端 repository 是上新版本，本機猶毋是上新的，本機愛 git pull 一下。

根據上新的版本，逐家才閣去提交程式碼。

如何提交程式碼呢？首先共家己的程式碼提交到家己 fork 的遠端 repository 內底，然後 open pull request，親像圖：

<div align="center"><img src='../../pics/algo/20210516215102296.png' width=500 alt=''></img></div>

點揤 open pull request 了後，就是下面畫面，一个 pull request 有濟个 commit。

<div align="center"><img src='../../pics/algo/20210516215646937.png' width=500 alt=''></img></div>

然後就是予 pull request 新增備註，pull request 是對本擺 commit 的一个總結。若是一个 pull request 就一个 commit，按呢就佮 commit 的備註保持一致。然後點揤 create pull request 就好矣

<div align="center"><img src='../../pics/algo/20210516220219891.png' width=500 alt=''></img></div>

這時陣你就提交成功矣，我會佇專案內底的 pull requests 處理列表內底看著你的請求。
<div align="center"><img src='../../pics/algo/20210516220502485.png' width=500 alt=''></img></div>

然後若是你發現家己的程式碼無合併，多半是有問題，若是有問題攏會佇 pull request 內底給出留言的，

## 注意事項

### 提交訊息無規範


逐家提交程式碼的時陣有兩个所在需要寫備註，一个是 commit，一个是 pull request，pull request 包含濟个 commit。

Commit 講清楚本檔案濟了佗一寡修改，而 pull request 則是對本擺合併的所有 commit 做一个總結性描述。

Commit 備註，舉例：新增 Rust python3，按呢 commit 備註就是：新增 0001 兩數之和 Rust python3 版本

而 pull request 若是干焦有一个 commit，按呢嘛就仝款是：新增 0001 兩數之和 Rust python3 版本

若是濟个 commit，就共本擺 commit 攏描述一擺。

### Markdown 語法

有關 Markdown 程式碼格式，譬如新增 C++ 程式碼，需要有程式碼區塊語法

\`\`\`C++
C++ 程式碼
\`\`\`

譬如這个 commit，佇新增 Java 程式碼的時陣，就直接新增程式碼
<div align="center"><img src='../../pics/algo/20210512141514272.png' width=500 alt=''></img></div>

正確的格式應該是按呢：
<div align="center"><img src='../../pics/algo/20210513101029336.png' width=500 alt=''></img></div>

一般發現問題，我嘛會佇程式碼內底給出評論：

<div align="center"><img src='../../pics/algo/2021051309401135.png' width=500 alt=''></img></div>

按呢逐家嘛會當學習一寡提交程式碼的規範方面的知識


有的錄友是新增了程式碼區塊語法，毋過無標記是佗一種語言，按呢的話程式碼就袂針對特定語言進行 syntax highlighting 矣，嘛較影響閱讀，譬如：

<div align="center"><img src='../../pics/algo/2021051214212374.png' width=500 alt=''></img></div>

提交 Python 程式碼的話，愛註明好是 python2 抑是 python3

譬如按呢：

<div align="center"><img src='../../pics/algo/20210513174147165.png' width=500 alt=''></img></div>

當然 python2 的話，干焦按呢寫就行

\`\`\`Python
Python 程式碼
\`\`\`

### Pull request 內底的 commit 數量


有的錄友是一个 pull request 內底有真濟 commit（一个 commit 是一道題目的程式碼）。

有的錄友是一个 pull request 內底干焦有一个 commit。

<div align="center"><img src='../../pics/algo/20210512221535670.png' width=500 alt=''></img></div>

其實若是逐家是平時一工寫了兩三道題目的話，按呢分三个 commit，一个 pull request 提交起去就行。

一个 pull request 一个 commit 嘛會使，按呢逐家就會麻煩一點仔。

毋過注意一个 pull request 嘛莫囥傷濟的 commit，一旦有一道題目程式碼無合格，我無合併，就會影響這个 pull request 內底其他所有程式碼的合併矣。

### 程式碼 comment

提交的程式碼上好愛有 comment，按呢嘛方便讀者理解。

譬如這位錄友，佇提交 Java 程式碼的時陣，按照題解的意思對 Java 版本的程式碼進行了 comment，這就真讚👍

<div align="center"><img src='../../pics/algo/20210512212151438.png' width=500 alt=''></img></div>

<div align="center"><img src='../../pics/algo/20210513101321112.png' width=500 alt=''></img></div>

當然若是逐家感覺已有的程式碼無符合以上要求的話，譬如程式碼思路無夠清晰無夠規範、comment 無夠友善，猶原歡迎提交 optimization 程式碼，愛記得詳細 comment 喔。

<div align="center"><img src='../../pics/algo/20210516082342756.png' width=500 alt=''></img></div>

### 說明具體是佗一種方法

有的題解有兩種甚至三四種解法，佇新增程式碼的時陣，comment 頂懸嘛清楚說明具體是佗一種方法的版本。

下面這位錄友做甲就真好

<div align="center"><img src='../../pics/algo/20210512221951251.png' width=500 alt=''></img></div>


<div align="center"><img src='../../pics/algo/20210513101551819.png' width=500 alt=''></img></div>

有的題解是做伙給出了濟道題目的講解，譬如專案內底 `0102.binary tree 的 level order traversal.md` 內底有八道題目，按呢逐家新增程式碼的時陣應該佇程式碼 comment 頂懸，抑是直接寫上是佗一个題目的程式碼。


### 程式碼規範


逐家提交程式碼愛規範，當然程式碼會當佇 LeetCode 頂懸執行通過是上基本的。

雖然我主張無絕對正確的程式碼風格，毋過既然是予 LeetCode-Master 提交程式碼，盡量遵循 Google 程式設計規範。

定定看我的程式碼的錄友應該攏知影，我的程式碼風格嚴格按照 Google C++ 程式設計規範來的，按呢看起去會較整齊。

逐家提交程式碼的時陣拄著規範性問題，譬如佗位應該有空白、佗位無空白，會當 reference 我的程式碼來寫。

有一位錄友佇提交程式碼的時陣會共進前的程式碼做一下規範性的調整，這就真讚。

<div align="center"><img src='../../pics/algo/20210514093012603.png' width=500 alt=''></img></div>

**程式碼規範對你我做起！**


### 程式碼 logic

**提交的程式碼愛按照題解思路來寫**。

雖然逐家家己發揮想像空間是好的，毋過題解猶是愛一脈相承，讀者看完題解，發現程式碼佮題解毋是仝一个思路的話，按呢佮重新讀程式碼有啥物差別呢。

所以佮題解毋是仝一个思路的程式碼，除非詳細 comment 了家己的思路抑是寫一段家己程式碼的描述說明思路佮 optimization 的所在，無我就袂通過合併矣喔。

逐家的程式碼上好嘛共關鍵所在囥起去 comment，按呢對別人緊速理解你的程式碼有幫助。


### 處理衝突

佇合併的過程中猶愛處理衝突的程式碼，理解逐家程式碼的思路，解決衝突，然後佇 LeetCode 提交一下，確保是無問題的。

譬如仝一道題目，一位錄友提交矣，我猶未處理合併，另外一位錄友對這道題嘛提交了程式碼，按呢就會發生衝突
<div align="center"><img src='../../pics/algo/20210514092248192.png' width=500 alt=''></img></div>

逐家提交程式碼的熱情傷懸矣，我有時陣根本處理袂赴，毋過我必須當工處理完，無第二工程式碼衝突會愈來愈濟。
<div align="center"><img src='../../pics/algo/20210514091457392.png' width=500 alt=''></img></div>

一工暗時分別有兩位錄友提交了 30 外道 Java 程式碼，全部衝突，解決衝突處理甲我頷頸疼[哭]

按呢佇處理衝突的時陣保留誰的程式碼、刪掉誰的程式碼呢？

我一定是看誰程式碼 logic 佮題解一致、程式碼風格好、comment 友善，就保留誰的。

所以譬如當你想欲提交 Java 程式碼的時陣，就算發現該題解已經有 Java 版本矣，只要你的程式碼寫甲好，仝款會當提交，我審查合格仝款會當合併入程式碼庫。


### 莫做額外修改

確保這款額外檔案莫提交。

<div align="center"><img src='../../pics/algo/20210514093430534.png' width=500 alt=''></img></div>

猶有新增無仝方法的時陣，直接用內文格式寫佗一種方法就好矣，莫新增 directory，譬如按呢，按呢規篇文章 directory 結構就有影響矣。

<div align="center"><img src='../../pics/algo/20210513102640556.png' width=500 alt=''></img></div>

頭前莫加 `## preorder traversal（iteration 法）`，直接寫 `preorder traversal（iteration 法）` 就好矣。

當然遮嘛無予程式碼區塊標記上對應的語言，應該是

\`\`\` Go
Go 語言程式碼
\`\`\`


## 對程式碼保持敬畏

有的錄友甚至提交的程式碼並毋是本題的程式碼，雖然我是鼓勵逐家提交程式碼的，毋過逐家貢獻程式碼的時陣嘛愛對家己的程式碼有敬畏之心，家己的程式碼是欲予真濟讀者看的。

* 程式碼執行無誤
* 寫甲夠無夠簡潔
* Comment 清無清楚
* 備註規無規範

這馬是培養逐家以後協同工課的一種能力。

## Optimization

目前 LeetCode-master 內底大部分題解已經補充了其他語言，毋過若是你發現了會當 optimization 的所在，猶原會當提交 PR 來 optimization。

甚至發現佗位有語病，嘛歡迎提交 PR 來修改，譬像下跤按呢面：就是共「下表」更正做「下添字（subscript）」

<div align="center"><img src='../../pics/algo/20210811144337.png' width=500 alt=''></img></div>

毋免非欲寫出超強的程式碼才會當提交 PR，只要發現文章內底有任何問題，抑是錯別字，攏歡迎提交 PR，成做 contributor。

<div align="center"><img src='../../pics/algo/20210927113149.png' width=500 alt=''></img></div>

## 特別注意

Git add 進前，愛 git diff 查看一下，本擺提交所修改的程式碼敢是家己修改的，敢有誤刪，抑是誤加了檔案。

提交程式碼，莫使用 git push -f 這款命令，愛夠額了解 -f 意味著啥物。


