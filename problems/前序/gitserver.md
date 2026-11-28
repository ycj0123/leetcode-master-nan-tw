
# 一文手把手教你搭建 Git 私有 server

## 是按怎欲搭建 Git 私有 server

真濟同學攏問文章、文件、data 按怎備份，家己 computer 佮公司 computer 按怎隨時同步 data 等等，遮爾我寫一个搭建家己的 Git 私有 server 的詳細教學

是按怎欲搭建一个 Git 私有 server 呢，而毋是用 GitHub 免費的私有 repository，有以下幾點：
* GitHub 私有 repository 真正慢，檔案一旦濟矣，抑是有圖片檔案，`git pull` 的時陣半工搝袂落來
* 家己的文件難免有家己個人資訊，囥佇 GitHub 心內也是煩惱的
* 想欲建幾个 repository 就建幾个，想欲幾个人合作開發攏會使，敢毋芳？

**網頂會當搜著真濟 Git 搭建教學，毋過講了模稜兩可**，而且有的直接是佇本機搭建 Git 服務，既然是備份，搭建佇本機佗有備份的意義，一定愛有一个遠端 server，而且家己的 computer 佮公司的 computer 猶愛同步家己的文章、文件佮 data 等等。


適合人群：想欲透過 Git 私有 server 來備份家己的文章、Markdown，並做版本管理的同學
最後，寫好每篇 Chat 是對我的責任，也是對你的尊重。多謝逐家～

正文像下跤按呢：

-----------------------------

## 按怎揣著會當外網存取的 server

有的同學問矣，家己的 computer 就袂當做為 server 嗎？

遮愛講一下，安裝家庭 bandwidth，業者 default 是袂予咱獨立分配公開 IP 的

一般情況下是一片區域共用一个公開 IP 池，所以外網是袂當存取著佇厝裡咱使用的 computer 的

除非咱家己去做 mapping，這其實非常麻煩而且公開 IP 池是不斷變化的

辛辛苦苦做了 mapping，業者共 IP 一換，咱的拍拚就白費矣

按呢咱按怎才揣會著一个外網會當存取的 server 呢，這時陣 cloud computing 拯救了咱。

推薦逐家選一間雲端服務商（阿里雲、騰訊雲、百度雲攏會使）佇頂面買一台雲端 server

