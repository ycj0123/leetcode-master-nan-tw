
# 一文手把手教你搭建 Git 私服

## 為啥物欲搭建 Git 私服

真濟同學攏問文章、文件、data 按怎備份啊，家己 computer 佮公司 computer 按怎隨時同步 data 啊等等，遮爾我寫一个搭建家己的 Git 私服的詳細教學

為啥物欲搭建一个 Git 私服呢，而毋是用 GitHub 免費的私有 repository，有以下幾點：
* GitHub 私有 repository 真正慢，檔案一旦濟矣，抑是有圖片檔案，git pull 的時陣半天搝袂落來
* 家己的文件難免有家己個人資訊，囥佇 GitHub 心內嘛是煩惱的
* 想欲建幾个庫就建幾个，想欲幾个人合作開發攏會使，毋香--無？

**網上會當搜著真濟 Git 搭建教學，毋過講甲模稜兩可**，而且有的直接是佇本機搭建 Git 服務，既然是備份，搭建佇本機佗有備份的意義，一定愛有一个遠端 server，而且家己的 computer 佮公司的 computer 猶愛會當同步家己的文章、文件佮 data 等等。


適合人群：想欲透過 Git 私服來備份家己的文章、Markdown，並做版本管理的同學
最後，寫好逐篇 Chat 是對我的責任，嘛是對你的尊重。多謝逐家～

正文像下跤按呢：

-----------------------------

## 如何揣著會當外網存取的 server

有的同學問矣，家己的 computer 就袂當作為 server--無？

遮欲講一下，安裝家庭 bandwidth，電信業者 default 是袂予咱獨立分配公網 IP 的

一般情況下是一片區域共用一个公網 IP 池，所以外網是袂當存取著佇厝內咱使用的 computer 的

除非咱家己去做 mapping，這其實非常麻煩而且公網 IP 池是不斷變化的

辛辛苦苦做了 mapping，電信業者共 IP 一換，咱的努力就白費矣

按呢咱欲按怎才會當揣著一个外網會當存取的 server 呢，這時陣 cloud computing 拯救了咱。

推薦逐家選一家雲端廠商（阿里雲、騰訊雲、百度雲攏會使）佇頂懸買一台雲端 server

