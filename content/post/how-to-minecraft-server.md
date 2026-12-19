---
date: "2026-12-03T20:36:19+08:00"
draft: false
title: "如何在你的電腦上架設 Minecraft 伺服器"
description: "在自己的電腦上架設 Minecraft 伺服器給朋友玩"
cover:
  image: "https://blog-assets.hoshiyomi-dev.work/how-to-minecraft/server-gui-2.png"
  alt: "server cover"
categories: ["伺服器", "Minecraft"]
tags: ["Linux", "Server", "Networking", "VPN", "docker", "Minecraft"]
series: ["自架服務"]
---

## 前言

這篇文將在這個大 2026 AI 時代，純人工帶你開始架設第一個自架服務。

為何還要在這個時代寫這篇文呢？明明 AI 問一問就有了啊？但是有的時候 AI 的解法不一定有把每個細節都做對，有時候一點小差錯可能會消耗你很多 token 去解問題，你肯定不希望這種事情發生吧？
所以寫這篇文的意義一個是為了想入門最簡單的自架服務，但不想把大腦外包給 AI 做的人；另一個意義其實是當你的 AI 在閱讀這篇文的時候，可以確定把細節都做對。

為何明明<https://playit.gg>、essential mods、甚至 lunar client 都可以直接開私人伺服器給朋友直接玩，還需要自己架伺服器呢？
你都點進來這裡了，想必是想要學習技術的人吧？這些模組或雲服務當然可以開伺服器，但是他省去了你學習的機會，以至於如果你真的想維運一個伺服器，只用過這些東西可能還是不夠，還是會碰到很多問題。這篇文想做的就是給想從網路，伺服器跟伺服器設定，維護一個完全屬於自己，完全能夠掌控的伺服器的人，能夠少走很多彎路。

示範時作業系統使用的是 Arch Linux，不過任何的 Linux 發行版應該都是差不多的，如果需要 Windows 上如何架設的話在這篇文下面留言，或者，把這篇文直接餵給 AI，應該就會告訴你關鍵的地方怎麼操作了

如果你用 mac，建議不要開伺服器。

## Minecraft 伺服器下載

### 官方

這邊能下載到最新版本：<https://www.minecraft.net/en-us/download/server>

如果你想要其他版本，可以去官方啟動器，選擇你想要的版本，再按下 server.jar 的下載按鈕：

