---
title: "ジオメトリ"
---
# ジオメトリ {#geometry}

MoonRayには、次のジオメトリプロシージャルが含まれています。
{% assign section = site.data.site-nav-tree[1].subitems[1].subitems[3].subitems %}
{%- for item in section -%}
- [{{ item.text }}]({{ item.path | replace: "index.md", "" | relative_url | replace: ".md", "/"}})
{% endfor %}

すべてのジオメトリタイプが[モーションブラー]({{ "/user-reference/how-to-guides/motion-blur" | absolute_url }})をサポートしています

開発については、[ジオメトリプロシージャルの作成]({{ "/developer-reference/shaders/geometry-procedurals" | absolute_url }})を参照してください
