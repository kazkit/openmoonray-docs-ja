---
title: "ボリューム"
maths: 1
---

# ボリューム {#volumes}

MoonRayでは、次のボリュームタイプがサポートされています。
{% assign section = site.data.site-nav-tree[1].subitems[1].subitems[20].subitems %}
{%- for item in section -%}
- [{{ item.text }}]({{ item.path | replace: "index.md", "" | relative_url | replace: ".md", "/"}})
{% endfor %}

