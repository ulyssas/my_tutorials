---
title: "How to reverse & apply vertex morphs"
title_ja: "頂点モーフを反転・適用する方法"
redirect_from:
  - /081
  - /81
categories:
  - Tutorial-MMD
tags:
  - pmxe
  - morphs
gallery1:
  - img: Screenshot_2026-04-11_at_4.35.50-48d0f646f063dd4d.png
    alt: "thumbnail"
    title: "Image 1"
  - img: Screenshot_2026-04-11_at_4.39.59-8dc330a9cd53d700.png
    alt: "thumbnail"
    title: "Image 2"
gallery2:
  - img: apply.png
    alt: "thumbnail"
    title: "Image 1"
---

You can use [闇鍋プラグイン (EtcPlugin)](https://bowlroll.net/file/9765) to reverse & apply vertex morphs.

- morph reverse: 頂点モーフからその逆モーフを作成 (under MORPH)
- morph apply: 頂点モーフの変形後位置に頂点の位置を変更する (under VERTEX)

{% include discord-gallery.html id="gallery1" %}

Also, in TransformView, if you uncheck `Vertex Morph Normalize - Save/Update`, you can apply the vertex and group morphs. Bone & UV morphs can be applied without unchecking normalize, but material morphs can never be applied.

To apply morphs, change morph values from bottom corner and click `Update Model -Curent Deformed State-`.

{% include discord-gallery.html id="gallery2" %}

<!-- ja -->

[闇鍋プラグイン (EtcPlugin)](https://bowlroll.net/file/9765)を使うと、頂点モーフを反転・適用できます。

- モーフの反転: MORPH内の「頂点モーフからその逆モーフを作成」
- モーフの適用: VERTEX内の「頂点モーフの変形後位置に頂点の位置を変更する」

{% include discord-gallery.html id="gallery1" %}

また、TransformViewで`保存／更新時などの頂点モーフ正規化`のチェックを外すと、頂点モーフとグループモーフを適用できます。ボーンモーフとUVモーフはチェックを外さなくても適用できますが、材質モーフは適用できません。

モーフを適用するには、下部のモーフ値を変更して`現在の変形状態でモデル形状を更新`をクリックします。

{% include discord-gallery.html id="gallery2" %}