* [阿里雲活動期間 server 購買](https://www.aliyun.com/minisite/goods?taskCode=shareNew2205&recordId=3641992&userCode=roof0wob)
* [騰訊雲活動期間 server 購買](https://curl.qcloud.com/EiaMXllu)

雲端服務商定定做活動，若是從來無買過雲端 server 的帳號閣較俗，低配一年一百箍人民幣左右的款，強烈推薦做伙買个三年。

買雲端 server 的時陣推薦直接安裝 CentOS 系統。

遮愛講一下，有了家己的雲端 server 了後毋單焦會當用來做 Git 私有 server

**同時猶會當做網站，做程式 back end，走程式，做測試**（按呢咱家己的 computer 就袂因為家己 package 而搞了亂操操），等等。

有家己的雲端 server 佮一个公開 IP 真正是一件非常非常幸福的代誌，會當體驗著家己的服務隨時會當部署起去提供予所有人使用的歡喜。

外網會當存取的 server 解決矣，紲落來就欲部署 Git 服務矣

本文欲採用 CentOS 系統來部署 Git 私有 server

## server 端安裝 Git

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

## server 端設定 Git 帳號

建立一个 git 的 Linux 帳號，這个帳號干焦做 Git 私有 server 的操作，也是為著安全起見

若是無新建一个 Linux 帳號，佇家己定用的 Linux 帳號下建立的話，佗一工手撆來一个 `rm -rf *` 操作，data 可全無去矣

**遮 Linux git 帳號的密碼設定了盡量複雜一寡，我遮為著示範，就設定做 'gitpassword'**
```
adduser git
passwd gitpassword
```

然後就愛切換做 git 帳號，進行後面的操作矣
```
[root@instance-5fcyjde7 ~]# su - git
```

看覓家己所在的 directory，敢是佇 git directory 下面

```
[git@instance-5fcyjde7 ~]$ pwd
/home/git
```

## server 端金鑰管理

建立 `.ssh` directory，若是 `.ssh` 已經存在矣，會使忽略這一項

是按怎欲 configuration SSH public key 呢，同學們敢會記得咱使用 GitHub ap-lóo 程式碼的時陣也愛共家己的 public key configuration ap-lóo 到 GitHub 頂面

這也是為著方便逐擺操作 Git repository 的時陣免閣去輸入密碼

```
cd ~/
mkdir .ssh
```

進入 `.ssh` data 夾下，建立一个 `authorized_keys` 檔案，這个 client 的 public key

```
cd ~/.ssh
touch authorized_keys
```

莫袂記得予 `authorized_keys` 設定權限，真濟同學發現家己袂當免密碼登入，攏是因為袂記得予 `authorized_keys` 設定權限

```
chmod 700 /home/git/.ssh
chmod 600 /home/git/.ssh/authorized_keys
```

紲落來咱欲共客戶端的 public key 囥佇 Git server 頂面，咱閣轉去客戶端，建立一个 public key

佇咱家己的 computer 頂面，有 public key 佮 private key 兩个檔案分別是：`id_rsa` 佮 `id_rsa.pub`

若是是 `Windows` 系統 public key private key 的 directory 佇 `C:\Users\使用者名稱\.ssh` 下

若是是 Mac 抑是 Linux，public key 佮 private key 的 directory 佇 `cd ~/.ssh/`，若是發現家己的 computer 頂面無 public key private key，按呢就家己建立一个

建立金鑰的命令

```
ssh-keygen -t rsa
```

建立金鑰的過程中，一路揤 Enter 鍵著會使矣。免填任何物件

共 public key 複製到 Git server 頂面，共咱拄仔產生的 `id_rsa.pub`，複製到 Git server 的 `/home/git/.ssh/` directory

佇 Git server 頂面，共 public key 新增到 `authorized_keys` 檔案中

```
cd /home/git/.ssh/
cat id_rsa.pub >> authorized_keys
```

按怎看咱 configuration 的金鑰敢成功呢，佇客戶端直接登入 Git server，看覓敢是免密碼登入
```
ssh git@git serverIP
```

例如:

```
ssh git@127.0.0.1
```

若是會當免密碼登入，按呢就說明 server 端金鑰 configuration 成功矣

## server 端部署 Git repository

咱閣登入到 Git server 端，切換做 git 帳號

若是是 root 帳號切換做 git 帳號
```
su - git
```

若是是其他帳號切換做 git 帳號
```
sudo su - git
```

進入 git directory 下
```
cd ~/git
```

建立咱的第一个 Git 私有 server 的 repository，咱叫伊 world repository

按呢代先建立一个 data 夾名為：`world.git`，然後進入這个 directory

有同學問，是按怎 data 夾名字後面欲囥 `.git`，其實無按呢命名也是會使的

毋過細膩的同學可能注意著，咱平時佇 GitHub 頂面 `git clone` 其他人的 repository 的時陣，repository 名字後面攏是加上 `.git` 的

例像下跤按呢面這个例，其實就是 GitHub 對 repository 名稱的一个命名規則，所以咱也遵守 GitHub 的命名規則。

```
git clone https://github.com/youngyangyang04/NoSQLAttack.git
```

所以咱的操作是
```
[git@localhost git]# mkdir world.git
[git@localhost git]# cd world.git
```

initialization 咱的 `world` repository

```
git init --bare

```

**若是咱想欲建立濟个 repository，就佇遮建立濟个 data 夾並 initialization 著會使矣，佮 world repository 的操作過程是一模一樣的**

這馬咱服務端的 Git repository 就部署完矣，紲落來就看覓客戶端按怎使用這个 repository 呢

## 客戶端連接遠端 repository

咱佇家己的 computer 頂面建立一个 data 夾也叫做 `world` 吧

其實遮命名是隨意的，毋過咱為著佮 Git 服務端的 repository 名稱保持同步，按呢閣較直觀咱操作的是佗一个 repository。

```
mkdir world
cd world
```

進入 `world` data 夾，並進行 initialization 操作

```
cd world
git init
```

佇 `world` directory 下建立一个測試檔案，並且共伊新增到 Git 版本管理中

```
touch test
git add test
git commit -m "add test file"
```

共此 repository 佮遠端 repository 同步

```
git remote add origin git@git server端的IP:world.git
git push -u origin master
```

這時陣這个 `test` 測試檔案就已經提交到咱的 Git 遠端私有 server 頂面矣

## Git 私有 server 安全問題

遮有兩點安全問題

### Linux git 的密碼莫洩漏出去

無然，別人會當透過 `ssh git@git serverIP` 來登入到你的 Git 私有 server 頂面

當然矣，遮同學們若是買的是雲端服務商的雲端 server 的話

若是有人惡意想欲透過嘗試無仝密碼連線的方式來連線你的 server，重試三擺以上

這个客戶端的 IP 就會去予封鎖，同時郵件通知咱該 IP 對佗位來

所以大可放心，密碼干焦咱無洩漏出去，基本上袂有人會當透過不斷嘗試密碼的方式來登上咱的 Git 私有 server

### private key 檔案 `id_rsa` 莫予別人

若是有人得著這个 private key，就會當免密碼登入咱的 Git 私有 server 頂面矣，我相信逐家也袂抑若共家己的 private key 主動予別人吧

## 總結

遮就是規个 Git 私有 server 搭建的全過程，安全問題我也共逐家 enumeration 了出來，紲落來好好享受家己的 Git 私有 server 吧

**enjoy!**
