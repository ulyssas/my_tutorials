---
title: "How to make MME"
title_ja: "MMEの作り方"
redirect_from:
  - /010
  - /10
categories:
  - Tutorial-MMD
tags:
  - mme
---

There is a file called `full.fx` (MMD standard shader written in MME) which every MME effects are based on.

And since all effects are open source, you can make effects based on others'.

However, you still need to understand how HLSL (similar to C) works.

Here's a simpler, modified version of `full.fx`:

[https://bowlroll.net/file/122263](https://bowlroll.net/file/122263)

<!-- ja -->

MMEエフェクトの土台となる、`full.fx`というファイル（MMD標準シェーダー）があります。

また、すべてのエフェクトはオープンソースなので、ほかのエフェクトを元に新しいエフェクトを作ることもできます。

ただし、HLSL（Cに似た言語）の仕組みを理解する必要があります。

こちらは`full.fx`を簡略化したものです。

[https://bowlroll.net/file/122263](https://bowlroll.net/file/122263)
