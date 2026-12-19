---
date: "2026-12-18T00:58:31+08:00"
draft: false
title: "如何Linux (0)"
description: "Linux的介紹，神秘的企鵝作業系統"
cover:
  image: "/images/tux-cover-dark.png"
  alt: "Tux"
  caption: "Tux by Larry Ewing, Simon Budig and Anja Gerwinski"
categories: ["linux-stuff"]
tags: ["Linux", "Terminal"]
series: ["Linux"]
---

## 前言

這應該不算[Arch Linux (0) | Hoshiyomi's blog](https://blog.hoshiyomi-dev.work/post/arch-linux-1/)這篇的後續，這篇後續我好懶得更新，我還得截一堆圖之類的好麻煩。

越開越多坑真的是好可怕，總之這個系列會是有關Linux的一些基礎知識，大部分大概都會是有關怎麼用Terminal還有打指令，還有一堆神奇工具，而且比較偏使用者層級的，因為我幾乎不懂核心，還要再多學習很多東西

> 不知道有沒有人發現，數學相關系列我第一篇都是從1開始編號，資訊相關系列是從0開始編號🤓

## Terminal

不久前Coding Agent剛出的時候，因為當時Claude Code、Codex跟Gemini CLI都是CLI工具，結果就變成大家都得學習如何Terminal。
這其實中間還有個問題，就是這些人可能不太會指令，結果就是你的Agent到底在做什麼你不太清楚，只會一直approve，萬一他被prompt-inject，結果給你下了個`sudo rm -rf --no-preserve-root /`，但你又看不懂這在幹嘛就好笑了

> 不過這篇應該不會講`sudo`是啥就是了，可能會在下一篇，而且現在有一堆東東宣稱要取代`sudo`了例如`doas,sudo-rs`之類的

> 而且你給你的agent `sudo`權限的話，我想你應該也沒耐心看完這篇文吧💀

其實我們現在常說的Terminal，不是一開始Terminal的定義，歷史好無聊我先跳過，反正現在大多數人指的Terminal的全名是Terminal Emulator，你可以在這個程式中和電腦透過Shell，用指令直接叫電腦做事情。

Linux常見的Shell有bash、csh、tcsh、zsh、fish，其實甚至有人搞出用python當成shell，挺扯的：[Xonsh — Python-powered shell for Linux, macOS, Windows, Android. Alternative to PowerShell, cmd, Fish, Nushell, Zsh, Bash](https://xon.sh/)

可是圖形化介面現在這麼多，為何還需要學習指令呢？圖形化介面其實的確直觀，但是他把技術細節都藏在一顆按鈕後面，這可能會導致你想要學習更深入的知識時被限制住。不過當然主要工作流還是自己的選擇，你想用微軟大戰代碼、JetBrains IDE、Claude Desktop其實都是自己的選擇，沒有必要戰誰比較快。

先說我不會把所有的名詞的嚴謹定義寫出來因為我自己其實也不知道💀，而且其實也很無聊

## 基礎中的基礎指令

> 老實說，你英文好的話會背很快，因為根本都是簡寫而已

會點進來的應該都會了啦但還是做做樣子科普一下🤓

`[argument]`代表選填參數，`<argument>`代表必填參數，我這篇規定的，其他地方不一定是這樣

---

### pwd

> "Print Working Directory"

輸出你所在的目錄，就這樣

---

### man

> "MANual"

> man what can I say

讓你查詢指令的指令，語法：`man <command>`

> 你還可以`man man`

其實這指令不只這樣，但先講最基本的用途而已。我只能說這在Linux核心開發很有用

打開manual page之後你可以用上下鍵滑動，但我通常都用`Ctrl+U`往上翻頁、`Ctrl+D`往下翻頁比較快。支援vi的keybinding，所以`jk`還有用，然後可以按`/`進入搜尋模式

---

### cd

> "Change Directory"

這邊得先說什麼叫做Directory：Directory中文叫做目錄，他其實也是個檔案，但是他是個特別的檔案叫做Directory File，他的工作就是當成資料夾的概念。

這個指令就是在換自己的工作路徑，有兩種路徑：相對路徑和絕對路徑。目前的工作路徑一般記為`./`。

- 相對路徑：相對於你的工作路徑`$PWD`的路徑。比如`./another-directory/`就是代表這個目錄底下還有一個目錄叫做`another-directory`，也會記為`another-directory/`或甚至`another-directory`而已，所以還是得看前後文
- 絕對路徑：記為`/path/to/directory/`，Linux的檔案系統是從根目錄(root directory)`/`開始一層一層像樹一樣往下，所以才叫做root。比如你的家目錄通常都在`/home/<username>`。

語法：

- `cd [path]`

只打`cd`你會回到你自己的home directory，所以通常後面會加你要去的路徑。

> 如何到外面的路徑？比方說你在`/home/user/foo/bar/`這個路徑，你想要回到`/home/user/foo`，要怎麼做？你當然可以`cd`再`cd foo`，不過有更快的是`cd ..`

> `..`就是Parent Directory，不知道怎麼翻譯就這樣吧

---

### ls

> "LiSt" I guess

只下`ls`的話，可以把當前所在的路徑底下所有「可見」資料夾與「可見」檔案列出。`ls <path>`可以把`<path>`底下所有「可見」資料夾與「可見」檔案列出。

一些常用的Flag

- `ls -l`："list"，可以用long listing格式列出
- `ls -a`："all"，可以把所有（包含不可見）的檔案跟資料夾列出
- `ls -h`："human"，可以把檔案大小轉變成人看得懂的單位

Flag可以結合：`ls -al`同時有`-a`跟`-l`的效果

> 不一定每個指令的flag都能結合，還是要看說明

> 所以簡單來說你絕大部分時間都是打`ls -alh`，不過當你檔案太多你可能就會需要找一下

> Hidden Files就是檔名前面加個`.`，至於為什麼，傳說中是`ls`當初在寫的時候因為要隱藏掉`.`跟`..`這兩個特別的目錄，但忘了設定`.xxx`要顯示，就被沿用下來(source:[dotfiles · GitHub Topics](https://github.com/topics/dotfiles))

> 有個東東叫做`sl`，他可以在你打`ls`打成`sl`的時候跑過一個火車[mtoyoda/sl: SL(1): Cure your bad habit of mistyping](https://github.com/mtoyoda/sl)

{{< video src="https://blog-assets.hoshiyomi-dev.work/sl-demo.mp4" >}}

範例輸出：

> 用`/usr/bin/ls`是因為我的`ls`是`eza`的alias，懶得為了這篇改

```zsh
❯ /usr/bin/ls -lah
total 88K
drwxr-xr-x 15 susamogus susamogus 4.0K Nov 23 07:54 .
drwxr-xr-x 68 susamogus susamogus 4.0K Dec 18 00:50 ..
drwxr-xr-x  2 susamogus susamogus 4.0K Nov 22 14:17 archetypes
drwxr-xr-x  3 susamogus susamogus 4.0K Nov 16 00:28 assets
-rw-r--r--  1 susamogus susamogus 3.1K Oct 24 15:38 CLAUDE.md
drwxr-xr-x  3 susamogus susamogus 4.0K Oct 10 18:32 content
drwxr-xr-x  2 susamogus susamogus 4.0K Aug 18 11:36 data
drwxr-xr-x  9 susamogus susamogus 4.0K Dec 18 03:59 .git
drwxr-xr-x  3 susamogus susamogus 4.0K Aug 18 12:13 .gitea
-rw-r--r--  1 susamogus susamogus  149 Nov 23 07:54 .gitignore
-rw-r--r--  1 susamogus susamogus  112 Oct 10 18:33 .gitmodules
-rw-r--r--  1 susamogus susamogus    0 Aug 18 11:36 .hugo_build.lock
-rw-r--r--  1 susamogus susamogus 4.7K Aug 18 13:16 HUGO-GUIDE.md
-rw-r--r--  1 susamogus susamogus 3.6K Dec  6 15:35 hugo.toml
drwxr-xr-x  2 susamogus susamogus 4.0K Aug 18 11:36 i18n
drwxr-xr-x  5 susamogus susamogus 4.0K Dec 12 21:30 layouts
drwxr-xr-x 13 susamogus susamogus 4.0K Dec 16 19:27 public
drwxr-xr-x  2 susamogus susamogus 4.0K Nov 23 07:54 scripts
drwxr-xr-x  3 susamogus susamogus 4.0K Nov 17 03:45 static
drwxr-xr-x  3 susamogus susamogus 4.0K Oct 10 18:33 themes
drwxr-xr-x  3 susamogus susamogus 4.0K Aug 18 12:21 .wrangler
-rw-r--r--  1 susamogus susamogus  156 Sep  7 12:13 wrangler.toml
```

> 前面那堆資訊之後再說明，不然這篇大概會超級長

---

### mkdir

> "MaKeDIRectory"

創建目錄

- `mkdir </path/to/directory>`：創建`/path/to/directory`，`/path/to`這個目錄一定要先存在
- `mkdir -p </path/to/directory>`：創建`/path/to/directory`，且會創建`directory`的所有的Parent Directory，如果原本不存在

可以是相對路徑也可以是絕對路徑

---

### touch

> 摸一下

創建空檔案，如果檔案已經存在則更新他的最後編輯時間，但結果來說最後你`touch`的檔案的最後編輯時間就會是你下指令的時間

語法：`touch <file>`

---

### cat

> conCATenate，但可以記成貓就好

最基本用途是把檔案的東西倒出來看，也可以把多個檔案的東西併在一起然後倒出來看。
語法：`cat [files]`，`[files]`可以是很多個，當只打`cat`的時候他會複製stdin到stdout

---

### cp

> "CoPy"

複製檔案

語法：`cp <src> <dest>`

src可以是很多個檔案，但dest就只能有一個

你也可以寫`cp -t <dest> <src>`

如果你想要把整個Directory底下的東西複製，例如`~/my-java-project/`底下的東西複製到`~/my-java-project-rust-rewrite/`，你可以用`-r`(recursive)的flag：

```zsh
mkdir -p ~/my-java-project-rust-rewrite && cp -r ~/my-java-project ~/my-java-project-rust-rewrite
```

至於這個`&&`是啥意思一樣之後再說

---

### mv

> "MoVe"

移動檔案

其實和cp語法基本一模一樣，差別在於一個是複製一個是剪下

不過你對於某目錄的剪下不需要用`-r`，為什麼的話之後再說因為這涉及到`inode`是啥東西，偏作業系統底層實作

還有，要重新命名檔案也是用`mv`，例如我想要把`a.cpp`重新命名成`sus.cpp`，就直接`mv a.cpp sus.cpp`

---

### rm

> "ReMove"

刪除檔案

語法：`rm <file>`，`<file>`可以是很多個

有幾個flag比較重要：

- `-r`：recursivly，一樣用在刪除某個非空目錄。
- `-f`：跳過問你是不是真的要刪除某個檔案
- `-i`：會問你是不是真的要刪除某個檔案

> 記得，`rm`成功之後，雖然硬碟使用量是下降了，檔案也不見了，但其實資料還沒被擦掉，畢竟每次的寫入都會讓你的硬碟壽命減少一點點，所以作業系統只會把它記為不見了。至於怎麼把資料救回來再說吧

> 所以這就是為什麼別下`rm -rf /*`

> 有個`rmdir`的指令是拿來刪除空目錄的，你會想我全部都用`rm -r`就好啦幹嘛用這個？不過這個滿有用的，因為他只要看到裡面還有東西他就不會移除，多一層保護這樣

---

### clear

清理指令跟輸出，還你一個乾淨的Terminal

---

## 神秘習題

1. 在`~/Desktop/`目錄下創建`my-first-python-project`
2. 在`my-first-python-project`中，新增檔案`README.md,main.py`
3. 在`my-first-python-project`中，新增目錄`docs/`
4. 用你會的方法將`main.py`填入以下內容：

```python
import secrets
print("# my-first-python-project is cool")
print("This is going to be inside a markdown file")
print("\n---\n")
for i in range(1, 5 + 1):
    print(f"- Token #{i} : {secrets.token_hex(8)}")
```

5. 將`python3 main.py`stdout中輸出的內容丟進`docs/output.md`（參考：[Redirections (Bash Reference Manual)](https://www.gnu.org/software/bash/manual/html_node/Redirections.html)）
6. 檢視`docs/output.md`內容，把它記下來（可以先記到其他地方）
7. 將`docs/output.md`重新命名為`docs/README2.md`
8. 進到`docs`目錄中，把`README2.md`複製成整個project的`README.md`，也就是說，`~/Desktop/my-first-python-project/README.md`裡面的內容要和`~/Desktop/my-first-python-project/docs/README2.md`一樣。

> 如果你看不懂那堆python的話，你可以去問AI。總之他會生5個token，這個token是和時間有關的，也就是說你不同時間跑一定會產生不一樣的token，這樣就可以看你是不是直接再跑一次`python3 main.py`的了

> 8. 不可以直接再跑一次`python3 main.py`，然後把輸出重新導向到`README.md`

## Tips and Tricks

假設你用bash或zsh

- 通常目前使用者的home directory會記為`~`，也可以透過`$HOME`來取得
- 你可以搞一些常用的alias，例如`alias ll='ls -alh'`
- zsh跟bash都支援vi mode和emacs mode，可以透過`set -o vi`或`set -o emacs`來使用。如果你用[ohmyzsh](https://github.com/ohmyzsh/ohmyzsh)的話可以用[jeffreytse/zsh-vi-mode](https://github.com/jeffreytse/zsh-vi-mode)插件
- cd要打整個路徑，但你忘記路徑了？你可能在找這個：[ajeetdsouza/zoxide](https://github.com/ajeetdsouza/zoxide)
- 可以使用Ctrl + r來搜尋Shell紀錄，但沒有fuzzy finding，你可以參考：[Installation - Atuin Docs](https://docs.atuin.sh/18.20/guide/installation/)
- 按tab通常能auto-complete，但大多數指令其實要額外設定completion script，例如[gen-completions - Atuin Docs](https://docs.atuin.sh/latest/reference/gen-completions/)

### dotfiles是什麼

Hidden Files就是檔名前面加個`.`，而在使用者的家目錄中會有些目錄是專門放使用者應用程式的設定的，例如`~/.config/`、`.bashrc`、`.bashprofile`、`.vimrc`。

這些設定檔案會被叫做`dotfiles`，例如我的：<https://github.com/xDDoubleTea/dotfiles>，你可以直接在剛裝好的arch linux上完全複製我的環境，我用虛擬機測過應該是沒問題，目前應該只支援ubuntu、debian、freebsd和macos的樣子我忘了，而且只有arch linux上面會幫你裝hyprland

這個東西的目的就是讓你可以快速的把自己熟悉的環境架好

### 手打mv跟cp，但要移動或複製一堆檔案怎麼辦

神秘的regex又派上用場了：

假設今天我想要移動`a/very/long/directory/name/text1.txt`、`a/very/long/directory/name/file1.txt`、`a/very/long/directory/name/real6767.txt`、`a/very/long/directory/name/ppp.mp4`，到`~/another/long/directory/name/`，你可以：

```zsh
mv a/very/long/directory/name/*.* -t ~/another/long/directory/name
```

但如果在`a/very/long/directory/name/`裡面還有`xxx.gif,abc.md`你不想動呢？上面的regex就會match到這兩個檔案，但你不想，所以你可以：

```zsh
mv a/very/long/directory/name/{text1.txt,file1.txt,real6767.txt,ppp.mp4} -t ~/another/long/directory/name/
```

或者你也可以用inline for loop：

```zsh
SRC=a/very/long/directory/name; DEST=~/another/long/directory/name/; for f in text1.txt file1.txt real6767.txt ppp.mp4; do mv $SRC/$f $DEST; done;
```

後面比較像Agent會用的，為啥我也不知道但反正它們很常這樣用，我想其中一個好處是可以對同個檔案做不只一件事情吧

當然了換成`cp,mkdir,rm,touch`也支援這語法

### cat輸出一大堆，我要一直用滑鼠滑怎麼辦？

老解法是`cat xxxxx | less`，但我都用[sharkdp/bat: A cat(1) clone with wings.](https://github.com/sharkdp/bat)

至於這個絕對值符號是啥之後再說吧

### Manual page好難滑動

如果你沒有裝`less`的話他應該會叫`more`，我建議還是裝`less`。

你可以透過設定環境變數：`PAGER=bat`或是`PAGER=less`，然後再觸發`man`指令。例如：`PAGER=bat man man`，他就會用`bat`來開manual page，就會支援語法高亮，還有你自訂的`bat`主題之類的

### Manual page太長了我都看不懂

絕對的看不懂，由此而生的是：[tldr-pages/tldr](https://github.com/tldr-pages/tldr)

不過當然也不是每個指令都有

### 啊沒有Manual page怎麼辦

通常指令都有自己的help page，你可以透過嘗試以下幾招，假設`cust-cmd`是我想要查詢用法的指令：

```zsh
man cust-cmd
# nothing? no problem!
tldr cust-cmd
cust-cmd help
cust-cmd -help
cust-cmd --help
cust-cmd -h
cust-cmd
# 這個最後跑是因為搞不好cust-cmd有什麼奇怪的行為，建議別亂跑除非你知道這在幹嘛
# 不過搞不好他也不吃參數也說不定，一開始可能就gg了
# 所以簡單來說不要亂下載你不知道在幹嘛的東西
```

都沒有的話？

> gg, you're on your own

### 檔案操作要打好多指令太麻煩了

這就是為什麼file manager存在

<https://wiki.archlinux.org/title/List_of_applications/Utilities#File_managers>

Terminal中也有file manager，我用的是[Yazi](https://yazi-rs.github.io/)

### Terminal單開但我一直忘記剛剛檔名叫什麼

你可能在找：[Terminal multiplexer - Wikipedia](https://en.wikipedia.org/wiki/Terminal_multiplexer)

我用的是[Home · tmux/tmux Wiki](https://github.com/tmux/tmux/wiki)

比較現代而且說會取代tmux的是[Zellij](https://zellij.dev/)

當然了，現在的terminal emulator其實都支援tabs，[kitty](https://sw.kovidgoyal.net/kitty/)還支援split view，[Konsole](https://apps.kde.org/konsole/)和[Ghostty](https://ghostty.org/)也有

### 我想要把檔案的絕對路徑複製給Agent看怎麼辦？

```zsh
realpath <file>
```

`<file>`可以是絕對路徑跟相對路徑，只是你如果已經知道絕對路徑了那你幹嘛還要用這個勒

### ls好難看

[eza: the next ls](https://eza.rocks/)

這邊我有`alias ll='eza -alhF --icons --color=always --group-directories-first'`

![ezademo](https://blog-assets.hoshiyomi-dev.work/ezademo.png)

## 下一篇

應該是如何在terminal中編輯檔案，還有一些神秘的zsh語法

再下一篇應該會說權限跟使用者管理，這其實滿有用的，你當然可以讓coding agent住進沙盒，但另一個做法可以直接開個使用者給他，不過這比較難管理就是了

可能還會有支線是git跟github神奇教學，反正我想到啥打啥就對了

> 結果這篇還是超級長我的天