![示意圖](https://blog-assets.hoshiyomi-dev.work/how-to-minecraft/mclauncher-server-dl.png)

### 第三方

#### Paper

從這裡可以選擇版本下載：<https://fill-ui.papermc.io/projects/paper>

#### Folia

從這裡可以選擇版本下載：<https://fill-ui.papermc.io/projects/folia>

## Minecraft 伺服器啟動

不管你是用什麼下載，這邊啟動流程是差不多的，只要把`server.jar`改成你下載下來的檔名就行，不過 Paper 跟 Folia 可以參考他們的 Recommended Flags

在你剛剛下載到的資料夾中打開 terminal

```
cd /path/to/server.jar
java -Xmx4G -Xms4G -jar server.jar
```

說明一下這些參數代表什麼意思：

- `-Xmx4G`：最大允許的記憶體限制`4G`
- `-Xms4G`：一開始的給 JVM 的記憶體`4G`
- `-jar server.jar`：給定的`jar`檔案

所以如果你想要給伺服器更多記憶體，就是把`-Xmx4G`調成可能`-Xmx8G`；如果你的電腦比較缺記憶體，可以調成`-Xmx2G`，當然，你的`-Xms`後面接的數字一定要比你調的`-Xmx`數值小，因為`-Xmx`設置的是最大限制

第一次執行的時候應該不會直接成功跑起來，你應該會看到

```
[23:00:29] [ServerMain/INFO]: You need to agree to the EULA in order to run the server. Go to eula.txt for more info.
```

這個時候，打開 eula.txt，將`eula=false`改成`eula=true`

![示意圖](https://blog-assets.hoshiyomi-dev.work/how-to-minecraft/edit-eula.png)

接下來，再跑一次

```
java -Xmx4G -Xms4G -jar server.jar
```

應該就會成功跑起來了

你只要看到`Done (xxxx s)!`就代表已經開好了

```
[23:04:00] [ServerMain/INFO]: Environment: Environment[discoveryUrl=https://discovery.minecraftservices.com/minecraft/client, name=PROD]
[23:04:00] [Worker-Main-7/INFO]: No existing world data, creating new world
[23:04:00] [Worker-Main-3/INFO]: Loaded 1866 advancements
[23:04:00] [Server thread/INFO]: Starting minecraft server version 26.3
[23:04:00] [Server thread/INFO]: Loading properties
[23:04:00] [Server thread/INFO]: Default game type: SURVIVAL
[23:04:00] [Server thread/INFO]: Generating keypair
[23:04:00] [Server thread/INFO]: Starting Minecraft server on *:25565
[23:04:01] [Server thread/INFO]: Preparing level "world"
[23:04:01] [Server thread/INFO]: Selecting global world spawn...
[23:04:02] [Server thread/INFO]: Loading 0 persistent chunks...
[23:04:02] [Server thread/INFO]: Preparing spawn area: 100%
[23:04:02] [Server thread/INFO]: Time elapsed: 1218 ms
[23:04:02] [Server thread/INFO]: Done (1.312s)! For help, type "help"
[23:04:02] [Server thread/INFO]: Saving chunks for level 'ServerLevel[world]'/minecraft:overworld
[23:04:02] [Server thread/INFO]: Saving chunks for level 'ServerLevel[world]'/minecraft:the_end
[23:04:02] [Server thread/INFO]: Saving chunks for level 'ServerLevel[world]'/minecraft:the_nether
```

![示意圖](https://blog-assets.hoshiyomi-dev.work/how-to-minecraft/server-gui-1.png)

如果你想要傳送管理員指令，比如想要停掉伺服器就可以：

![示意圖](https://blog-assets.hoshiyomi-dev.work/how-to-minecraft/server-gui-2.png)

當你開起來之後，你可以打開你的遊戲測試看是不是能夠連得上，當然你開的遊戲版本要對。在你的 Server Address 欄位打上 localhost

![示意圖 - 如何加入伺服器](https://blog-assets.hoshiyomi-dev.work/how-to-minecraft/join-server.png)

較新的版本可能會遇到白名單問題：

![示意圖 - 被白名單擋掉](https://blog-assets.hoshiyomi-dev.work/how-to-minecraft/join-server-not-whitelist.png)

這時候就回到你的 gui 裡面，打上`/whitelist add <你的Minecraft名稱>`，然後`/whitelist reload`

![示意圖 - 如何加入白名單](https://blog-assets.hoshiyomi-dev.work/how-to-minecraft/whitelist-command.png)
![示意圖 - 成功加入](https://blog-assets.hoshiyomi-dev.work/how-to-minecraft/successfully-join-server.png)

接下來的事情都和 Minecraft 基本上無關了，我們想要讓別人也能夠加入這個伺服器，所以我們必須要把網路弄好

## 網路設定

### 使用 VPN

這是比較能夠確保你能夠跟著做的方法。

在我那年代（好老）是使用[VPN.net – Hamachi by LogMeIn](https://vpn.net/)，問題是這個東西老實說並不是那麼的好用，效能也不太好，而且免費方案只有 5 個人可以同時連線，不如使用 essential mods 的連線。

我現在會推薦的是使用[Tailscale | Secure Connectivity for AI, IoT & Multi-Cloud](https://tailscale.com/)，這是現代的 VPN，底層是使用[WireGuard: fast, modern, secure VPN tunnel](https://www.wireguard.com/)，或是用[NetBird - Open Source Zero Trust Networking](https://netbird.io/)的雲端版本

假設你像我一樣，連 VPN 都不想要用其他人幫你弄好的服務，全部都想要自己來，你可以自己架[Headscale](https://headscale.net/stable/)或是[NetBird - Open Source Zero Trust Networking](https://netbird.io/)，但老實說，為了一個 Minecraft 伺服器搞這麼多，是有點太過了。這邊比較適合已經架好的人，雖然我覺得已經架好的人大概根本不用看這篇文就是了，所以我不會在這篇文講這兩個自架方案，我會放在另一篇文說明怎麼架自己的 VPN 伺服器

---

如果你選用 Tailscale...

先下載<https://tailscale.com/download>，選擇你的作業系統。如果你的 Linux 發行版有提供套件且是最新版，建議直接用套件管理員來裝。

這邊用 Arch Linux 當範例，在你的 Terminal 打

```
sudo tailscale up
```

他應該會給你訊息：

```
To authenticate, visit:

	https://login.tailscale.com/a/g8d39e0c43f5fdc50
```

接下來在網頁，選擇你想要用來註冊的帳號（可以用 google 帳號）。

登入後他會問你一些問題，隨便點應該沒差

總之到了 console，畫面如下：

![tailscale console](https://blog-assets.hoshiyomi-dev.work/how-to-minecraft/tailscale-console.png)

點你的裝置的三個點，應該會出現 share，這邊就點 Copy share link 分享給其他人，這樣別人安裝完 tailscale 後就有辦法透過你的 IP 加入伺服器。

如果沒把 Reusable Link 打開，連結只能用一次，如果你要給多個人，可以把 Reusable Link 打開，貼在某個群組的公告之類的

![tailscale console share](https://blog-assets.hoshiyomi-dev.work/how-to-minecraft/tailscale-console-share.png)

最後，你的伺服器 IP 就是 ADDRESSES 那欄的數字。如果加入上遇到問題，可以檢查防火牆設定。Linux 用 ufw 的話：`ufw status`，查看 port 25565 是不是有 allow。

---

如果你選用 Hamachi...網路上有很多資源可以搜尋，而且我現在建議不要用 Hamachi，不僅是因為是閉源，而且他的免費版本只允許 5 個人同時連線，所以如果你朋友很多的話，就不是個好主意。

---

如果你選用其他的，道理其實都是差不多的：登入，複製連結，看你自己的 IP，然後給別人連結。

### 公網直接開

這比較難，且需要你有辦法知道你家路由器的管理員密碼，以設定 Port Forwarding。如果你家是動態 IP，也會需要使用 ddns 服務

這個比較不安全，任何人都有辦法連到你的伺服器，就算你有開白名單，如果 Minecraft 本身的通訊協定有漏洞，有可能你的電腦就被入侵了。所以建議如果要長期開的話，要隨時關注最新資安新聞

**第一步**

先找你家路由器的 IP 地址，通常是`192.168.0.1`

不知道如何找？

- 如果你是 Windows，按搜尋並打`cmd`，下`ipconfig`，找到有乙太網路介面卡的那段，如果是`192.168.x.x`，先試試看`192.168.0.1`。如果不是或者是`192.168.0.1`打不開，就把`ipconfig`的輸出複製貼上去問 AI。每個人家裡路由器型號都不一樣，我在這邊也不可能 cover 所有的可能

- 如果你用`Linux`發行版，且有安裝`NetworkManager`，通常直接下`ip addr`，找到你的網路介面卡，像我這邊是

```
2: eno1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 10:7c:61:08:aa:dc brd ff:ff:ff:ff:ff:ff
    altname enp8s0
    altname enx107c6108aadc
    inet 192.168.50.32/24 brd 192.168.50.255 scope global noprefixroute eno1
       valid_lft forever preferred_lft forever
    inet6 fe80::390d:25b4:59d9:a590/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```

可以看到我的 LAN 地址是`192.168.50.32`，且 prefix len 是`/24`，代表 subnet mask 是`255.255.255.0`，通常這代表`192.168.50.1`是我的路由器。
如果不確定就去找`default gateway`，透過`nmcli`可以看到：

```
eno1: connected to Wired connection 1
        "Realtek RTL8125"
        ethernet (r8169), 10:7C:61:08:AA:DC, hw, mtu 1500
        ip4 default
        inet4 192.168.50.32/24
        route4 192.168.50.0/24 metric 100
        route4 default via 192.168.50.1 metric 100
        inet6 fe80::390d:25b4:59d9:a590/64
        route6 fe80::/64 metric 1024
```

`default via 192.168.50.1`就代表我的路由器 IP 是`192.168.50.1`

> 如果你不用`NetworkManager`，那我想你應該會自己找了，不過`ifconfig`通常都有用

> 記得把 LAN 地址記下來

![登入介面](https://blog-assets.hoshiyomi-dev.work/how-to-minecraft/router-signin.png)

**第二步**

接下來用你找到的管理員密碼來登入，有些路由器會設定一般使用者但沒有管理員權限，所以如果你用一般使用者登入，不一定能夠設定 Port Forwarding。

找到 Port Forwarding 的地方，把你剛剛得到的 LAN 地址取代掉我的`192.168.50.32`：

![Port Forwarding](https://blog-assets.hoshiyomi-dev.work/how-to-minecraft/router-port-forwarding-fill.png)

其他除了 Service Name 都不要改。

**第三步**

儲存並套用之後，到<https://dnschecker.org/port-scanner.php>，來確定外面能夠連得到 Port 25565。

![Port Forwarding Test](https://blog-assets.hoshiyomi-dev.work/how-to-minecraft/router-port-forwarding-test.png)

接下來會出現兩種情況：

![Port Forwarding Test timeout](https://blog-assets.hoshiyomi-dev.work/how-to-minecraft/router-port-forwarding-test-timeout.png)

或

![Port Forwarding Test open](https://blog-assets.hoshiyomi-dev.work/how-to-minecraft/router-port-forwarding-test-successful.png)

1. 第一種情況有可能是你的防火牆擋掉了，或者是你的伺服器根本沒開。

首先把防火牆關掉：

- Windows 就是去控制台把防火牆整個關掉

- Linux，如果你用 ufw，那就是一行`ufw allow in to any port 25565 proto tcp`然後`ufw reload`。

然後再確定你的伺服器已經開了，且監聽在 port 25565 上。

`[14:14:19 INFO]: Starting Minecraft server on *:25565`

2. 第二種情況代表別人就可以透過你的公網 IP 來連到你的伺服器啦

### 公網 IP 在我睡醒之後換了，怎麼辦

這時候你就需要 DDNS，或者是自己的 Domain Name 了。

我會建議一開始先用[No-IP | Smarter DNS Starts Here](https://www.noip.com/)，等你熟了網路之後再用 Domain Name。我的 Domain Name 是跟[Cloudflare](https://www.cloudflare.com/)買的，一年也才 300 多台幣而已。

這篇文不會寫怎麼用 NO-IP，應該會在其他文內寫，畢竟這和 Minecraft 伺服器比較沒有關係。

## 一些小東西

### Docker

如果你覺得每次重開電腦，都還要手動重開你的伺服器很麻煩，你可以用[itzg/docker-minecraft-server](https://github.com/itzg/docker-minecraft-server)。這邊就不講怎麼裝 docker 了，還有更多設定可以在這裡看：<https://docker-minecraft-server.readthedocs.io/en/latest/>

```yaml
# docker-compose.yml
services:
  mc:
    image: itzg/minecraft-server:latest
    pull_policy: daily
    tty: true
    stdin_open: true
    ports:
      - "25565:25565"
    environment:
      EULA: "TRUE"
    volumes:
      # attach the relative directory 'data' to the container's /data path
      - ./data:/data
```

然後存檔，`docker compose up -d`。

這邊建議你先`mkdir -p ./data`，不然直接跑的話`./data`的 owner 可能會是`root`。

### 備份

手動備份，或是叫 AI 幫你寫腳本備份，其實應該就是一個 cron job 或是 systemd timer 的事情

這邊要說的是 iztg 給的 docker 備份[itzg/docker-mc-backup](https://github.com/itzg/docker-mc-backup/tree/master)

在剛剛的`docker-compose.yml`中，加入一個 block

```yaml
mc-backup:
  image: itzg/mc-backup
  container_name: mc-backup
  restart: unless-stopped
  environment:
    BACKUP_INTERVAL: "24h"
    PRUNE_BACKUPS_DAYS: "7"
    RCON_HOST: "mc"
  volumes:
    - ./data:/data:ro
```

之後再`docker compose up -d`
