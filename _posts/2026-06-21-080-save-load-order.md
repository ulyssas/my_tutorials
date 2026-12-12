---
title: "How to save/load bone order"
title_ja: "ボーンの並び順を保存・読み込みする方法"
redirect_from:
  - /080
  - /80
  - /tutorial-mmd/039-sort-names/
  - /039
  - /39
categories:
  - Tutorial-MMD
tags:
  - pmxe
  - rigging
gallery1:
  - img: Screenshot_2026-04-10_at_7.53.03-1c62688e9e262b49.png
    alt: "thumbnail"
    title: "Image 1"
gallery2:
  - img: Screenshot_2025-08-26_at_11.09.06-4eba89116740f758.png
    alt: "thumbnail"
    title: "Image 1"
  - img: Screenshot_2025-08-26_at_11.09.09-bdf4537e0d7fc01b.png
    alt: "thumbnail"
    title: "Image 2"
---

You can save/load bone order with [闇鍋プラグイン (EtcPlugin)](https://bowlroll.net/file/9765).

You should save the bone order before head swap, then restore order after the swap.

- Save: ボーンを並べ替えるテキストファイルを作成する。
- Load: ボーンをテキストファイルの順に並べ替えする。

It also includes plugins for morphs, joints and rigid bodies.

{% include discord-gallery.html id="gallery1" %}

This window is just a launcher for plugins (called [LimitedPluginLauncher](https://bowlroll.net/file/19593))

{% include discord-gallery.html id="gallery2" %}

<!-- ja -->

[闇鍋プラグイン (EtcPlugin)](https://bowlroll.net/file/9765)を使うと、ボーンの並び順を保存・読み込みできます。

頭部を挿げ替えする前にボーンの順序を保存し、編集後に元の順序へ戻すのがおすすめです。

- 保存: ボーンを並べ替えるテキストファイルを作成する。
- 読み込み: ボーンをテキストファイルの順に並べ替えする。

モーフ、ジョイント、剛体用のプラグインも含まれています。

{% include discord-gallery.html id="gallery1" %}

このウィンドウは、[LimitedPluginLauncher](https://bowlroll.net/file/19593)というプラグインランチャーです。

{% include discord-gallery.html id="gallery2" %}
