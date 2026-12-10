---
title: "General advices about MMD in Blender"
title_ja: "BlenderでMMDをやる時のアドバイス"
redirect_from:
  - /057
  - /57
categories:
  - Tutorial-Blender
tags:
  - mmd_tools
  - shading
  - animation
---

## textures aren't working

If the file names are garbled, they have CJK letters so use [bandizip](https://bandisoft.com/bandizip/) to extract zip files.

## lighting difference?

They are different softwares so the default looks are very different.

related article:

- [Replicating MMD look in Blender]({{ site.baseurl }}{% post_url 2026-06-03-012-blender-mmd-look %})

## hair & skirt have bones?

Even if they are not visible in MMD, they use bones. Those bones are controlled by physics engine in MMD.

related article:

- [Using MMD rigidbody physics in Blender]({{ site.baseurl }}{% post_url 2026-06-03-009-fix-mmd-physics %})

## Do I have to prepare models in Blender?

If you are animating MMD models (importing VMD) in Blender, you have to do some setups.

For example, SDEF and some morphs won't work as-is.

related article:

- [SDEF in Blender]({{ site.baseurl }}{% post_url 2026-06-04-022-sdef-in-blender %})
- [How to make morphs usable in Blender]({{ site.baseurl }}{% post_url 2026-06-02-007-setup-morph %})

<!-- ja -->

## テクスチャが反映されない

ファイル名が文字化けしている場合、CJK文字が含まれている可能性があります。[bandizip](https://bandisoft.com/bandizip/)を使ってzipファイルを展開してください。

## ライティングが違う

ソフトウェアが異なるため、デフォルトの見た目も大きく違います。

関連記事:

- [BlenderでMMD風の見た目を再現する方法]({{ site.baseurl }}{% post_url 2026-06-03-012-blender-mmd-look %})

## 髪やスカートにボーンがある？

MMD上で表示されなくてもボーンを使用していることがあります。これらのボーンはMMDの物理演算エンジンで制御されています。

関連記事:

- [BlenderでMMDの物理演算を使う方法]({{ site.baseurl }}{% post_url 2026-06-03-009-fix-mmd-physics %})

## Blender用にモデルを準備する必要がある？

BlenderでMMDモデルをアニメーションさせる（VMDをインポートする）場合は、いくつかの設定が必要です。

たとえば、SDEFや一部のモーフはそのままでは動作しません。

関連記事:

- [BlenderでSDEF]({{ site.baseurl }}{% post_url 2026-06-04-022-sdef-in-blender %})
- [モーフをBlenderで使えるようにする方法]({{ site.baseurl }}{% post_url 2026-06-02-007-setup-morph %})
