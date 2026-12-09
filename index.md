---
title: アプリの規約・ポリシー
---

開発しているアプリの利用規約・プライバシーポリシー・サポートをまとめたページです。

<ul class="apps">
{%- for pair in site.data.apps %}
{%- assign key = pair[0] %}{% assign a = pair[1] %}
<li>
<img src="{{ '/' | append: key | append: '/icon.png' | relative_url }}" alt="">
<div>
<div class="name"><a href="{{ '/' | append: key | append: '/' | relative_url }}">{{ a.full_name }}</a></div>
<div class="summary">{{ a.summary }}</div>
<div class="links">{% include doc_links.html app=key %}</div>
</div>
</li>
{%- endfor %}
</ul>