* [阿里雲活動期間 server 購買](https://www.aliyun.com/minisite/goods?taskCode=shareNew2205&recordId=3641992&userCode=roof0wob)
* [騰訊雲活動期間 server 購買](https://curl.qcloud.com/EiaMXllu)

雲端廠商定定做活動，若是從來無買過雲端 server 的帳號閣較俗，低配一年一百箍左右的款，強烈推薦一擺買个三年。

買雲端 server 的時陣推薦直接安裝 CentOS 系統。

遮欲講一下，有了家己的雲端 server 了後，毋但會當用來做 Git 私服

**仝時猶會當做網站、做程式後台、走程式、做測試**（按呢咱家己的 computer 就袂因為各種搭建環境、package 而舞甲亂七八糟），等等等。

有家己雲端 server 佮一个公網 IP 真正是一件非常非常幸福的代誌，會當體驗著家己的服務隨時會當部署起去提供予所有人使用的歡喜。

外網會當存取的 server 解決矣，紲落來就欲部署 Git 服務矣

本文會採用 CentOS 系統來部署 Git 私服

## Server 端安裝 Git

切換至 root 帳號

```
su root
```

看覓 server 敢有安裝 Git，若是出現下面資訊就說明是有 Git 的
```
[root@instance-5fcyjde7 ~]# git
usage: git [--version] [--help] [-c name=value]
           [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
           [-p|--paginate|--no-pager] [--no-replace-objects] [--bare]
           [--git-dir=<path>] [--work-tree=<path>] [--namespace=<name>]
           <command> [<args>]

The most commonly used git commands are:
   add        Add file contents to the index
   bisect     Find by binary search the change that introduced a bug
   branch     List, create, or delete branches
   checkout   Checkout a branch or paths to the working tree
   clone      Clone a repository into a new directory
   commit     Record changes to the repository
   diff       Show changes between commits, commit and working tree, etc
   fetch      Download objects and refs from another repository
   grep       Print lines matching a pattern
   init       Create an empty Git repository or reinitialize an existing one
   log        Show commit logs
   merge      Join two or more development histories together
   mv         Move or rename a file, a directory, or a symlink
   pull       Fetch from and merge with another repository or a local branch
   push       Update remote refs along with associated objects
   rebase     Forward-port local commits to the updated upstream head
   reset      Reset current HEAD to the specified state
   rm         Remove files from the working tree and from the index
   show       Show various types of objects
   status     Show the working tree status
   tag        Create, list, delete or verify a tag object signed with GPG

'git help -a' and 'git help -g' lists available subcommands and some
concept guides. See 'git help <command>' or 'git help <concept>'
to read about a specific subcommand or concept.
```

若是無 Git，就安裝一下，yum 安裝的版本預設是 `1.8.3.1`

```
yum install git
```

安裝成功了後，看覓家己安裝的版本

```
git --version
```

## Server 端設定 Git 帳號

建立一个 git 的 Linux 帳號，這个帳號干焦做 Git 私服的操作，嘛是為了安全起見

若是無新建一个 Linux 帳號，佇家己常用的 Linux 帳號下底建立的話，佗一日手掣來一个 `rm -rf *` 操作，data 可攏無去矣

**遮 Linux git 帳號的密碼設定甲盡量複雜一寡，我遮為了演示，就設定成做 'gitpassword'**
```
adduser git
passwd gitpassword
```

然後就欲切換成 git 帳號，進行後壁的操作矣
```
[root@instance-5fcyjde7 ~]# su - git
```

看覓家己所在的 directory，敢是佇 git directory 下面

```
[git@instance-5fcyjde7 ~]$ pwd
/home/git
```

## Server 端金鑰管理

建立 `.ssh` directory，若是 `.ssh` 已經存在矣，會當忽略這一項

為啥物欲 configuration SSH public key 呢，同學們記會記得咱使用 GitHub ap-lóo 程式碼的時陣嘛愛共家己的 public key configuration ap-lóo 到 GitHub 頂懸

這馬是方便逐擺操作 Git repository 的時陣毋免閣去輸入密碼

```
cd ~/
mkdir .ssh
```

進入 `.ssh` folder 下面，建立一个 `authorized_keys` 檔案，這是 client 的 public key

```
cd ~/.ssh
touch authorized_keys
```

毋通袂記予 `authorized_keys` 設定權限，真濟同學發現家己袂當免密碼登入，攏是因為袂記了予 `authorized_keys` 設定權限

```
chmod 700 /home/git/.ssh
chmod 600 /home/git/.ssh/authorized_keys
```

紲落來咱欲共客戶端的 public key 囥佇 Git server 頂懸，咱閣轉去客戶端，建立一个 public key

佇咱家己的 computer 頂懸，有 public key 佮 private key，兩个檔案分別是：`id_rsa` 佮 `id_rsa.pub`

若是 `Windows` 系統，public key private key 的 directory 佇 `C:\Users\使用者名稱\.ssh` 下底

若是 Mac 抑是 Linux，public key 佮 private key 的 directory 佇遮 `cd ~/.ssh/`，若是發現家己的 computer 頂懸無 public key private key，按呢就家己建立一个

建立金鑰的命令

```
ssh-keygen -t rsa
```

建立金鑰的過程中，一路揤 Enter 鍵就好矣。無需要填任何物件

共 public key 複製到 Git server 頂懸，共咱拄仔產生的 `id_rsa.pub`，複製到 Git server 的 `/home/git/.ssh/` directory

佇 Git server 頂懸，共 public key 新增到 `authorized_keys` 檔案內底

```
cd /home/git/.ssh/
cat id_rsa.pub >> authorized_keys
```

按怎看咱 configuration 的金鑰敢有成功呢，佇客戶端直接登入 Git server，看覓敢是免密碼登入
```
ssh git@git serverip
```

譬如：

```
ssh git@127.0.0.1
```

若是會當免密碼登入，按呢就說明 server 端金鑰 configuration 成功矣

## Server 端部署 Git repository

咱閣登入到 Git server 端，切換成 git 帳號

若是 root 帳號切換成 git 帳號
```
su - git
```

若是其他帳號切換做 git 帳號
```
sudo su - git
```

進入 git directory 下底
```
cd ~/git
```

建立咱的第一个 Git 私服的 repository，咱叫伊做 world repository

按呢首先建立一个 folder 名做：`world.git`，然後進入這个 directory

有同學問，為啥物 folder 名稱後壁欲囥 `.git`，其實無按呢命名嘛是會使的

毋過細心的同學可能注意著，咱平時佇 GitHub 頂懸 `git clone` 其他人的 repository 的時陣，repository 名稱後壁攏是加上 `.git` 的

譬像下跤按呢面這个例子，其實就是 GitHub 對 repository 名稱的一个命名規則，所以咱嘛遵守 GitHub 的命名規則。

```
git clone https://github.com/youngyangyang04/NoSQLAttack.git
```

所以咱的操作是
```
[git@localhost git]# mkdir world.git
[git@localhost git]# cd world.git
```

Initialization 咱的 `world` repository

```
git init --bare

```

**若是咱想欲建立濟个 repository，就佇遮建立濟个 folder 並做 initialization 就好矣，佮 world repository 的操作過程是一模一樣的**

這馬咱服務端的 Git repository 就部署好矣，紲落來就看覓客戶端欲按怎使用這个 repository 呢

## 客戶端連接遠端 repository

咱佇家己的 computer 頂懸建立一个 folder，嘛叫做 `world` 吧

其實遮命名是隨意的，毋過咱為了佮 Git 服務端的 repository 名稱保持同步。按呢閣較直觀咱操作的是佗一个 repository。

```
mkdir world
cd world
```

進入 world folder，並做 initialization 操作

```
cd world
git init
```

佇 world directory 頂懸建立一个測試檔案，並且共伊新增到 Git 版本管理內底

```
touch test
git add test
git commit -m "add test file"
```

共此 repository 佮遠端 repository 同步

```
git remote add origin git@git server端的ip:world.git
git push -u origin master
```

這時陣這个 test 測試檔案就已經提交到咱的 Git 遠端私服頂懸矣

## Git 私服安全問題

遮有兩點安全問題

### Linux git 的密碼毋通洩漏出去

無，別人會當透過 `ssh git@git serverIP` 來登入到你的 Git 私服 server 頂懸

當然矣，遮同學們若是買的是雲端廠商的雲端 server 的話

若是有人惡意想欲透過嘗試無仝密碼連接的方式來連接你的 server，重試三擺以上

這个客戶端的 IP 就會予封鎖掉，仝時郵件通知咱這个 IP 對佗位來

所以大可放心，密碼只要咱無洩漏出去，基本上袂有人會當透過不斷嘗試密碼的方式來登上咱的 Git 私服 server

### private key 檔案 `id_rsa` 毋通予別人

若是有人得著了這个 private key，就會當免密碼登入咱的 Git 私服頂懸矣，我相信逐家嘛袂講共家己的 private key 主動予別人吧

## 總結

遮就是規个 Git 私服搭建的全過程，安全問題我嘛予逐家 enumeration 出來矣，紲落來好好享受家己的 Git 私服吧

**Enjoy!**
