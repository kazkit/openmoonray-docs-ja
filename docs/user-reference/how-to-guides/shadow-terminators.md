---
title: "シャドウターミネータ"
---

# シャドウターミネータ {#shadow-terminators}

<aside>
<p>DeshmukhとGreenによる研究論文: <a href="https://research.dreamworks.com/wp-content/uploads/2020/08/talk_shadow_terminator.pdf">"シャドウターミネータの予測可能で的を絞ったソフト化"</a> </p>
</aside>
{: .info-aside}

法線マッピングやバンプマッピングを使うと、ベースジオメトリにない表面のディテールを追加することができます。ただし、その結果、シェーディング法線`Ns`が、表面の真の幾何法線`Ng`からずれてしまいます。これにより、以下に示すような、シャドウターミネータにおける強いアーティファクトが発生することがあります。 

{% include image-comparer.html image_path_after='/assets/images/user-reference/how-to-guides/shadow-terminators/no-normal-mapping-cap.jpg'
                               image_path_before='/assets/images/user-reference/how-to-guides/shadow-terminators/normal-mapping-cap.jpg' 
                               image_alt_after='no normal mapping applied' 
                               image_alt_before='normal mapping applied' 
                               position='47' %}
*左: 法線マッピングなしで、強いターミネータなし。右: 法線マッピングありで、強いターミネータが発生*

![Harsh Shadow Terminator Graph]({{ "/assets/images/user-reference/how-to-guides/shadow-terminators/harsh-terminator-graph.png" | absolute_url }}) *強いシャドウターミネータの可視化。x軸は`Ns`と`Ng`の間の角度 (ラジアン) を表わし、y軸は`Ns`と入射光の方向`wi`の間の角度 (ラジアン) を表わします。紫色は可視性がない状態を、黄色は完全に可視な状態を表わします。*

このような強いターミネータのアーティファクトを軽減するため、シャドウターミネータをソフト化するシーン設定 *shadow_terminator_fix* を用意しています。選択肢は4種類あり、それぞれにトレードオフがあります。

## ターゲットシャドウターミネータ {#targeted-shadow-terminator}
このターミネータはローブの形状を維持します。つまり、ハイライトを保ちながら、シャドウターミネータをソフト化します。

{% include image-comparer.html image_path_after='/assets/images/user-reference/how-to-guides/shadow-terminators/normal-mapping-cap.jpg'
                               image_path_before='/assets/images/user-reference/how-to-guides/shadow-terminators/cap-targeted-terminator.jpg' 
                               image_alt_after='cap harsh terminator' 
                               image_alt_before='cap targeted terminator' 
                               position='47' %}
*左: 強いターミネータ。右: ターゲットターミネータ*

{% include image-comparer.html image_path_after='/assets/images/user-reference/how-to-guides/shadow-terminators/ice-harsh-terminator.jpg'
                               image_path_before='/assets/images/user-reference/how-to-guides/shadow-terminators/ice-targeted-terminator.jpg' 
                               image_alt_after='ice harsh terminator' 
                               image_alt_before='ice targeted terminator' 
                               position='50' %}
*左: 強いターミネータ。右: ターゲットターミネータ*

{% include image-comparer.html image_path_after='/assets/images/user-reference/how-to-guides/shadow-terminators/harsh-terminator-graph.png'
                               image_path_before='/assets/images/user-reference/how-to-guides/shadow-terminators/targeted-terminator-graph.png' 
                               image_alt_after='harsh terminator graph' 
                               image_alt_before='targeted terminator graph' 
                               position='50' %}
*上の画像では、既存の可視半球を維持しながら、シャドウターミネータの境界がソフト化されていることがわかります。*

## コサインターミネータ {#cosine-terminator}
このターミネータは、Changらの"Taming the Shadow Terminator"に基づいています。重要な点として、遮蔽されていない半球には影響しませんが、幾何法線からわずかにずれた場合のBRDF応答を抑制します。 

{% include image-comparer.html image_path_after='/assets/images/user-reference/how-to-guides/shadow-terminators/normal-mapping-cap.jpg'
                               image_path_before='/assets/images/user-reference/how-to-guides/shadow-terminators/cap-cosine-terminator.jpg' 
                               image_alt_after='cap harsh terminator' 
                               image_alt_before='cap cosine terminator' 
                               position='47' %}
*左: 強いターミネータ。右: コサインターミネータ*

{% include image-comparer.html image_path_after='/assets/images/user-reference/how-to-guides/shadow-terminators/ice-harsh-terminator.jpg'
                               image_path_before='/assets/images/user-reference/how-to-guides/shadow-terminators/ice-cosine-terminator.jpg' 
                               image_alt_after='ice harsh terminator' 
                               image_alt_before='ice cosine terminator' 
                               position='50' %}
*左: 強いターミネータ。右: コサインターミネータ*

{% include image-comparer.html image_path_after='/assets/images/user-reference/how-to-guides/shadow-terminators/harsh-terminator-graph.png'
                               image_path_before='/assets/images/user-reference/how-to-guides/shadow-terminators/cosine-terminator-graph.png' 
                               image_alt_after='harsh terminator graph' 
                               image_alt_before='cosine terminator graph' 
                               position='50' %}

## サインターミネータ {#sine-terminator}
このターミネータは、Changらの手法を修正したものです。 

{% include image-comparer.html image_path_after='/assets/images/user-reference/how-to-guides/shadow-terminators/harsh-terminator-graph.png'
                               image_path_before='/assets/images/user-reference/how-to-guides/shadow-terminators/sine-terminator-graph.png' 
                               image_alt_after='harsh terminator graph' 
                               image_alt_before='sine terminator graph' 
                               position='50' %}

## GGXターミネータ {#ggx-terminator}
このターミネータは、Estevezらの"A Microfacet-Based Shadowing Function to Solve the Bump Terminator Problem"に基づいています。

{% include image-comparer.html image_path_after='/assets/images/user-reference/how-to-guides/shadow-terminators/normal-mapping-cap.jpg'
                               image_path_before='/assets/images/user-reference/how-to-guides/shadow-terminators/cap-ggx-terminator.jpg' 
                               image_alt_after='cap harsh terminator' 
                               image_alt_before='cap ggx terminator' 
                               position='47' %}
*左: 強いターミネータ。右: GGXターミネータ*

{% include image-comparer.html image_path_after='/assets/images/user-reference/how-to-guides/shadow-terminators/harsh-terminator-graph.png'
                               image_path_before='/assets/images/user-reference/how-to-guides/shadow-terminators/ggx-terminator-graph.png' 
                               image_alt_after='harsh terminator graph' 
                               image_alt_before='ggx terminator graph' 
                               position='50' %}
