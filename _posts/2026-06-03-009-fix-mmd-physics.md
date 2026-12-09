---
title: "Using MMD rigidbody physics in Blender"
title_ja: "BlenderでMMDの物理演算を使う方法"
redirect_from:
  - /009
  - /9
  - /09
categories:
  - Tutorial-Blender
tags:
  - mmd_tools
  - physics
  - animation
gallery:
  - img: Screenshot_2025-05-08_at_13.09.37-5a0bd2b6552e0b19.png
    alt: "thumbnail"
    title: "Image 1"
---

This is how to enable MMD rigidbody physics in Blender:

1. import the model and assemble all
2. click the empty object and import motion
3. update world. Physics don't work until you update world.

{% include videoPlayer.html url="PhysicsGuide0000-1696-73f84821ecd6e751.mp4" %}

credit: YYB LOVE TRIAL MIKU by YYB & cjpaoshen

if that didn't work, you can

- increase motion margin: Increase the margin when importing the motion.

{% include discord-gallery.html id="gallery" %}

- update world again
- toggle physics on/off: delete the bake, enable physics again and rebake the physics.
- remove all overlaps in rigid bodies: **known way to reduce physics lag**

You should build the model (enable Physics, SDEF, morph drivers) before importing motion.

If you imported motion without enabling physics, you should go to the first frame (frame 0) then toggle physics.

<!-- ja -->

BlenderでMMDの物理演算を有効にする方法は次のとおりです。

1. モデルをインポートし、すべて組み立て
2. エンプティオブジェクトをクリックしてモーションをインポート
3. ワールドを更新します。ワールドを更新するまで物理演算は動作しません。

{% include videoPlayer.html url="PhysicsGuide0000-1696-73f84821ecd6e751.mp4" %}

credit: YYB LOVE TRIAL MIKU by YYB & cjpaoshen

うまく動作しない場合は、次の方法を試してください。

- モーションの余白を増やす: モーションのインポート時に余白を増やします。

{% include discord-gallery.html id="gallery" %}

- ワールドを再度更新する
- 物理演算のオン/オフを切り替える: ベイクを削除し、物理演算を再度有効にしてから再ベイクします。
- 剛体の重なりをすべて解消する: **物理演算の遅延を減らす方法として効果あり**

モーションをインポートする前に、モデルを組み立てるようにしてください（物理演算、SDEF、モーフドライバーを有効にする）。

物理演算を有効にせずモーションをインポートした場合は、最初のフレーム（フレーム0）に移動してから物理演算を切り替えてください。
