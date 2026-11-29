# 人生苦短，我用 VIM！| 上強 Vim configuration

> GitHub 網址：[https://github.com/youngyangyang04/PowerVim](https://github.com/youngyangyang04/PowerVim)
> Gitee 網址：[https://gitee.com/programmercarl/power-vim](https://gitee.com/programmercarl/power-vim)

熟似我的錄友，應該攏知影我是 Vim 流，無論是寫程式碼抑是寫文件（Markdown），攏是 Vim，攏無用 IDE。

毋過遮我並毋是講 IDE 歹用，IDE 佇程式碼追蹤、reference 跳轉等等其實是真有力道的，效率比 Vim 懸。

我用 Vim 的話，若是需要追蹤程式碼的話，就用 ctags 去跳轉，雖然真無智慧（是根據規則匹配，毋是語意匹配），毋過加上我家己的智慧就也會當用（遮真正愛看對程式碼的掌握程度矣）

所以連追蹤程式碼攏無用 IDE 的話，其他方面按呢我就閣較用袂著 IDE 矣。

## 是按怎用 VIM

**抑若寫程式碼的效率，VIM 大勝 IDE**，其他無講，就使用 IDE 逐擺猶愛去摸滑鼠，就真予人煩心！（真正凸顯了工程師的執著）

遮講一講 Vim 的方便之處吧，做 back end 開發的同學，攏愛耍 Linux 吧，佇 Linux 下寫程式碼，若是袂曉 Vim 的話，會非常難受。

日常咱的開發機、線上 server、預發布 server，攏是遠端 Linux，需要跳板機連起去進行操作，若是袂曉 Vim，逐擺攏共程式碼複製到本機，修改 compile，閣傳到遠端 server，猶真正麻煩。

使用 VIM 的話，本機、server、開發機，一刀流，無縫切換，爽無。

IDE 遐爾仔食 memory，拍開一个 IDE 揤半工，用 VIM 就真輕便矣，秒開！

而且佇咱日常開發中，工課年頭濟矣，攏會發現無純粹的 C++、Java 開發之類的，就是 C++ 也愛寫，Java 也愛寫，有時陣寫 Go 起个 HTTP 服務，寫 Python 處理一下 data，寫 shell 搞个自動部署、compile 啥物的。**總之就是啥物語言攏愛寫，一切以專案需求為導向！**

寫語言猶愛切換無仝的 IDE，熟似無仝的操作規則，想覓敢毋是真麻煩。

聽講親像這馬有的 IDE 會當支援真濟語言矣，這个我猶無傷了解，毋過會當確定的是，IDE 支援的語言閣較濟，也袂有 Vim 濟。

**因為 Vim 是編輯器！**啥物攏會當寫，無仝的語言做一下相應的 configuration 著好，寫起來攏是仝款的順暢。

應該袂少錄友感覺 Vim 頂面 shortcut key 傷濟矣，根本記袂過來，其實這佮我看 IDE 是仝款的念頭，我看 IDE 頂面彼寡鈕仔一排一排的也傷濟矣，我都記袂過來，所以索性一套 Vim 流掃遍所有程式碼，伊敢毋芳。

而且 IDE 整合 compile、debugging、智慧 autocomplete、syntax highlighting、專案管理等等，藏了傷濟細節，使用 Vim 就攏家己 configuration，想欲支援啥物語言就家己 configuration，想欲按怎就按怎，需要啥物就補啥物，這敢毋是真酷。

可能有的同學感覺啥物攏愛家己 configuration，有淡薄仔驚惶。毋過一旦 configuration 好矣就非常舒爽矣。

**其實工程師著愛逢山開路拄水搭橋，這也是上基本的素質！**

對頭打造一个家己的開發利器，閣較舒爽不過矣。

## PowerVim

遮共逐家介紹一下我的 Vim configuration 吧，**這套 Vim configuration 我已經磨了欲倚四年**，不斷調整 optimization，已經會當完全滿足工業級開發的需求矣。

所以我共伊起名為 PowerVim。一个真正強大的 Vim。

```
  _____                    __      ___
  |  __ \                   \ \    / (_)
  | |__) |____      _____ _ _\ \  / / _ _ __ ___
  |  ___/ _ \ \ /\ / / _ \ '__\ \/ / | | '_ ` _ \
  | |  | (_) \ V  V /  __/ |   \  /  | | | | | | |
  |_|   \___/ \_/\_/ \___|_|    \/   |_|_| |_| |_|
```

這个 configuration 我 open source 佇 GitHub 頂面，網址：[https://github.com/youngyangyang04/PowerVim](https://github.com/youngyangyang04/PowerVim)



來感受一下 PowerVim 的使用體驗，看起來真酷吧！注意遮的操作攏免滑鼠的，一波鍵盤控制流！所以我平時寫程式碼是無摸滑鼠的！

![](../../pics/algo/vim_overview.gif)

## 安裝

PowerVim 的安裝非常簡單，我已經寫好了安裝 script，干焦執行一下就會當安裝，而且袂影響你進前的 Vim configuration，進前的 configuration 攏做了備份，逐家看覓 script 就知影備份佇佗位矣。

安裝過程非常簡單：
```bash
git clone https://github.com/youngyangyang04/PowerVim.git
cd PowerVim
sh install.sh
```

## 特性

目前 PowerVim 支援像下跤按呢功能，遮的攏是家己 configuration 的：

* CPP、PHP、Java 程式碼補全，若是需要其他語言補全，會使自行 configuration keyword list 佇 `PowerVim/.vim/dictionary` directory 下
* 顯示檔案函數（function） variable list
* MiniBuf 顯示拍開過的檔案
* Syntax highlighting 支援 C++ (including C++11)、Go、Java、PHP、HTML、JSON 佮 Markdown
* 顯示 Git 狀態，佮主幹抑是 branch 的添加修改刪除的情況
* 顯示專案檔案 directory，方便緊速拍開
* 緊速 comment，使用 `gcc` comment 當前行，`gc` comment 選中的區塊
* 專案內 search keyword 佮 data 夾
* 媠的色水搭配佮狀態列顯示

## 最後

當然猶有真濟，我猶詳細寫了 PowerVim 的 shortcut key、使用方法、外掛、configuration 等等，攏佇 GitHub 主頁的 README 頂面。當時我的 GitHub 頂面寫的攏是英文 README，這擺為著方便逐家閱讀，我閣翻譯做中文 README。

![](../../pics/algo/20211013102249.png)

GitHub 網址：[https://github.com/youngyangyang04/PowerVim](https://github.com/youngyangyang04/PowerVim)

Gitee 網址：[https://gitee.com/programmercarl/power-vim](https://gitee.com/programmercarl/power-vim)

最後，因為這个 Vim configuration 我一直無宣傳，所以 star 數量真少，錄友們去予个 star 吧，真正的開發利器，值得捒起來！
