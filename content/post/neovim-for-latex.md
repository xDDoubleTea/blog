---
date: "2026-12-29T23:12:50+08:00"
draft: false
title: "如何在 Neovim 中寫 LaTeX"
description: "介紹如何本地編譯 LaTeX 並用 Neovim 的插件來編輯"
cover:
  image: "https://blog-assets.hoshiyomi-dev.work/neovim-for-latex-luasnip.png"
  alt: "latex thing"
categories: ["工具介紹"]
tags: ["neovim", "latex"]
series: ["Neovim"]
---

## 前言

這篇不會把所有細節都寫出來，因為我懶

主要是寫有哪些工具可以用，還有都用 Neovim 了你應該會看文檔吧

我也不會在這裡寫一堆 LaTeX 的教學，應該會開另一篇

## Neovim

<https://neovim.io/doc/install/>

當然了，vim 也是個好東西，兩者都很好，缺點就只是學習曲線很陡

### 設定

> 這邊快速說一下，不過應該也會花另一篇在 Neovim 上

> 坑真的有夠多但不夠多的話我好像也不能水一些文 💀

新手會建議使用設定好的 Neovim Distribution，例如

- [🚀 Getting Started | LazyVim](https://www.lazyvim.org/)
- [NvChad](https://nvchad.com/)

最底層其實是用 [folke/lazy.nvim: 💤 A modern plugin manager for Neovim](https://github.com/folke/lazy.nvim)

Neovim 本身可以透過寫 [Lua](https://www.lua.org/) 來設定。

我目前在用的設定檔是全自訂的，可以在這裡找到：<https://github.com/xDDoubleTea/dotfiles/tree/main/nvim/.config/nvim>

> 其實是偷來的

## 在本地編譯 LaTeX

在用 Neovim 寫$\LaTeX$之前你要先能夠在本地編譯$\LaTeX$文件。這邊就不詳細帶了，可以去看 <https://wiki.archlinux.org/title/TeX_Live>。

> 我感覺我這篇越來越水了

我們會需要 `xelatex` ，當然假設你要打中文字，如果不用的話就不強迫。我的模板：

> 模板有加滿多包的，主要是為了畫圖，直接算數，還有 tikz 跟 minted

{{<collapse summary="模板（點我）">}}

{{< gist xDDoubleTea ad50fef8b5b9927eadb73e970f3046b0 >}}
{{</collapse>}}

- 編譯：`latexmk -xelatex filename.tex`
- 清理不必要的檔案：`latexmk -c`

> 建議在工作完成一個段落之後再做清理，這些檔案是有用的。

### 如何直接控制輸出的 PDF 檔案的名字

在編譯的時候可以使用 `-job_name=desired_name`

### .latexmkrc

基本上就是一個設定檔，你可以放在跟 `.tex` 同個目錄下。這樣每次在使用 `latexmk` 編譯的時候，他都會讀取你的設定檔。你也可以弄一個 User wide 甚至 System wide 的。

參考資料：

- [latex-cookbook/.latexmkrc at main · alexpovel/latex-cookbook](https://github.com/alexpovel/latex-cookbook/blob/main/.latexmkrc)
- [The latexmkrc file | Overleaf docs](https://docs.overleaf.com/managing-projects-and-files/the-latexmkrc-file)

## VimTex

[lervag/vimtex: VimTeX: A modern Vim and neovim filetype plugin for LaTeX files.](https://github.com/lervag/vimtex?tab=readme-ov-file)

### 安裝

這邊預設你已經裝好 LazyVim 了，且假設你沒有改預設`nvim`會讀取的路徑。在`~/.config/nvim/lua/plugins/vimtex.lua`加入一個自定義插件：

```lua
-- ~/.config/nvim/lua/plugins/vimtex.lua
return {
  "lervag/vimtex",
  event = "VeryLazy",
  config = function()
    -- vim.g.vimtex_view_method = "zathura"
    vim.g.vimtex_view_general_viewer = "okular" -- Set the pdf previewer to okular
  end,
}
```

你當然可以把 PDF 預覽改成你想要的，我目前改成用`qpdfview`，主要是他可以記得我上次開了什麼，可以在我的`dotfiles`的`nvim`路徑下找到：

```lua
-- ~/.config/nvim/lua/custom/plugins/vimtex.lua
return {
    "lervag/vimtex",
    lazy = false,
    config = function()
        -- vim.g.vimtex_view_method = "zathura"
        vim.g.vimtex_quickfix_open_on_warning = 0
        vim.g.vimtex_view_general_viewer = "qpdfview --unique"
    end,
}
```

### 如何使用 VimTex

老實說，主要會用到的只有`\ll`、`\lc` 或 `\lv`，其它幾乎不會用到，反正當你打開 `.tex` 檔案，你就按 `\ll` ，vimtex 就會開始嘗試編譯，然後用你選擇的 PDF 瀏覽器幫你打開檔案

文檔：[vimtex/DOCUMENTATION.md at master · NvimTeX/vimtex](https://github.com/NvimTeX/vimtex/blob/master/DOCUMENTATION.md)

## Snippet 設定

> 如果你是用 LazyVim 或是用我的設定檔應該什麼都不用裝。

寫 $\LaTeX$ 最需要的東西是巨集，沒有的話會要打很多字，所以可以安裝 [L3MON4D3/LuaSnip: Snippet Engine for Neovim written in Lua.](https://github.com/L3MON4D3/LuaSnip)

文檔：

[LuaSnip/DOC.md at master · L3MON4D3/LuaSnip](https://github.com/L3MON4D3/LuaSnip/blob/master/DOC.md)

然後搭配 [saghen/blink.cmp](https://github.com/saghen/blink.cmp) 就可以：

![](https://blog-assets.hoshiyomi-dev.work/neovim-for-latex-luasnip.png)

按下 Return 後：

![](https://blog-assets.hoshiyomi-dev.work/neovim-for-latex-luasnip-complete.png)
