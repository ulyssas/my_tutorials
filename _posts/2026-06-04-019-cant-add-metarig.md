---
title: "What to do when you can't add metarig"
title_ja: "メタリグを追加できないときの対処法"
redirect_from:
  - /019
  - /19
categories:
  - Tutorial-Blender
tags:
  - mmd_tools_append
  - rigify
  - metarig
gallery1:
  - img: Screenshot_2026-06-04_at_7.03.03.png
    alt: "thumbnail"
    title: "Image 1"
gallery2:
  - img: Screenshot_2025-01-11_at_3.00.56-c842dfff1c1a0a40.png
    alt: "thumbnail"
    title: "Image 1"
  - img: Screenshot_2025-01-11_at_3.01.20-bfc690494d32a250.png
    alt: "thumbnail"
    title: "Image 2"
gallery3:
  - img: Screenshot_2025-01-11_at_3.02.41-e79a4538576f344c.png
    alt: "thumbnail"
    title: "Image 1"
gallery4:
  - img: Screenshot_2025-01-11_at_3.05.44-77e20d17a72bf937.png
    alt: "thumbnail"
    title: "Image 1"
---

When adding metarig fails in MMD Tools Append, it's always because bone names are wrong.

{% include discord-gallery.html id="gallery1" %}

I checked the model, and the bones are indeed named wrong:

- 右親指０ should be renamed to 左親指０
- 右親指０.001 should be renamed to 右親指０

親指０.R should be 親指０.L, and 親指０.001.R should be 親指０.R.

{% include discord-gallery.html id="gallery2" %}

You can edit the bone names in this panel. Make sure to edit both names.

{% include discord-gallery.html id="gallery3" %}

After renaming the bones, you can now add metarig.

{% include discord-gallery.html id="gallery4" %}

credit: ぺこらマミー by 如月ふむ

<!-- ja -->

MMD Tools Appendでメタリグの追加に失敗する場合、原因は常にボーン名が間違っているためです。

{% include discord-gallery.html id="gallery1" %}

モデルを確認したところ、ボーン名が間違っていました。

- 右親指０ を 左親指０ に変更
- 右親指０.001 を 右親指０ に変更

親指０.R は 親指０.L、親指０.001.R は 親指０.R に変更します。

{% include discord-gallery.html id="gallery2" %}

このパネルでボーン名を編集できます。両方の名前を必ず変更してください。

{% include discord-gallery.html id="gallery3" %}

ボーン名を変更すると、メタリグを追加できるようになります。

{% include discord-gallery.html id="gallery4" %}

credit: ぺこらマミー by 如月ふむ
