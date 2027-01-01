---
date: "2027-01-01T15:39:55+08:00"
draft: false
title: "舊顯卡就不值得拿來跑本地 AI 了嗎"
description: "我如何使用老到不行的 RX 570 來幫我的本地 AI 體驗更好"
cover:
  image: "https://blog-assets.hoshiyomi-dev.work/rx570.jpg"
  alt: "rx570"
categories: ["伺服器"]
tags: ["local-llm", "server", "VPN"]
# series: []
---

## 前言

本篇預設讀者已經知道以下

- `ollama` 設定
- `llama.cpp` 設定
- `docker compose`
- [open-webui](https://github.com/open-webui/open-webui)
- `NetBird`

### 架構

`ollama` 架在我的 `Arch Linux` 主力機上，為了方便我們叫他 `Arch` 機。使用 [Arch Linux - ollama-cuda 0.40.26-1 (x86_64)](https://archlinux.org/packages/extra/x86_64/ollama-cuda/) 的包，以及使用 `/etc/systemd/system/ollama.service.d/environment.conf` 來改寫以下環境變數：

```
Environment=HOME=/var/lib/ollama
OLLAMA_MODELS=/mnt/fast/ollama
OLLAMA_HOST=0.0.0.0
OLLAMA_KEEP_ALIVE=30m
```

這邊用 `0.0.0.0` 是因為我前面還有一個路由器擋著，沒有 forward `11434`。

其他的 Open WebUI、`NetBird` 和 `llama.cpp` 都是架在我的 Homelab 上，跑的是 `Ubuntu Server 24.04`。兩個服務都是用 `docker compose` 來架的。

Open WebUI、`llama.cpp` 跟 `ollama` 都只能在 `NetBird` 底下存取。

`Arch` 機的 specs

![specs](https://blog-assets.hoshiyomi-dev.work/arch-specs.png)

Homelab 的 specs

![specs](https://blog-assets.hoshiyomi-dev.work/hl-specs.png)

> Homelab 當然不是跑 Hyprland，這只是 ssh，Homelab 是 headless 的

> 總之 `Arch` 上用的是 `RTX 4070 Ti 12GB`，然後 Homelab 上是用 `RX 570 4GB`。

## 遇到的問題

`RTX 4070 Ti` 只有 12 GB 的 VRAM，所以如果跑參數大一點的模型，VRAM 會全部被佔滿（就算是 `MoE` 也還是會發生），推論速度其實也沒有很快（`gemma4:26b` 實測約 `50 tok/s`），且把 `num_ctx` 調大的話也就會用到系統的記憶體。

Open WebUI 中，有對話中的 Follow up question 生成，和標題生成的功能，這些功能預設會呼叫目前載入的模型，比方說假設我問的是 `gemma4:26b` 問題，那他就會預設用 `gemma4:26b` 來生成標題跟 Follow up。不過因為推論速度不快，且參數如果是跟隨原本的會話中的參數，他就會開始做思考，會拖很久才生成出來，可是如果又調生成時的參數，他會造成模型一直需要冷啟動。

我提到的 Open WebUI 中的功能：

![openwebui feature](https://blog-assets.hoshiyomi-dev.work/open-webui-followup-and-title.png)

> 26b 參數在 12 GB 的 VRAM 上是很難跑得這麼快的，不過因為 `gemma4:26b` 本身是 `MoE`，才可能這麼快。

如果想用聰明點的模型，例如 `qwen 3.8:27b`，而且是 dense 的模型，你大概不會想要讓他生成 Follow up 跟標題。在我這邊不改任何設定實測是 `4 tok/s`，改 `num_ctx` 變成 `65536` 又更慢一點。

## 如何解決

這邊其實有幾條路可以走：

1. 拿出我的老到不行的 RX 570 當作 Follow up 跟標題生成的功能
2. 用 4070 Ti 跑小模型
3. 關掉 Follow up 跟標題生成的功能

我當然不想關掉那些功能，因為我有時候真的不知道該問啥，而且標題也懶得想。

起初我的確是用 4070 Ti 直接跑小模型（`gemma4:e4b`），不過這就需要把正在 VRAM 裡面的大模型先拿下來，把小模型裝上去，最後再把大模型放回去。這些都會拖一點時間，就算小模型跑得夠快，換模型的效能瓶頸也還在。

所以在這之後我就拿出了很老的 RX 570 當作這些功能的主力推論顯卡，實際測試後，跑 `gemma4:e2b` 的速度也有大約 `70 tok/s`，所以還是比 `4070 Ti` 跑大模型來得快。而且因為 Follow up 跟標題生成的功能都很簡單，所以小模型就足夠了。不過我最後是用 `gemma4:e4b`，其實也夠快了，反正 UX 夠好就好 🤓

```yml
# docker-compose.yml for llama.cpp
services:
  llama-server:
    restart: unless-stopped
    image: ghcr.io/ggml-org/llama.cpp:server-vulkan
    devices:
      - /dev/dri:/dev/dri
    volumes:
      - ./models:/root/.cache
    ports:
      - "8083:8080"
    command: >
      -hf ggml-org/gemma-4-E4B-it-GGUF:Q4_0
      --no-mmproj
      --no-mmproj-offload
      --models-max 1
      --jinja
      --host 0.0.0.0
      --port 8080
      -ngl 999
      --device Vulkan1
      --ctx-size 32768
```

## 連線問題

要讓 Open WebUI 可以用在兩個不同的地方架設的模型，顯然的就需要跨系統的通訊解決方案。這部份我使用的是自架的 `NetBird` VPN。為何不用 `Tailscale` 是因為我還是不想把自己的流量導給別人的伺服器。

在 `NetBird` 後面也有好處，因為 `NetBird` 本身就有身分組跟權限的功能，可以限制哪些裝置可以透過什麼 protocol 連線，還有單向或是雙向，而且 `NetBird` 有 ML-KEM 的 Post-quantum key exchange，可以因應最近密碼學可能被攻破的風險。

至於具體來說是如何連線的，在 Open WebUI 的設置中是這樣：

![openwebui connection settings](https://blog-assets.hoshiyomi-dev.work/open-webui-model-connection.png)

`100.121.200.34:8083` 是 Homelab 上的 `llama.cpp`，而 port 8083 本身在路由器中沒有做 forwarding，所以只有透過 `NetBird` 能夠直接連進去，不過 docker compose 設定的時候是監聽在 `0.0.0.0:8083` 就是了。

從 `https://ollama.hoshiyomi-dev.work` 可以看到我為了 `ollama` 加了 `https`，還有用我的 `Cloudflare` 域名。

跑在 `Arch` 機上的 `Caddy` 負責作為反向代理，導到 `127.0.0.1:11434`，也就是 `ollama` 監聽的地方。在 `Cloudflare` DNS 上我把 `ollama.hoshiyomi-dev.work` 指到 `100.121.174.187`，也就是 `Arch` 機的 `NetBird` IP。
當然了，這些設定都是在我發現 `NetBird` 自己就有 DNS 可以用就設定好的，現在還要改的話就有點麻煩。

目前的 `CaddyFile`

```
ollama.hoshiyomi-dev.work {
	tls {
		dns cloudflare {env.CF_API_TOKEN}
	}
	reverse_proxy 127.0.0.1:11434
}

http://blog-test.home.internal {
	reverse_proxy 127.0.0.1:1313
}

http://slides.home.internal {
	reverse_proxy 127.0.0.1:3030
}
```

這邊 `home.internal` 就是用 `NetBird` 自帶的 DNS 來設定的 `zone`。不過我目前不確定 https 怎麼弄所以就先放著。

## 一些可能的疑問

Q: 為何 Homelab 不做一個反向代理給 `llama.cpp`？

A: 這其實是一個好問題。Homelab 上的確有跑 `NGINX`，且也有在使用（每個服務都有除了 `llama.cpp` 以外），例如我連線到 Open WebUI 就是用 `https://open-webui.hoshiyomi-dev.work`。這個 `llama.cpp` 架起來的時間點滿尷尬的，是我發現 `NetBird` 本身就有 DNS 的時候，我就想說先放著之後再說這樣，反正也不急，而且應該不會有人想為了偷這種超級小模型大費周章駭進 `NetBird` 就是了。

---

Q: 為何 `ollama` 要加上 `https`？明明 `NetBird` 底層已經是用 `Wireguard` 有一層加密，而且還加上了 ML-KEM 的 Post-quantum key exchange？

A: 其實就只是因為我用 `cloudflare` 的域名，反正很容易就能加為何不加？

---

Q: Homelab 上為何跑 `NGINX` 而 `Arch` 機上跑 `Caddy`？

A: `NGINX` 的架設是在我知道 `Caddy` 之前，`Caddy` 的架設是在我知道 `Caddy` 之後（顯然的），就這樣而已。其實更早之前 Homelab 上還是用 `Apache httpd`，超老的 💀

---

Q: 除了 Open WebUI 有用到 `llama.cpp` 或 `ollama`，還有其他的地方用到嗎？

A: Nextcloud Assistant、[atuinsh/atuin-ai](https://github.com/atuinsh/atuin-ai)、還有 OpenCode，跟我不想浪費 usage 的時候且事情夠簡單的時候我會直接叫 Claude Code 或是 agy 去叫本地模型幫他做事。老實說我自己也沒有那麼常用 LLM，甚至 Weekly usage 幾乎從來沒破 50% ，所以也很少這樣做就是了。

## 結論

別放棄你的舊顯卡，它可能還可以幫你作一些雜事

之後再補 RX 570 插在 Homelab 上的照片 🤓
