---
title: "SDEF in Blender"
title_ja: "BlenderでSDEF"
redirect_from:
  - /022
  - /22
categories:
  - Tutorial-Blender
tags:
  - sdef
  - mmd_tools
gallery1:
  - img: Screenshot_2026-06-04_at_17.09.33.png
    alt: "thumbnail"
    title: "Image 1"
gallery2:
  - img: Screenshot_2026-06-04_at_17.20.43.png
    alt: "thumbnail"
    title: "Image 1"
  - img: Screenshot_2026-06-04_at_17.21.35.png
    alt: "thumbnail"
    title: "Image 2"
gallery3:
  - img: Screenshot_2026-05-05_at_8.42.46.png
    alt: "thumbnail"
    title: "Image 1"
  - img: Screenshot_2026-05-05_at_8.42.12.png
    alt: "thumbnail"
    title: "Image 2"
---

SDEF is a different kind of skinning algorithm. Blender uses BDEF (bone deformation), but in MMD, you can use SDEF (spherical deformation).

It works better when the mesh bends a lot, like joints.

If you open the model in PmxEditor and set the view to `Weight Type`, SDEF will turn purple.

{% include discord-gallery.html id="gallery1" %}

SDEF is not supported in Blender natively, so it requires building a driver. When the driver is enabled, a new shape key `(mmd_sdef_skinning)` will be added.

Since the armature modifier now has SDEF mask, the model might behave strangely.

{% include discord-gallery.html id="gallery2" %}

SDEF driver might occasionally break, so you may need to press SDEF button again.

{% include discord-gallery.html id="gallery3" %}

credit: Appearance Miku by ままま、アラン・スミシー

<!-- ja -->

SDEFはスキニングアルゴリズムの一種です。BlenderはBDEF（ボーン変形）を使用しますが、MMDではSDEF（球面変形）を使えます。

関節などメッシュの曲がりが大きい部分で効果的です。

PmxEditorでモデルを開き、表示を`Weight Type`に設定すると、SDEFが紫色で表示されます。

{% include discord-gallery.html id="gallery1" %}

SDEFはBlenderネイティブではサポートされていないため、ドライバーを作成する必要があります。ドライバーを有効にすると、新しいシェイプキー`(mmd_sdef_skinning)`が追加されます。

アーマチュアモディファイアにSDEFマスクが追加されるため、モデルが意図しない動きをする場合があります。

{% include discord-gallery.html id="gallery2" %}

SDEFドライバーが壊れた場合は、SDEFボタンをもう一度押す必要があります。

{% include discord-gallery.html id="gallery3" %}

credit: Appearance Miku by ままま、アラン・スミシー
