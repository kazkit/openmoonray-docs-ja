---
title: "MoonRayの法線マップ"
---
# NormalMaps

NormalMapsは表面法線を作成、操作します。表面法線は、ライティング時に表面が向く方向を変えます。NormalMapsはジオメトリの形状やシルエットを変えません。NormalMapsの出力は常にレンダー空間です。

これらのドキュメントでアトリビュートの型を確認する際は、入力の種類にNORMALMAPとRGBがあることに注意してください。NormalMapsは _Map_ シェーダとは分けられています。色と法線のどちらを操作するかを明確にするため、[RgbToNormalMap](RgbToNormalMap)を使って一方の型からもう一方の型に明示的に変換する必要があります。 

MoonRayには、次のNormalMapシェーダが含まれています。
{% assign section = site.data.site-nav-tree[1].subitems[1].subitems[13].subitems %}
{%- for item in section -%}
- [{{ item.text }}]({{ item.path | replace: "index.md", "" | relative_url | replace: ".md", "/"}})
{% endfor %}
