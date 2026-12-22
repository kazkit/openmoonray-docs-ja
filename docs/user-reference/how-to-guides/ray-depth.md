---
title: "レイ深度"
---
# レイ深度 {#ray-depth}

MoonRayには、特定のローブとの相互作用の最大回数を指定するための設定がいくつかあります。最も効率よくレンダリングしながら、重要な輝度情報が失われないようにするには、これらの設定の適切な組み合わせを試す必要がある場合があります。MoonRayには、次の深度設定があります。

- [max_depth](#max-depth)
- [max_diffuse_depth](#max-diffuse-depth)
- [max_glossy_depth](#max-glossy-depth)
- [max_mirror_depth](#max-mirror-depth)
- [max_hair_depth](#max-hair-depth)
- [max_presence_depth](#max-presence-depth)
- [max_volume_depth](#max-volume-depth)

## 最大深度 {#max-depth}
*max_depth* は深度設定全体の上限です。レイは、ほかのレイ深度設定で指定された最大相互作用回数に達したかどうかにかかわらず、*max_depth* 回相互作用すると終了します。たとえば、*max_diffuse_depth* = 5でも、*max_depth* = 3の場合、ディフューズの相互作用は最大3回までです。 

以下の画像比較は、*max_depth* を0に設定した場合の効果を示しています。間接照明や反射はありませんが、直接照明は別にサンプルするため、ハイライトは得られることに注目してください。

{% include image-comparer.html image_path_before='/assets/images/user-reference/how-to-guides/ray-depth/max_depth_0.png'
                               image_path_after='/assets/images/user-reference/how-to-guides/ray-depth/test_scene1.png' 
                               image_alt_before='Max Depth 0' 
                               image_alt_after='Original Test Scene'
                               position='55' %} 
*左: 元のテストシーン、右: max_depth = 0 <br>D = ディフューズ、G = 光沢、M = ミラー*

深度を大きくすると、より豊かな間接照明が得られます。隙間やその他の狭い空間からレイを抜け出させて光源に到達させるには、より大きなmax_depthが必要になる場合があります。max_depthを大きくするにつれて、影が薄くなることがわかります。 

## 最大ディフューズ深度 {#max-diffuse-depth}
*max_diffuse_depth* は、レイがディフューズの相互作用を行なう最大回数です。

{% include image-comparer.html image_path_before='/assets/images/user-reference/how-to-guides/ray-depth/max_diffuse_depth0.png'
                               image_path_after='/assets/images/user-reference/how-to-guides/ray-depth/test_scene1.png' 
                               image_alt_before='Max Diffuse Depth 0' 
                               image_alt_after='Original Test Scene'
                               position='55' %}
*左: 元のテストシーン、右: max_diffuse_depth = 0<br>D = ディフューズ、G = 光沢、M = ミラー*

## 最大光沢深度 {#max-glossy-depth}
*max_glossy_depth* は、レイが光沢の相互作用を行なう最大回数です。

{% include image-comparer.html image_path_before='/assets/images/user-reference/how-to-guides/ray-depth/max_glossy_depth0.png'
                               image_path_after='/assets/images/user-reference/how-to-guides/ray-depth/test_scene1.png' 
                               image_alt_before='Max Glossy Depth 0' 
                               image_alt_after='Original Test Scene'
                               position='55' %}
*左: 元のテストシーン、右: max_glossy_depth = 0<br>D = ディフューズ、G = 光沢、M = ミラー*

## 最大ミラー深度 {#max-mirror-depth}
*max_mirror_depth* は、レイがミラーの相互作用を行なう最大回数です。

{% include image-comparer.html image_path_before='/assets/images/user-reference/how-to-guides/ray-depth/max_mirror_depth0.png'
                               image_path_after='/assets/images/user-reference/how-to-guides/ray-depth/test_scene1.png' 
                               image_alt_before='Max Mirror Depth 0' 
                               image_alt_after='Original Test Scene'
                               position='55' %}
*左: 元のテストシーン、右: max_mirror_depth = 0<br>D = ディフューズ、G = 光沢、M = ミラー*

透明なミラー面 (ガラスなど) では、レイが閉じたオブジェクトから抜け出すために、透過レイが少なくとも2回相互作用する必要があります。

![Transmission ray bounces]({{ "/assets/images/user-reference/how-to-guides/ray-depth/transparent_surface_depth.png" | absolute_url }})

ただし、<span class="define">全反射</span>が発生すると、レイは次の媒質へ屈折せず、エネルギーを失わないままオブジェクトの内側で反射し続けることがあります。そのため、目的のエネルギーを得るには、max_depthを大きくする必要がある場合があります。 

<figure>
    <video controls loop muted>
      <source src="{{ "/assets/images/user-reference/how-to-guides/ray-depth/mirror_depth.mp4" | absolute_url }}" alt="Mirror Depth">
    </video>
</figure>

### レイ終端ライト {#ray-termination-lights}
深度制御によってレイパスが早期に終了し、暗くなる領域を軽減するために、<span class="define">レイ終端ライト</span>を使用できます。目的のライトで`ray_termination`を有効にすると、*max_depth* (または *max_glossy_depth* など) に達したレイパスは、シーンのジオメトリによる遮蔽を無視してレイ終端ライトへ向かいます。

この方法の利点は、バウンス回数を増やした場合と同じ見た目をすばやく実現でき、実際のシーンライトとは独立して色と強度を調整できることです。また、これらのライトはライトセットに追加できるため、パートごと、オブジェクトごとに制御できます。ただし、この方法は物理的に正確ではなく、現在、全反射ではこの効果が発生しないことに注意してください。 

## 最大ヘア深度 {#max-hair-depth}
*max_hair_depth* は、レイがヘアと相互作用する最大回数です。

max_hair_depthはmax_depthによる制限を受けません。シーン全体のmax_depthを増やさずに、ヘア同士のバウンスを増やせるようにするための例外です。これは、白色 (または非常に明るい色) の密な髪や毛皮を持つキャラクタに特に有用です。そのような髪や毛皮をふんわりと白く見せるには、10回以上のバウンスが必要になることがよくありますが、シーンのほかの部分を照らすためにそれほど多くのバウンスが必要とは限らないためです。

## 最大プレゼンス深度 {#max-presence-depth}
*max_presence_depth* は、レイがプレゼンスと相互作用する最大回数です。

![Max Presence Depth 0]({{ "/assets/images/user-reference/how-to-guides/ray-depth/max_presence_depth0.png" | absolute_url }}) *max_presence_depth = 0 (max_presence_depth = 1の例はmax_volume_depthを参照)*

## 最大ボリューム深度 {#max-volume-depth}
*max_volume_depth* は、レイがボリュームと相互作用する最大回数です。

*ボリュームはmax_depthの影響を受けません!* デフォルトのボリューム深度は1です。そのため、デフォルトでは多重散乱は発生しません。以下にmax volume depthを0にした例を示します。 

![Max Volume Depth 0]({{ "/assets/images/user-reference/how-to-guides/ray-depth/volume_depth0.png" | absolute_url }}) *max_volume_depth = 0 (max_volume_depthが0以外の例はmax_presence_depthを参照)*
