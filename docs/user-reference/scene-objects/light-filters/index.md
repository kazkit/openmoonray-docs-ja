---
title: "MoonRayのライトフィルタ"
maths: 1
---

# MoonRayのライトフィルタ {#light-filters-in-moonray}

ライトフィルタは、ライトの放射輝度にフィルタ値を乗算して、ライトの出力を変調します。これにより、ライトの放射をより正確かつ柔軟に制御することができます。

以下のLightFilterプラグインがMoonRayに含まれています。
{% assign section = site.data.site-nav-tree[1].subitems[1].subitems[8].subitems %}
{%- for item in section -%}
- [{{ item.text }}]({{ item.path | replace: "index.md", "" | relative_url | replace: ".md", "/"}})
{% endfor %}

