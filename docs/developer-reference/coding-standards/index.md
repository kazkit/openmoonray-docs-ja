---
title: "MoonRayコーディング規約"
---
# コーディング規約 {#coding-standards}

このドキュメントでは、MoonRayのコードベースで使用しているコーディング手法について詳しく説明します。コードを提供する場合は、一貫性と保守性を保つため、これらのガイドラインに従ってください。明確化や変更、追加を希望するルールがある場合は、[MoonRay@dreamworks.com](mailto:MoonRay@dreamworks.com)までご連絡ください。

最も重要なガイドラインは、編集するソースファイルで使われている規約やスタイルに従うことです。さらに詳しい情報が必要な場合は、以下の該当するセクションを参照してください。

{% assign section = site.data.site-nav-tree[2].subitems[4].subitems %}
{%- for item in section -%}
- [{{ item.text }}]({{ item.path | replace: "index.md", "" | relative_url | replace: ".md", "/"}})
{% endfor %}

